[🏠 Home](Home) › [Estimators](Estimators) › ⏱️ Time-domain and recursive methods › **WLS**

# Windowed Least Squares

![registry id: WLS](https://img.shields.io/badge/registry%20id-WLS-1F3B64) ![family: Spectral](https://img.shields.io/badge/family-Spectral-245780) ![complexity: O(N)](https://img.shields.io/badge/complexity-O%28N%29-6B7280) ![output: block](https://img.shields.io/badge/output-block-227357) ![structural latency: 512 samples · 51.2 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-512%20samples%20%C2%B7%2051.2%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `WindowedLeastSquaresEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f3_recursive/windowed_ls.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f3_recursive/windowed_ls.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 256}` |

---

> [!WARNING]
> **This is a rectangular-window periodogram peak search, not a weighted least-squares fit, and its default window
> is too short for it.** The code maximises the periodogram of the last `window_size` samples. For a *real*
> sinusoid observed over only about three cycles (512 samples at 10 kHz) the periodogram peak is displaced by the
> negative-frequency image, by up to ±0.9 Hz depending on where the window starts in the cycle. This produces the
> ≈ 0.6–0.7 Hz RMSE seen on every signal, including a clean steady 60 Hz tone. An exact least-squares sinusoid fit
> on the same windows returns 60.000 Hz. Details and verification are under Implementation. The registry also
> labelled the family `Recursive` and the complexity `O(N²)` until December 2026 ([#305](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/305) corrected them to `Spectral` and `O(N)`); the method is a block method with cost linear in
> $`N`$ per solve.

> [!TIP]
> **Update, December 2026.** The oscillation is explained and has an opt-in correction ([#294](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/294), [#296](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/296)). The code maximises an unweighted periodogram, which ignores the image term of a real sinusoid; the docstring now describes it that way. `criterion_policy="real-ls-v1"` solves the exact least-squares fit of a real sinusoid: RMSE on a noiseless 60 Hz tone goes from 0.603 Hz to below 0.00002 Hz. With 0.1 pu of DC offset it still leaves 0.277 Hz. The default is unchanged. Select it with `EstimatorRegistry.get("WLS")(config={"fs": 10000.0, "criterion_policy": "real-ls-v1"})`.
>
> **Validity.** An opt-in `validity_policy="in-band-v1"` withdraws `valid` when the frame has no in-band estimate ([#304](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/304)); it never changes the frequency and the default mask is unchanged. It does not catch everything: tone-free inputs, short windows and the first samples after a dropout can still be flagged valid ([#312](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/312)).

## 💡 Idea

For a single sinusoid in white noise, the least-squares (and maximum-likelihood) frequency estimate is the
frequency whose sine/cosine pair explains most of the energy in the data window. For a long window this is, to
a good approximation, the location of the periodogram maximum, which can be found by a one-dimensional search
without solving for amplitude and phase explicitly.

## 📐 Signal model

```math
v[n] = A\cos(\omega nT_s) + B\sin(\omega nT_s) + \varepsilon[n], \qquad n = 0,\dots,N-1
```

**Exact least squares.** For a trial frequency $`f`$, let $`H(f)`$ be the $`N\times 2`$ matrix with columns
$`\cos(2\pi f nT_s)`$ and $`\sin(2\pi f nT_s)`$. Eliminating $`A, B`$ gives

```math
\hat f_{\mathrm{LS}} = \arg\max_f\ \mathbf v^{\mathsf T} H \big(H^{\mathsf T}H\big)^{-1} H^{\mathsf T}\mathbf v
```

**Periodogram approximation.** When the window contains many cycles, $`H^{\mathsf T}H \approx \tfrac{N}{2}I`$ and
the criterion reduces to the Schuster periodogram

```math
S(f) = \frac{1}{N}\left|\sum_{n=0}^{N-1} v[n]\,e^{-j2\pi f nT_s}\right|^2
```

The approximation discards the cross-terms between the positive- and negative-frequency components of a real
sinusoid. Their relative size decays with the number of cycles in the window; with a rectangular window and only
a few cycles they shift the peak of $`S(f)`$ by an amount that depends on the phase of the signal at the start
of the window. The estimate therefore wanders periodically as the window slides, even on a noiseless stationary
tone.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> BUF["Ring buffer<br/>N samples"]
    BUF -- "every hop_size samples" --> CG["Coarse grid<br/>64 points, 40–80 Hz"]
    CG --> GS["Golden-section search<br/>±1 grid step"]
    GS --> OUT["f̂ (held until<br/>next solve)"]
```

1. **Buffering.** Each sample is appended to a buffer of length $`N`$ = `window_size`. No output is valid until the
   buffer is full.
2. **Solve schedule.** Once the buffer is full, a solve is run whenever at least `hop_size` samples have arrived
   since the previous one. The first solve happens on the sample that fills the buffer.
3. **Periodogram evaluation.** For a trial $`f`$,

```math
S(f) = \frac{1}{N}\Big[\Big(\sum_n v[n]\cos(2\pi f nT_s)\Big)^2 + \Big(\sum_n v[n]\sin(2\pi f nT_s)\Big)^2\Big]
```

   with $`n`$ counted from the oldest sample in the buffer. No taper is applied.
4. **Coarse search.** $`S(f)`$ is evaluated on 64 equally spaced frequencies from 40 to 80 Hz (step 0.635 Hz) and
   the largest value selects $`f_c`$.
5. **Fine search.** Golden-section maximisation on $`[f_c - 0.635,\ f_c + 0.635]`$ Hz (clipped to 40–80 Hz) until
   the bracket is narrower than $`10^{-4}`$ Hz or 50 iterations. The result is the bracket midpoint; if it is not
   strictly inside (40, 80) Hz the nominal frequency is returned.
6. **Hold.** The value is held until the next solve.

Each solve costs roughly 64 + 20 evaluations of $`S(f)`$, each $`O(N)`$.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f3_recursive/windowed_ls.py`, class
`WindowedLeastSquaresEstimator` (registry name `WLS`, `latency_type = "block"`).

**State variables**

| Variable | Meaning |
|---|---|
| `_buf` | last $`N`$ samples |
| `_hop_cnt` | samples since the last solve (also counts during the initial fill) |
| `_n_vec` | precomputed time vector $`nT_s`$ |
| `_f_est` | held frequency, initialised to 60 Hz |

**Validity rule.** `valid` is false until the buffer holds $`N`$ samples and true on every sample afterwards.
There is no additional range or quality check. Structural latency is reported as `window_size` (512 samples,
first valid output at 51.1 ms). Because a solve refers to the whole window and is then held for up to `hop_size`
samples, the effective age of the estimate is about $`N/2`$ plus up to one hop.

The class also provides a batch `run()` method that processes a whole array with a fixed 50 % overlap; the
sample-by-sample `update()` path described above is the one used by the benchmark runner. The source docstring
states the fine-search half-width as one DFT bin ($`f_s/N`$); the code uses one coarse-grid step.

**Tuning parameters**

- `window_size` ($`N`$, default 512): number of samples in the analysis window. It sets the number of signal cycles
  seen (3.07 at 60 Hz and 10 kHz) and hence both the noise averaging and the size of the image-induced bias.
- `hop_size` (default 256): number of new samples between solves. It sets the output refresh rate and the CPU
  cost; it does not change the accuracy of an individual solve.

> [!NOTE]
> **Default-configuration behaviour (verified by experiment, single trials, fs = 10 kHz).**
>
> - On a clean 60 Hz tone the default output took values from 59.09 to 60.78 Hz, RMSE 0.61 Hz. Setting
>   `hop_size = 1` gave the same RMSE (0.60 Hz), so the hop is not the cause.
> - Recomputing the periodogram peak offline for 512-sample windows starting at different points of the cycle
>   reproduced the same range (59.08 to 60.78 Hz, RMS error 0.60 Hz), so the coarse grid and the golden-section
>   search are not the cause either: the search finds the true maximum of $`S(f)`$, and that maximum is biased.
> - On the same windows an exact two-parameter least-squares fit (the first criterion in the signal-model
>   section) returned 60.000 Hz, and a Hann-tapered periodogram stayed within 59.94–60.05 Hz.
> - The bias falls quickly with window length: clean-tone RMSE was 3.9–4.3 Hz at $`N = 128`$, 2.6 Hz at 256,
>   0.60 Hz at 512, 0.10 Hz at 1024 and 0.010 Hz at 2048.
> - A window holding exactly three cycles ($`N = 500`$) does not remove the bias; it freezes it, because every
>   solve then sees the same start phase (constant −1.02 Hz in this test).
>
> The ≈ 0.6–0.7 Hz in the demo figure and in every row of the coverage matrix is therefore a property of the
> short rectangular-window periodogram at the default `window_size`, largely independent of the disturbance in the
> scenario. No change was made to the source.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| No model state to initialise or diverge; each solve is independent | Default window (≈ 3 cycles) gives ≈ 0.6 Hz phase-dependent bias on a clean tone |
| Bounded search: the result always lies in 40–80 Hz | Periodogram peak is not the least-squares estimate for a short real-valued window |
| Accurate for long windows (≈ 0.01 Hz clean-tone RMSE at $`N = 2048`$) | No taper: rectangular-window leakage from the image and from harmonics |
| White-noise averaging over the whole window | Block output: held for `hop_size` samples and averaged over $`N`$, so steps and ramps are smeared |
| Simple to reason about: one window length, one refresh interval | About 84 $`O(N)`$ evaluations per solve; `valid` is always true once the buffer is full |

## 📚 References

1. **(Primary)** D. C. Rife, R. R. Boorstyn, "Single-tone parameter estimation from discrete-time observations," IEEE Trans. Information Theory, vol. 20, no. 5, pp. 591–598, 1974, DOI: 10.1109/TIT.1974.1055282 (as cited in the source).
2. S. M. Kay, *Fundamentals of Statistical Signal Processing, Vol. I: Estimation Theory*, Prentice Hall, 1993 (as cited in the source).
3. P. Stoica, R. Moses, *Spectral Analysis of Signals*, Prentice Hall, 2005.
4. M. S. Sachdev, M. M. Giray, "A least error squares technique for determining power system frequency," IEEE Trans. Power Apparatus and Systems, vol. PAS-104, no. 2, 1985.
5. F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," Proceedings of the IEEE, vol. 66, no. 1, 1978.
6. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

The source docstring also lists Quinn (1994) and Agrež (2002), which concern DFT-coefficient interpolation and
are not used by this implementation.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `128`, `256`, `512`, `1024` | Analysis window length (samples). Longer → finer frequency resolution, higher latency. |
| `hop_size` | `256` | `64`, `128`, `256`, `512` | Samples between successive WLS solves. Smaller → lower output latency, higher CPU cost. |

## 📈 Simulation

![WLS on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/WLS.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 673.7 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 730.7 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 671.7 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 604.8 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 598.6 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 600.0 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 653.0 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 587.9 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 687.4 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 616.3 mHz | 97.4 % |
| `IBR_Nightmare` | 706.2 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("WLS").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method WLS --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-wls
```

---

⬅️ [RLS_VFF](Estimator-RLS_VFF) · [All estimators](Estimators) · [Prony](Estimator-Prony) ➡️
