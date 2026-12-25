[🏠 Home](Home) › [Estimators](Estimators) › 📊 Window and spectral methods › **IpDFT**

# Interpolated DFT

![registry id: IpDFT](https://img.shields.io/badge/registry%20id-IpDFT-1F3B64) ![family: Spectral](https://img.shields.io/badge/family-Spectral-1F3B64) ![complexity: O(N log N)](https://img.shields.io/badge/complexity-O%28N%20log%20N%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 1023 samples · 102.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-1023%20samples%20%C2%B7%20102.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `IpDFTEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f2_window/ipdft.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f2_window/ipdft.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 1024}` |

---

> [!WARNING]
> **Known defect in the default implementation.** The frame is tapered with a **Hann** window, but the
> fractional-bin correction uses the two-point formula that belongs to the **rectangular** window. The
> result is a deterministic error of up to one third of a bin (3.3 Hz at defaults; 2.32 Hz on a clean
> 60 Hz tone). The numbers this estimator produces in the coverage matrix reflect this mismatch, not the
> accuracy of the interpolated-DFT method. Verified by experiment; details below.

> [!TIP]
> **Update, December 2026.** The defect above is now documented and has an opt-in correction ([#291](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/291)). The default, `interpolation_policy="legacy-v1"`, is unchanged, so every published score still refers to it. `"hann-v1"` applies the two-point correction that matches the Hann window: on a clean 60 Hz tone the RMSE goes from 2.320 Hz to 0.007 Hz, and the largest error found on a 45–65 Hz grid is 0.0105 Hz with the default 1024-sample window (1.22 Hz with 256 samples). Under both policies an out-of-band or silent input is still reported as valid. Select it with `EstimatorRegistry.get("IpDFT")(config={"fs": 10000.0, "interpolation_policy": "hann-v1"})`.
>
> **Validity.** An opt-in `validity_policy="in-band-v1"` withdraws `valid` when the frame has no in-band estimate ([#304](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/304)); it never changes the frequency and the default mask is unchanged. It does not catch everything: tone-free inputs, short windows and the first samples after a dropout can still be flagged valid ([#312](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/312)).

## 💡 Idea

The interpolated DFT (IpDFT) corrects the picket-fence effect of the DFT. When a tone does not fall exactly
on a bin, its energy is shared between the two bins that bracket it, and the *ratio* of those two magnitudes
is a known function of the fractional offset. Inverting that function for the chosen window gives the tone
frequency with far better resolution than the bin spacing $`f_s/N`$.

## 📐 Signal model

One stationary tone per frame:

```math
v[n] = A\cos\!\left(2\pi\frac{f}{f_s}n + \varphi\right) + e[n], \qquad
\frac{f N}{f_s} = k_m + \delta,\quad |\delta|\le\tfrac12
```

with $`k_m`$ the index of the largest bin and $`\delta`$ the fractional offset. For large $`N`$ and negligible
leakage from the negative-frequency image, the ratio of the larger neighbour to the peak,
$`\rho = |X[k_m \pm 1]| / |X[k_m]|`$, depends only on $`|\delta|`$ and on the window:

```math
\text{rectangular:}\;\; \rho = \frac{|\delta|}{1-|\delta|}
\qquad\qquad
\text{Hann:}\;\; \rho = \frac{1+|\delta|}{2-|\delta|}
```

## ⚙️ Algorithm

```mermaid
flowchart LR
    A["v[n]"] --> B["FIFO, last N samples"]
    B -->|"every N/2 samples"| C["Hann window"]
    C --> D["rfft, magnitude"]
    D --> E["peak bin k_m in 40-80 Hz"]
    E --> F["larger neighbour, ratio"]
    F --> G["two-point correction"]
    G --> H["zero-order hold -> f_hat[n]"]
```

**Textbook form (Hann window).** Inverting the Hann ratio gives

```math
\hat\delta_{\mathrm{Hann}} = s\,\frac{2\rho - 1}{\rho + 1}, \qquad
\hat f = \left(k_m + \hat\delta\right)\frac{f_s}{N}
```

where $`s = +1`$ if the right neighbour is the larger one and $`s = -1`$ otherwise.

**What the code does.** Steps per completed frame:

1. $`X[k] = \mathrm{rfft}(w[n]\,v[n])`$ with the symmetric Hann window `np.hanning(N)`.
2. $`k_m = \arg\max |X[k]|`$ over bins with centre frequency in $`[40, 80)`$ Hz.
3. Choose the neighbour: right if $`|X[k_m+1]| \ge |X[k_m-1]|`$, else left.
4. Apply

```math
\hat\delta_{\mathrm{code}} = s\,\frac{|X[k_{adj}]|}{|X[k_m]| + |X[k_{adj}]|} = s\,\frac{\rho}{1+\rho}
```

   which is the inverse of the *rectangular*-window ratio.
5. $`\hat f = (k_m + \hat\delta_{\mathrm{code}})\, f_s/N`$; if outside $`(40, 80)`$ Hz, the nominal 60 Hz is returned.

Substituting the Hann ratio into the code's formula gives the closed-form error (in bins):

```math
\hat\delta_{\mathrm{code}} = \frac{1 + |\delta|}{3}
\quad\Longrightarrow\quad
\left|\hat\delta_{\mathrm{code}}\right| - |\delta| = \frac{1 - 2|\delta|}{3}
```

The error is zero only when the tone lies exactly midway between two bins and is largest ($`1/3`$ bin) when
the tone sits on a bin centre, where the sign is decided by whichever neighbour happens to be larger.

**Timing and causality.** Frames have length $`N`$ and hop $`N/2`$. A frame is evaluated at its last sample
and the value is held until the next frame completes; nothing is published before $`N`$ samples exist and
no future sample is used. Structural latency: $`N - 1`$ samples (1023 samples, 102.3 ms at defaults). The
spectral estimate itself refers to the frame centre, so the effective delay against a moving reference is
about $`(N-1)/2`$ samples plus a hold of $`0`$ to $`N/2-1`$ samples (≈ 51–102 ms at defaults).

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f2_window/ipdft.py`, class `IpDFTEstimator`.
- State: `deque` of the last $`N`$ samples, sample counter, index of the next frame end, held estimate
  `_f_est`, flag `_has_estimate`.
- Warm-up / validity: `valid = False` and nominal output until index $`N-1`$; afterwards `valid` stays `True`
  permanently. There is no signal-presence or band check on the flag.
- `window_size` ($`N`$): frame length. Sets the bin spacing $`f_s/N`$ (9.77 Hz at defaults), the first-output
  delay and the update interval $`N/2`$.
- `run_with_mask()` replays `update()` sample by sample and returns the values with the validity mask.
- The `timestamp` argument is ignored; a regular sampling grid is assumed.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, `tools/agent_spectral/exp1.py`).
> For a clean 60 Hz tone with $`N = 1024`$, $`f_s = 10`$ kHz: $`60\,N/f_s = 6.144`$, so $`k_m = 6`$,
> $`\delta = 0.144`$. The measured ratio is $`\rho = 0.617`$. The code's formula gives
> $`\hat\delta = 0.3815`$ → **62.32 Hz**; the Hann formula applied to the same spectrum gives
> $`\hat\delta = 0.1446`$ → **60.006 Hz**. The predicted error $`(1 - 2\cdot0.144)/3 = 0.237`$ bin
> $`= 2.32`$ Hz matches the measured RMSE (2.3200 Hz) and the `G1_E1_1_Pure_60Hz` entry of the coverage
> matrix (2.3200 Hz). The same expression predicts the other observations:
>
> | Clean tone, default $`N`$ | 58.594 Hz (bin centre) | 59.0 Hz | 60.0 Hz | 61.0 Hz | 63.477 Hz (mid-bin) |
> |---|---|---|---|---|---|
> | RMSE (Hz) | 3.26 | 2.99 | 2.32 | 1.65 | 0.0008 |
>
> | Clean 60 Hz tone, `window_size` | 256 | 512 | 1024 | 2048 | 4096 |
> |---|---|---|---|---|---|
> | RMSE (Hz) | 0.97 | 5.58 | 2.32 | 0.69 | 0.12 |
>
> The error is not monotonic in $`N`$ because it depends on where 60 Hz falls between bins. Since the error
> is a bias that moves with the true frequency, the estimator also distorts steps and ramps (demo: 2.65 Hz
> after the step to 59.5 Hz, where $`\delta = 0.093`$).

> [!NOTE]
> Two further observations, both verified by experiment: an all-zero input is reported as `valid` with
> 48.83 Hz (the first bin of the search band, because `argmax` of a zero spectrum is 0), and a clean 120 Hz
> tone is reported as `valid` with the nominal 60 Hz. Unlike `FFTPeak`, non-finite samples are not handled.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Causal frame timing: first output at $`N-1`$, timestamped at the frame end, no look-ahead. | Window/interpolator mismatch: bias up to $`f_s/(3N)`$ (3.26 Hz at defaults), 2.32 Hz at exactly 60 Hz. |
| Hann taper suppresses distant harmonics and inter-harmonics. | Bias depends on the true frequency, so dynamic responses are distorted, not only offset. |
| Deterministic and cheap: one real FFT every $`N/2`$ samples. | Long default frame (102.4 ms) gives slow, piecewise-constant output. |
| The textbook method (with the matching formula) is a standard synchrophasor building block. | `valid` is never withdrawn; silent or out-of-band input is still flagged valid. |
| | Two-point formula ignores the negative-frequency image; only about six bins separate it from the peak at defaults. |

## 📚 References

1. **(Primary)** T. Grandke, "Interpolation algorithms for discrete Fourier transforms of weighted signals," IEEE Trans. Instrumentation and Measurement, vol. 32, no. 2, 1983.
2. V. K. Jain, W. L. Collins, D. C. Davis, "High-accuracy analog measurements via interpolated FFT," IEEE Trans. Instrumentation and Measurement, vol. 28, no. 2, 1979.
3. F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," Proceedings of the IEEE, vol. 66, no. 1, 1978.
4. P. Romano, M. Paolone, "Enhanced interpolated-DFT for synchrophasor estimation in FPGAs: Theory, implementation, and validation of a PMU prototype," IEEE Trans. Instrumentation and Measurement, vol. 63, no. 12, 2014.
5. IEEE/IEC 60255-118-1:2018, "Measuring relays and protection equipment — Part 118-1: Synchrophasor for power systems — Measurements."
6. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772. (Benchmark context.)

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `1024` | `256`, `512`, `1024`, `2048`, `4096` | DFT frame length (samples). Larger → finer frequency resolution, higher latency, slower transient response. At fs=10 kHz: 1024→102.4 ms, 512→51.2 ms. |

## 📈 Simulation

![IpDFT on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/IpDFT.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 2.65 Hz | 102.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 2.97 Hz | 102.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 2.32 Hz | 102.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 2.32 Hz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 2.32 Hz | 98.0 % |
| `G1_E2_Gaussian_Noise` | 2.32 Hz | 94.9 % |
| `G2_E6_Freq_Step_60_to_59p5` | 2.59 Hz | 94.9 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 2.92 Hz | 98.0 % |
| `G3_E12_Phase_Jump` | 2.34 Hz | 94.9 % |
| `G3_E14_Noise_Harmonics` | 2.32 Hz | 94.9 % |
| `IBR_Nightmare` | 2.33 Hz | 98.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("IpDFT").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method IpDFT --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-ipdft
```

---

⬅️ [FFTPeak](Estimator-FFTPeak) · [All estimators](Estimators) · [Goertzel](Estimator-Goertzel) ➡️
