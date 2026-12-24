[🏠 Home](Home) › [Estimators](Estimators) › 🌊 Time-frequency operators › **Hilbert_IF**

# Hilbert Instantaneous Frequency

![registry id: Hilbert_IF](https://img.shields.io/badge/registry%20id-Hilbert__IF-1F3B64) ![family: TimeFrequency](https://img.shields.io/badge/family-TimeFrequency-1F3B64) ![complexity: O(N·S)](https://img.shields.io/badge/complexity-O%28N%C2%B7S%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 649 samples · 64.9 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-649%20samples%20%C2%B7%2064.9%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `HilbertFrequencyEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f6_time_frequency/hilbert_freq.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f6_time_frequency/hilbert_freq.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "fir_order": 63, "smoothing_win": 10, "hop_size": 16}` |

---

> [!WARNING]
> The name suggests a sample-by-sample instantaneous frequency from a Hilbert transformer. The code is a
> **frame-based** estimator: a complex band-pass FIR centred on a hard-coded 60 Hz produces eleven analytic
> samples at the end of a 650-sample frame, and the output is the mean of their ten phase increments,
> refreshed every 16 samples. It is a narrow-band analytic-filter phase-slope estimator with about 33 ms of
> group delay, not a wide-band Hilbert demodulator.

## 💡 Idea

A real sinusoid $`A\cos\varphi(t)`$ can be completed to the analytic signal $`A e^{j\varphi(t)}`$ by adding its
Hilbert transform as the imaginary part. The instantaneous frequency is then the time derivative of the
phase. In discrete time, the analytic signal is obtained with a complex FIR filter that passes positive
frequencies around the fundamental and rejects the negative-frequency image, and the derivative becomes
the phase rotation between consecutive analytic samples.

## 📐 Signal model

```math
v[n] = a[n]\cos\varphi[n] + e[n], \qquad
z[n] = a[n]\,e^{\,j\varphi[n]}, \qquad
f[n] = \frac{f_s}{2\pi}\left(\varphi[n] - \varphi[n-1]\right)
```

The model is mono-component: one slowly modulated tone inside the filter pass-band (roughly 20–100 Hz).
Whatever else survives the filter (noise, DC, second harmonic) perturbs the phase directly.

## ⚙️ Algorithm

```mermaid
flowchart LR
    A["v[n]"] --> B["FIFO, last L = 650 samples"]
    B -->|"every hop = 16 samples"| C["normalise by frame peak"]
    C --> D["complex band-pass FIR, 640 taps (11 outputs)"]
    D --> E["phase increments between consecutive outputs"]
    E --> F["mean of 10 increments"]
    F --> G["amplitude and band checks, zero-order hold"]
    G --> H["f_hat[n]"]
```

**Textbook form.** $`z[n] = v[n] + j\,\mathcal{H}\{v\}[n]`$, $`\hat f[n] = \frac{f_s}{2\pi}\arg\{z[n]\,z^{*}[n-1]\}`$,
optionally low-pass filtered.

**What the code does.** Let $`M`$ = `fir_order` (63), $`S = \mathrm{round}(f_s/1000)`$ (10 at 10 kHz) and
$`Q`$ = `smoothing_win` (10).

1. **Prototype** on a coarse grid $`t_m = \left(m - \tfrac{M}{2}\right) S/f_s`$, $`m = 0,\dots,M`$: a Kaiser-windowed
   ($`\beta = 10`$) low-pass with 40 Hz cut-off, shifted to +60 Hz:

```math
g_m = \mathrm{sinc}(80\,t_m)\;w_{\mathrm{Kaiser}}[m], \qquad
h_m = g_m\, e^{\,j 2\pi\cdot 60\, t_m}
```

2. **Kernel**: every tap is repeated $`S`$ times (equivalent to averaging $`S`$ consecutive input samples
   before each tap) and scaled by $`2/(S\sum_m g_m)`$, giving $`(M+1)S = 640`$ complex taps $`k[j]`$ and unit
   gain for a unit-amplitude 60 Hz cosine.
3. **Frame**: the last $`L = (M+1)S + Q = 650`$ samples, divided by their peak absolute value.
4. **Analytic samples** (`np.correlate`, mode `valid`), one input sample apart:

```math
z[i] = \sum_{j=0}^{(M+1)S-1} v_{\mathrm{frame}}[i+j]\; k^{*}[j], \qquad i = 0,\dots,Q
```

5. **Frequency** as the mean phase increment:

```math
\hat f = \frac{f_s}{2\pi}\cdot\frac{1}{Q}\sum_{i=1}^{Q}\arg\!\left\{ z[i]\, z^{*}[i-1] \right\}
```

6. **Guards**: the frame is unresolved if $`\min_i |z[i]| < 0.1`$ (relative to the frame peak) or if $`\hat f`$
   is outside $`[40, 80]`$ Hz.

Optional `robust_policy = "median5"` (not the default) applies a five-sample running median to the frame
before the FIR, to remove isolated impulses; it lengthens the frame by four samples.

**Timing and causality.** A frame is evaluated when its last sample arrives and then every `hop_size`
samples; the value is held in between and no future sample is used. Structural latency is $`L - 1 = 649`$
samples (64.9 ms): the first valid output. The FIR is symmetric about its middle, so each analytic sample
refers to the centre of its 640-tap aperture, and the ten increments are centred $`Q/2`$ samples before
the frame end. The effective delay is therefore about $`319.5 + 5 \approx 325`$ samples (32.5 ms), plus a
hold of 0–15 samples.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f6_time_frequency/hilbert_freq.py`, class
  `HilbertFrequencyEstimator`; frame timing and guards are inherited from `CausalWindowEstimator` in
  `src/openfreqbench/estimators/monophasic/_causal_window.py`.
- State (base class): `deque` of the last $`L`$ samples, countdown to the next solve, held frequency and
  validity flag; plus the precomputed complex kernel.
- Warm-up / validity: nominal and `valid = False` until $`L`$ samples are present. Each solve resets the output
  to nominal/invalid and sets it valid only if the frame peak exceeds $`10^{-12}`$, the frame is not constant,
  the solver returns a finite value and that value is within 40–80 Hz. A non-finite sample or timestamp
  clears the buffer, so the output is invalid for the next $`L`$ samples.
- `fir_order` ($`M`$, odd, 31–1023): number of coarse taps minus one. The aperture is $`(M+1)S`$ samples
  (64 ms at defaults); longer filters are more selective and slower.
- `smoothing_win` ($`Q`$, 1–256): number of phase increments averaged; it also lengthens the frame by $`Q`$.
- `hop_size` (default 16, in the default configuration but not in the tuning specification): number of
  samples between solves, i.e. the output refresh interval.
- The pass-band centre (60 Hz) and half-width (40 Hz) are constants in the code, independent of the nominal
  frequency setting.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, `tools/agent_spectral/exp2.py`).
> - Measured kernel gain relative to 60 Hz: 0.90 at 40 and 80 Hz, 0.50 at 20 and 100 Hz, 0.10 (−20 dB) at
>   DC and at 120 Hz, below $`10^{-5}`$ at −60 Hz (the image), 180 Hz and 300 Hz. Odd harmonics and the image
>   are strongly rejected; a DC offset or a second harmonic is attenuated by only 20 dB.
> - Clean tones between 45 and 75 Hz: RMSE below 0.7 mHz, 93.5 % of a 1 s trace valid (everything after
>   the first 649 samples).
> - Clean −2 Hz/s ramp: mean error +0.066 Hz, i.e. a lag of 33.2 ms, consistent with the delay derived
>   above. Clean 0.5 Hz step: 50 % after 32.9 ms, within 5 mHz after 40.9 ms.
> - A single NaN sample makes the output invalid for exactly 650 samples.
>
> The larger coverage-matrix errors on `G3_E12_Phase_Jump` (0.46 Hz) and `IBR_Nightmare` (0.68 Hz) are
> expected for a phase-derivative method, since a phase discontinuity is a frequency impulse for this
> estimator; this last remark is a hypothesis and was not isolated experimentally.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| No picket-fence or interpolation bias; sub-mHz error on clean tones over the whole 45–75 Hz range. | About 33 ms effective delay and 64.9 ms before the first valid output. |
| Strong rejection of the negative-frequency image and of odd harmonics (below $`10^{-5}`$). | DC and second harmonic are only 20 dB down; pass-band centre is hard-coded at 60 Hz. |
| Refreshes every 16 samples, much faster than the half-window hop of the DFT-based estimators. | Not a per-sample instantaneous frequency: output is a 10-increment average, piecewise constant. |
| Explicit validity: low analytic amplitude, out-of-band result or a data gap withdraws the flag. | A phase jump produces a transient frequency excursion lasting about one aperture. |
| Optional median pre-filter for isolated impulses. | Each solve is a 640-tap complex correlation over 11 positions; a gap costs a full 650-sample re-acquisition. |

## 📚 References

1. **(Primary)** B. Boashash, "Estimating and interpreting the instantaneous frequency of a signal — Part 1: Fundamentals; Part 2: Algorithms and applications," Proceedings of the IEEE, vol. 80, no. 4, 1992.
2. F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," Proceedings of the IEEE, vol. 66, no. 1, 1978.
3. F. Milano and Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020, Ch. 1 (definitions of frequency; relevant to the meaning of instantaneous frequency during transients).
4. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772. (Benchmark context.)

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `fir_order` | `63` | `31`, `63`, `127`, `255` | Analytic FIR order on the boxcar-averaged sample grid. |
| `smoothing_win` | `10` | `1`, `5`, `10`, `20`, `50` | Number of raw phase increments to average. |

## 📈 Simulation

![Hilbert_IF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/Hilbert_IF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 19.2 mHz | 64.9 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 70.8 mHz | 64.9 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 67.9 mHz | 64.9 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 63.7 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.6 mHz | 98.7 % |
| `G1_E2_Gaussian_Noise` | 25.5 mHz | 96.8 % |
| `G2_E6_Freq_Step_60_to_59p5` | 63.7 mHz | 96.8 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 12.9 mHz | 98.7 % |
| `G3_E12_Phase_Jump` | 456.4 mHz | 96.8 % |
| `G3_E14_Noise_Harmonics` | 0.6 mHz | 96.8 % |
| `IBR_Nightmare` | 679.2 mHz | 98.7 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("Hilbert_IF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method Hilbert_IF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-hilbert_if
```

---

⬅️ [ESPRIT](Estimator-ESPRIT) · [All estimators](Estimators) · [TKEO_DESA2](Estimator-TKEO_DESA2) ➡️
