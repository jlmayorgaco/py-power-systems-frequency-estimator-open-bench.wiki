[🏠 Home](Home) › [Estimators](Estimators) › 📊 Window and spectral methods › **FFTPeak**

# FFT Peak Search

![registry id: FFTPeak](https://img.shields.io/badge/registry%20id-FFTPeak-1F3B64) ![family: Spectral](https://img.shields.io/badge/family-Spectral-1F3B64) ![complexity: O(N log N)](https://img.shields.io/badge/complexity-O%28N%20log%20N%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `FFTPeakEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f2_window/fft_peak.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f2_window/fft_peak.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512}` |

---

> [!WARNING]
> The source docstring calls the peak refinement "Quinn's interpolation". The code implements the plain
> three-point **parabolic fit on linear magnitudes**, which is a different (and, with a Hann window, biased)
> interpolator. With the default configuration the estimate carries a deterministic bias of up to several
> tenths of a hertz that does not average out (see "Default-configuration behaviour" below). Treat this page
> as the description of a simple spectral baseline, not of a calibrated interpolated-DFT method.

> [!TIP]
> **Update, December 2026.** The offset is explained and has an opt-in correction ([#294](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/294), [#296](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/296)). The code fits a three-point parabola to linear Hann magnitudes, which is not Quinn's estimator; the docstring now says so. `interpolation_policy="hann-three-point-v1"` inverts the Hann main lobe instead: RMSE on a clean 60 Hz tone goes from 0.345 Hz to 0.005 Hz. With short windows many frames fall outside 40–80 Hz and are replaced by 60 Hz while still flagged valid, which hides the real error; that fallback is a known validity defect and is not fixed. The default is unchanged. Select it with `EstimatorRegistry.get("FFTPeak")(config={"fs": 10000.0, "interpolation_policy": "hann-three-point-v1"})`.
>
> **Validity.** An opt-in `validity_policy="in-band-v1"` withdraws `valid` when the frame has no in-band estimate ([#304](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/304)); it never changes the frequency and the default mask is unchanged. It does not catch everything: tone-free inputs, short windows and the first samples after a dropout can still be flagged valid ([#312](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/312)).

## 💡 Idea

A sinusoid concentrates its energy in one spectral line. Take the last $`N`$ samples, taper them with a Hann
window, compute the DFT, and look for the largest magnitude bin inside the admissible band (40–80 Hz). The
bin spacing $`f_s/N`$ is far too coarse for power-system work (19.5 Hz for $`N = 512`$ at 10 kHz), so the
location of the maximum is refined by fitting a parabola through the peak bin and its two neighbours.

## 📐 Signal model

Within one frame the voltage is assumed to be a single stationary tone plus disturbances that are far from
the fundamental in frequency:

```math
v[n] = A\cos\!\left(2\pi \frac{f}{f_s}\, n + \varphi\right) + e[n], \qquad n = 0,\dots,N-1
```

Frequency, amplitude and phase are constant over the frame. Writing the tone frequency in bins,

```math
\frac{f\,N}{f_s} = k_p + \delta, \qquad k_p \in \mathbb{Z},\; |\delta| \le \tfrac12 ,
```

the task is to find the integer $`k_p`$ (coarse search) and the fractional offset $`\delta`$ (interpolation).

## ⚙️ Algorithm

```mermaid
flowchart LR
    A["v[n]"] --> B["FIFO, last N samples"]
    B -->|"every N/2 samples"| C["Hann window"]
    C --> D["rfft, magnitude"]
    D --> E["arg max in 40-80 Hz"]
    E --> F["3-point parabolic fit"]
    F --> G["zero-order hold"]
    G --> H["f_hat[n]"]
```

For each completed frame:

1. Window and transform:

```math
X[k] = \sum_{n=0}^{N-1} w[n]\, v[n]\, e^{-j 2\pi k n / N}, \qquad
w[n] = \tfrac12\left(1 - \cos\frac{2\pi n}{N-1}\right)
```

2. Coarse search over the bins whose centre frequency lies in $`[40, 80)`$ Hz:

```math
k_p = \arg\max_{k}\; |X[k]|
```

3. Parabolic refinement with $`\alpha = |X[k_p-1]|`$, $`\beta = |X[k_p]|`$, $`\gamma = |X[k_p+1]|`$:

```math
\hat\delta = \frac12\,\frac{\alpha - \gamma}{\alpha - 2\beta + \gamma}, \qquad
\hat f = \left(k_p + \hat\delta\right)\frac{f_s}{N}
```

   $`\hat\delta = 0`$ if the denominator is below $`10^{-12}`$ in magnitude or the peak sits on the edge of the spectrum.

4. If $`\hat f`$ falls outside $`(40, 80)`$ Hz the nominal 60 Hz is returned for that frame.

**Textbook versus implementation.** The parabola is exact only when the main lobe is itself parabolic. The
usual remedies are to fit the parabola to *log*-magnitudes, or to use the window-specific two-point formula
(for Hann, $`\hat\delta = (2\rho - 1)/(\rho + 1)`$ with $`\rho`$ the ratio of the larger neighbour to the peak).
The implementation uses raw linear magnitudes, so the Hann main-lobe shape is not matched and $`\hat\delta`$
is pulled towards the bin centre.

**Timing and causality.** A frame is evaluated when sample index $`n`$ satisfies $`n \ge N-1`$ and
$`(n - (N-1)) \bmod (N/2) = 0`$, i.e. frames overlap by 50 %. The result is published at the **last** sample
of its frame and held until the next frame completes; no future sample is used. The structural latency is
$`N - 1`$ samples (511 samples, 51.1 ms at defaults): the first valid output. Because a symmetric window
weights the middle of the frame most, the value describes the frequency around the frame *centre*, so the
effective delay with respect to a moving reference is about $`(N-1)/2`$ samples plus the hold time
($`0`$ to $`N/2 - 1`$ samples), roughly 26–51 ms at defaults.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f2_window/fft_peak.py`, class `FFTPeakEstimator`.
- State: a `deque` with the last $`N`$ samples, a sample counter, the precomputed Hann window (`np.hanning`,
  symmetric, zero end points), the held estimate `_f_est` and the availability flag `_available`.
- Warm-up / validity: outputs are nominal and `valid = False` until the first frame completes. A frame is
  marked available when the buffer is not constant (`np.ptp > 0`) and at least one DFT bin lies inside
  40–80 Hz. The flag is held between frames. A non-finite input sample calls `reset()` and restarts acquisition.
- `window_size` ($`N`$): frame length. It sets the bin spacing $`f_s/N`$, the first-output delay $`N-1`$ and the
  update interval $`N/2`$. With $`N = 64`$ at 10 kHz no bin falls inside the band and the estimator never
  becomes valid.
- `run()` is a separate batch implementation of the same frame grid; it returns values only (no mask).

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, `tools/agent_spectral/exp1.py`).
> On a noise-free steady tone the default estimator ($`N = 512`$, bin spacing 19.53 Hz) is biased:
>
> | True frequency (Hz) | 58.594 (bin centre) | 59.0 | 59.5 | 60.0 | 60.5 | 61.0 |
> |---|---|---|---|---|---|---|
> | Mean estimate − truth (Hz) | −0.0004 | −0.10 | −0.22 | −0.34 | −0.46 | −0.57 |
>
> The scatter around these means is about 1 mHz, so the error is a systematic bias, not noise. It explains
> the 0.34 Hz RMSE on `G1_E1_1_Pure_60Hz` in the coverage matrix and the demo values (0.22 Hz after the step
> to 59.5 Hz, 0.35 Hz at 60 Hz with harmonics). The cause is the interpolator, not leakage from the
> negative-frequency image: a complex exponential at 60 Hz (which has no image) gives 59.655 Hz with the
> code's linear-magnitude parabola, 60.11 Hz with a log-magnitude parabola and 60.03 Hz with the Hann
> two-point formula. The bias changes with the window length (clean 60 Hz tone: 7.4 Hz for $`N = 128`$,
> 1.3 Hz for 256, 0.34 Hz for 512, 0.33 Hz for 1024, 0.26 Hz for 2048) because the fractional offset
> $`\delta`$ of 60 Hz changes with $`N`$.

> [!NOTE]
> The validity flag only tests that the frame is not constant. A tone outside the band is not rejected: a
> clean 120 Hz input produces "valid" outputs near 67.7 Hz (the search picks the largest leakage bin inside
> 40–80 Hz). Verified by experiment.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Simple and fully causal; output is timestamped at the frame end, no look-ahead. | Deterministic interpolation bias of 0.1–0.6 Hz around 60 Hz at defaults (linear-magnitude parabola on a Hann main lobe). |
| Hann taper gives low side lobes, so harmonics and inter-harmonics far from 60 Hz have little influence. | Bin spacing $`f_s/N`$ is very coarse at 10 kHz; only one or two bins lie in 40–80 Hz for $`N = 512`$. |
| Noise is averaged over the whole frame; scatter on a clean or mildly noisy tone is at the mHz level. | Stationary-tone model: steps and ramps are smeared over the frame; effective delay ≈ half a frame plus the hold. |
| Cost per frame is one length-$`N`$ real FFT, evaluated only every $`N/2`$ samples. | Output is piecewise constant (updates every $`N/2`$ samples); no ROCOF output. |
| No tuning beyond the frame length. | Out-of-band tones are not flagged invalid; small $`N`$ (64) never yields a valid output at 10 kHz. |

## 📚 References

1. **(Primary)** F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," Proceedings of the IEEE, vol. 66, no. 1, 1978.
2. V. K. Jain, W. L. Collins, D. C. Davis, "High-accuracy analog measurements via interpolated FFT," IEEE Trans. Instrumentation and Measurement, vol. 28, no. 2, 1979.
3. T. Grandke, "Interpolation algorithms for discrete Fourier transforms of weighted signals," IEEE Trans. Instrumentation and Measurement, vol. 32, no. 2, 1983.
4. B. G. Quinn, "Estimating frequency by interpolation using Fourier coefficients," IEEE Trans. Signal Process., 42(5), 1264-1268, 1994. *As cited in the source docstring; the implemented interpolator is the three-point parabolic fit, not the estimator of this paper.*
5. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772. (Benchmark context.)

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `64`, `128`, `256`, `512`, `1024`, `2048` | FFT window length (samples). Larger → finer frequency resolution but higher latency and slower transient tracking. At fs=10 kHz: 512→51.2 ms, 256→25.6 ms. |

## 📈 Simulation

![FFTPeak on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/FFTPeak.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 222.6 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 78.7 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 348.6 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 367.1 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 344.8 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 344.9 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 255.8 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 176.3 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 356.8 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 344.8 mHz | 97.4 % |
| `IBR_Nightmare` | 414.0 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("FFTPeak").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method FFTPeak --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-fftpeak
```

---

⬅️ [RAEKF](Estimator-RAEKF) · [All estimators](Estimators) · [IpDFT](Estimator-IpDFT) ➡️
