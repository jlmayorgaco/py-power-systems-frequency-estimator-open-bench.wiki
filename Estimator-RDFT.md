[🏠 Home](Home) › [Estimators](Estimators) › ⏱️ Time-domain and recursive methods › **RDFT**

# Recursive DFT

![registry id: RDFT](https://img.shields.io/badge/registry%20id-RDFT-1F3B64) ![family: Recursive](https://img.shields.io/badge/family-Recursive-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 256 samples · 25.6 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-256%20samples%20%C2%B7%2025.6%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `RDFTEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f3_recursive/rdft.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f3_recursive/rdft.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 256, "phase_avg": 8}` |

---

> [!WARNING]
> **The default configuration does not produce a usable frequency estimate.** With `window_size = 256` at
> $`f_s = 10`$ kHz the window holds 1.54 cycles of a 60 Hz signal and the tracked DFT bin sits at 78.1 Hz. On a
> clean, steady 60 Hz tone the output oscillates between about 46 and 78 Hz (RMSE ≈ 11 Hz), which matches the
> ≈ 11 Hz reported for every scenario in the project's coverage matrix. No combination in the declared tuning grid
> brings the clean-tone RMSE below ≈ 0.8 Hz. The cause and a verified remedy are given under Implementation.

> [!TIP]
> **Update, December 2026.** The default-window error is explained and has an opt-in correction ([#294](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/294)). With 256 samples (1.536 cycles of 60 Hz) the negative-frequency image is not cancelled. `window_policy="nominal-cycles-v1"` uses a whole number of nominal cycles: the RMSE on a clean 60 Hz tone goes from 11.057 Hz to 0, and the structural latency rises from 256 to 500 samples. It is exact only at nominal frequency; a tone 1 Hz away leaves about 0.70 Hz. The default is unchanged. Select it with `EstimatorRegistry.get("RDFT")(config={"fs": 10000.0, "window_policy": "nominal-cycles-v1"})`.
>
> **Held values.** When validity is withdrawn the method keeps returning its previous value, and after a NaN it gives no valid sample until `reset()` ([#312](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/312)). The opt-in tuning policy `measured-support-v1` counts those held values as supported ([#314](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/314)).
>
> **Validity.** An opt-in `validity_policy="in-band-v1"` withdraws `valid` when the frame has no in-band estimate ([#304](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/304)); it never changes the frequency and the default mask is unchanged. It does not catch everything: tone-free inputs, short windows and the first samples after a dropout can still be flagged valid ([#312](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/312)).

## 💡 Idea

A sliding DFT keeps one complex DFT coefficient of the most recent $`N`$ samples up to date with a constant
number of operations per sample. For a single sinusoid the phase of that coefficient advances by
$`\omega T_s`$ rad from one sample to the next, so the frequency can be read from the phase increment:

```math
\hat f[n] = \frac{f_s}{2\pi}\,\arg\!\big(X[n]\,X^{*}[n-1]\big)
```

## 📐 Signal model

```math
v[n] = A\cos(\omega n T_s + \varphi) = \tfrac{A}{2}e^{\,j(\omega nT_s+\varphi)} + \tfrac{A}{2}e^{-j(\omega nT_s+\varphi)}
```

The DFT coefficient at bin $`k_0`$ (centre frequency $`f_{k_0} = k_0 f_s/N`$) of the last $`N`$ samples is the sum
of the responses to the two complex exponentials:

```math
X[n] = \underbrace{P\,e^{\,j\omega nT_s}}_{\text{positive-frequency term}} + \underbrace{Q\,e^{-j\omega nT_s}}_{\text{image}}
```

where $`|P|`$ and $`|Q|`$ are the rectangular-window (Dirichlet) kernel evaluated at $`f - f_{k_0}`$ and
$`f + f_{k_0}`$. The first term rotates at $`+\omega`$, the image at $`-\omega`$. With
$`\rho = |Q|/|P|`$, the per-sample phase increment of the sum is not constant: it oscillates at twice the signal
frequency between

```math
\omega T_s\,\frac{1-\rho}{1+\rho} \quad\text{and}\quad \omega T_s\,\frac{1+\rho}{1-\rho}
```

while its average over half a signal period equals $`\omega T_s`$ exactly. The image vanishes
($`\rho = 0`$) only when the window holds an integer number of cycles **and** the signal sits exactly on the bin
centre. Phase-increment frequency estimation with a rectangular window is therefore accurate only for coherent
sampling, or when the increment is averaged over a multiple of half a signal period.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> BUF["N-sample delay line"]
    V --> SUM(("+"))
    BUF -- "− v[n−N]" --> SUM
    XP["X[n−1]"] --> SUM
    SUM --> ROT["× exp(j2πk0/N)"]
    ROT --> X["X[n]"]
    X --> PD["arg(X[n] · conj X[n−1])"]
    PD --> AVG["Mean of last<br/>phase_avg increments"]
    AVG --> F["× fs / 2π"]
    F --> G{"40 < f < 80 Hz ?"}
    G -- yes --> OUT["Update held output"]
```

1. **Bin selection** (at reset): $`k_0 = \max\!\big(1, \mathrm{round}(f_0 N / f_s)\big)`$.
2. **Sliding-DFT recursion** (Jacobsen & Lyons form), every sample:

```math
X[n] = \big(X[n-1] + v[n] - v[n-N]\big)\,e^{\,j2\pi k_0/N}
```

3. **Phase increment**, once more than $`N`$ samples have been processed and both $`|X[n]|`$ and $`|X[n-1]|`$
   exceed $`10^{-10}`$:

```math
\Delta\phi[n] = \operatorname{atan2}\!\big(\Im\{X[n]X^{*}[n-1]\},\ \Re\{X[n]X^{*}[n-1]\}\big)
```

   If either magnitude is below the threshold, the increment history is cleared and tracking is dropped.
4. **Averaging and scaling.** With $`M`$ = `phase_avg`,

```math
\hat f[n] = \frac{f_s}{2\pi}\cdot\frac{1}{M}\sum_{i=0}^{M-1}\Delta\phi[n-i]
```

5. **Gate and hold.** The value replaces the held output only if it lies strictly inside (40, 80) Hz.

No window taper is applied, and the recursion is not periodically re-initialised, so floating-point round-off in
$`X`$ accumulates slowly over very long runs.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f3_recursive/rdft.py`, class `RDFTEstimator` (registry name
`RDFT`).

**State variables**

| Variable | Meaning |
|---|---|
| `_buf` | delay line of the last $`N`$ samples (initialised to zeros) |
| `_X` | complex sliding-DFT coefficient at bin $`k_0`$ |
| `_W` | rotation factor $`e^{j2\pi k_0/N}`$ |
| `_phase_diffs` | last `phase_avg` phase increments |
| `_n`, `_tracking` | sample counter; set once a value has passed the range gate |
| `_f_est` | held frequency, initialised to 60 Hz |

**Validity rule.** `valid` requires `_tracking`, more than `window_size` samples processed, and the held value in
[40, 80] Hz. Structural latency is reported as `window_size` samples (256 by default). An optional `nominal_hz`
configuration key overrides the frequency used to choose $`k_0`$.

**Tuning parameters**

- `window_size` ($`N`$, default 256): length of the sliding window. It fixes the bin spacing $`f_s/N`$, the bin
  centre $`k_0 f_s/N`$ and, through the number of cycles in the window, the size of the image term.
- `phase_avg` ($`M`$, default 8): number of consecutive phase increments averaged. It only suppresses the
  double-frequency ripple when $`M`$ approaches a multiple of half a signal period ($`f_s/(2f_0)`$ ≈ 83 samples).

> [!NOTE]
> **Default-configuration behaviour (verified by experiment).** The phase-difference scaling
> ($`f_s/2\pi`$) is correct and there is no phase-wrap problem: on a clean 60 Hz tone the mean error is zero to
> machine precision. The error is a ripple caused by the window not being matched to the signal:
>
> - $`N = 256`$ at 10 kHz is 1.536 cycles of 60 Hz, and $`k_0 = \mathrm{round}(1.536) = 2`$ puts the bin at
>   78.125 Hz. The Dirichlet-kernel ratio is $`\rho \approx 0.13`$, which predicts excursions of
>   $`60\cdot\frac{1-\rho}{1+\rho} \approx 46`$ Hz to $`60\cdot\frac{1+\rho}{1-\rho} \approx 78`$ Hz. The measured
>   output ranged from 46.2 to 77.7 Hz with RMSE 11.06 Hz. An 8-sample average cannot remove a ripple whose period
>   is 83 samples.
> - With a coherent window the image cancels: `window_size = 500` or `1000` (3 or 6 cycles, bin exactly at 60 Hz)
>   gave an RMSE below 10⁻¹³ Hz on the same clean 60 Hz tone.
> - Coherence only holds at nominal frequency. With `window_size = 500` a clean 59.5 Hz tone still showed
>   0.35 Hz RMSE (output between 59.0 and 60.0 Hz).
> - Averaging over a half period helps without changing the window: `window_size = 256` with `phase_avg = 83`
>   gave 0.14 Hz and with `phase_avg = 167` gave 0.07 Hz on a clean 59.5 Hz tone.
> - Inside the declared tuning grid (window 64–1024, average 1–32) the best clean-60 Hz result was 0.78 Hz
>   (`window_size = 512` or 1024, `phase_avg = 32`); none of the grid windows is coherent at 10 kHz.
>
> The published coverage results for `RDFT` therefore describe this mismatch, not the capability of the
> recursive-DFT method. No change was made to the source.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Constant cost per sample (one complex multiply-add) and $`N`$ samples of memory | Default window (1.54 cycles, bin at 78 Hz) gives ≈ 11 Hz RMSE on a clean tone |
| Exact on a nominal-frequency tone when the window holds an integer number of cycles | Rectangular window: image leakage produces a double-frequency ripple whenever the signal is off the bin centre |
| A new output every sample once the window is full | Declared tuning grid contains no coherent window for $`f_s = 10`$ kHz |
| Unbiased on average: the mean phase increment equals $`\omega T_s`$ | `phase_avg` values far below half a period do not suppress the ripple |
| Harmonics at other bin centres are rejected for coherent windows | No drift control on the recursion; values outside (40, 80) Hz are silently held |

## 📚 References

1. **(Primary)** E. Jacobsen, R. Lyons, "The sliding DFT," IEEE Signal Processing Magazine, vol. 20, no. 2, pp. 74–80, 2003 (as cited in the source).
2. A. G. Phadke, J. S. Thorp, M. G. Adamiak, "A new measurement technique for tracking voltage phasors, local system frequency, and rate of change of frequency," IEEE Trans. Power Apparatus and Systems, vol. PAS-102, no. 5, 1983.
3. F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," Proceedings of the IEEE, vol. 66, no. 1, 1978.
4. A. G. Phadke, J. S. Thorp, *Synchronized Phasor Measurements and Their Applications*, Springer, 2008.
5. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `256` | `64`, `128`, `256`, `512`, `1024` | Sliding DFT window length N (samples). Larger → finer frequency resolution, higher latency. |
| `phase_avg` | `8` | `1`, `2`, `4`, `8`, `16`, `32` | Number of phase-difference samples to average for the frequency estimate. Larger → smoother, slower. |

## 📈 Simulation

![RDFT on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/RDFT.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 11.30 Hz | 25.6 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 11.53 Hz | 25.6 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 10.42 Hz | 25.6 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 11.06 Hz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 11.06 Hz | 99.5 % |
| `G1_E2_Gaussian_Noise` | 11.06 Hz | 98.7 % |
| `G2_E6_Freq_Step_60_to_59p5` | 11.25 Hz | 98.7 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 11.52 Hz | 99.5 % |
| `G3_E12_Phase_Jump` | 11.05 Hz | 98.7 % |
| `G3_E14_Noise_Harmonics` | 10.64 Hz | 98.7 % |
| `IBR_Nightmare` | 10.98 Hz | 99.5 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("RDFT").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method RDFT --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-rdft
```

---

⬅️ [IZC](Estimator-IZC) · [All estimators](Estimators) · [RLS](Estimator-RLS) ➡️
