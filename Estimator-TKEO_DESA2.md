[🏠 Home](Home) › [Estimators](Estimators) › 🌊 Time-frequency operators › **TKEO_DESA2**

# Teager–Kaiser Energy Operator (DESA-2)

![registry id: TKEO_DESA2](https://img.shields.io/badge/registry%20id-TKEO__DESA2-1F3B64) ![family: Time-Frequency](https://img.shields.io/badge/family-Time--Frequency-1F3B64) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 169 samples · 16.9 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-169%20samples%20%C2%B7%2016.9%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `TeagerKaiserEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f6_time_frequency/teager_kaiser.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f6_time_frequency/teager_kaiser.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "smooth_win": 167}` |

---

> [!WARNING]
> **Not usable on noisy or distorted signals at the default sampling rate.** With $`f_s = 10`$ kHz and a
> 60 Hz fundamental the energy operator works on differences of nearly equal samples, and its output is
> dominated by noise at any realistic SNR: the default configuration is exact on a noise-free tone but
> shows 7–12 Hz RMSE at 30–40 dB SNR and still about 8 Hz at 80 dB. The hold logic keeps the output inside
> 40–80 Hz and flagged `valid`, so the failure is not signalled. Verified by experiment (see below).

> [!TIP]
> **Update, December 2026.** **Noise.** In the three-phase study of [#226](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/226) the method passes the clean-tone check and then reaches mean errors of 9.3 to 16.2 Hz at 40 dB SNR.

## 💡 Idea

The Teager–Kaiser energy operator (TKEO) measures, from three consecutive samples, a quantity proportional
to the squared product of amplitude and frequency of an oscillation. Applying the operator to the signal
and to its difference signal and taking the ratio cancels the amplitude and leaves the frequency. This is
the discrete energy separation algorithm DESA-2. It needs only five samples and no window, filter bank or
transform.

## 📐 Signal model

A single sinusoid with digital frequency $`\Omega = 2\pi f / f_s`$ (rad/sample), with amplitude and frequency
varying slowly compared with the carrier:

```math
x[n] = A\cos(\Omega n + \varphi)
```

The discrete energy operator and its value for this signal are

```math
\Psi\{x\}[n] = x^{2}[n] - x[n-1]\,x[n+1] = A^{2}\sin^{2}\Omega
```

For the symmetric difference $`y[n] = x[n+1] - x[n-1] = -2A\sin\Omega\,\sin(\Omega n + \varphi)`$:

```math
\Psi\{y\}[n] = 4A^{2}\sin^{4}\Omega
\quad\Longrightarrow\quad
1 - \frac{\Psi\{y\}[n]}{2\,\Psi\{x\}[n]} = \cos 2\Omega
```

The model has no noise term and no harmonics: the identities are exact only for a pure tone.

## ⚙️ Algorithm

```mermaid
flowchart LR
    A["v[n]"] --> B["5-sample buffer (centre = n-2)"]
    B --> C["Psi{x}, Psi{y}"]
    C --> D["Omega = 0.5 * acos(1 - Psi{y} / (2 Psi{x}))"]
    D --> E["gates: energy floor, 40-80 Hz, 5 Hz jump"]
    E --> F["moving average, smooth_win samples"]
    F --> G["f_hat[n]"]
```

**Textbook DESA-2.**

```math
\hat\Omega[n] = \frac12\arccos\!\left(1 - \frac{\Psi\{y\}[n]}{2\,\Psi\{x\}[n]}\right),
\qquad \hat f[n] = \frac{f_s}{2\pi}\,\hat\Omega[n]
```

**What the code does**, at every new sample, with the operator centred two samples in the past
($`x[n] \equiv v[\text{now}-2]`$):

1. $`\Psi_x = x^2[n] - x[n-1]x[n+1]`$; $`y[n] = x[n+1]-x[n-1]`$, $`y[n-1] = x[n]-x[n-2]`$,
   $`y[n+1] = x[n+2]-x[n]`$; $`\Psi_y = y^2[n] - y[n-1]\,y[n+1]`$.
2. **Energy floor**: if $`\Psi_x \le 10^{-4}`$ the previous accepted value is reused. Otherwise the argument
   $`1 - \Psi_y/(2\Psi_x)`$ is clamped to $`[-1, 1]`$ and the DESA-2 formula is applied.
3. **Band gate**: if the raw value is outside $`[40, 80]`$ Hz (or NaN) the previous accepted value is reused.
4. **Jump gate**: if the value differs from the previous buffered value by more than 5 Hz, the previous
   buffered value is reused.
5. The accepted value is pushed into a FIFO of length `smooth_win`; the output is the arithmetic mean of
   the FIFO once it is full.

The gates and the moving average are additions of this implementation, not part of DESA-2. The energy
floor is an absolute number, so it depends on the signal scaling: for a pure tone
$`\Psi_x = A^2\sin^2\Omega = 1.42\times10^{-3}A^2`$ at defaults, which falls below the floor for
$`A < 0.27`$ pu.

**Timing and causality.** There is no frame and no hop: a new value is produced at every sample from past
samples only. The operator needs two samples after its centre, which is implemented as a two-sample delay,
and the moving average adds a group delay of $`(W-1)/2`$ samples for $`W`$ = `smooth_win`. The effective
delay is therefore $`2 + (W-1)/2 = 85`$ samples (8.5 ms) at defaults, and a step is fully absorbed after
$`W + 1`$ samples. The first valid output appears at zero-based index $`W + 3 = 170`$ (17.0 ms), when the
FIFO is full. `structural_latency_samples()` returns $`W + 2 = 169`$, one sample less than the measured
first valid index.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f6_time_frequency/teager_kaiser.py`, class
  `TeagerKaiserEstimator`. The file header states it was ported from the project's earlier SGSMA code.
- State: `buf` (last five samples), `f_buf` (FIFO of the last `smooth_win` accepted raw frequencies),
  `last_valid_f` (last accepted value, initialised to the nominal 60 Hz).
- Warm-up / validity: nominal and `valid = False` until `f_buf` is full; from then on `valid` is always
  `True`. No later condition (low energy, gated samples, non-finite input) withdraws the flag.
- `smooth_win` ($`W`$): length of the moving average over raw frequency values. The default 167 samples is
  one 60 Hz cycle at 10 kHz (166.7 samples). Larger values reduce ripple and increase delay proportionally.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, `tools/agent_spectral/exp2.py`; unit-amplitude
> 60 Hz tone, 1 s, white Gaussian noise).
>
> | SNR | none | 80 dB | 60 dB | 40 dB | 30 dB |
> |---|---|---|---|---|---|
> | RMSE (Hz) | $`4\times10^{-11}`$ | 8.3 | 11.1 | 9.0 | 12.3 |
>
> *Cause.* At 10 kHz, $`\Omega = 0.0377`$ rad, so $`\Psi_x = \sin^2\Omega = 1.42\times10^{-3}`$ and
> $`\Psi_y = 4\sin^4\Omega \approx 8\times10^{-6}`$ for a unit tone. At 40 dB SNR the measured standard
> deviation of $`\Psi_x`$ is $`1.2\times10^{-2}`$, almost nine times its noise-free value; 42 % of the samples
> fall below the energy floor and only 3 % of the raw DESA-2 values land inside 40–80 Hz (7.5 % at 60 dB).
> The gates then replace almost every sample by the previous accepted one, and the few accepted values are
> themselves noise, so the averaged output wanders anywhere in the 40–80 Hz band while remaining `valid`.
>
> *Confirmation by sampling rate.* The noise gain scales as $`1/\sin^2\Omega`$. Running the same class at
> lower rates with a one-cycle `smooth_win` and 40 dB SNR gives 9.1 Hz RMSE at 10 kHz, 11.1 Hz at 2 kHz,
> 4.1 Hz at 1 kHz and 0.16 Hz at 500 Hz (1.8 Hz at 500 Hz with 30 dB).
>
> *Other observations.* A noise-free tone with 5 % third and 3 % fifth harmonic gives 5.6 Hz RMSE (mean
> estimate 54.6 Hz); the likely mechanism (hypothesis, not isolated) is that the differences amplify the
> harmonics, the raw values swing by more than the 5 Hz jump gate and the gate then holds wrong values. A clean
> 61 Hz tone of amplitude 0.005 pu is reported as 60.0 Hz and `valid`, because every sample is below the
> absolute energy floor. On noise-free steps and ramps the estimator is accurate and fast (0.5 Hz step
> settled after 168 samples), which is why its median over the coverage matrix (0.04 Hz) looks good while
> `G1_E2_Gaussian_Noise` (9.2 Hz) and `IBR_Nightmare` (10.2 Hz) fail.

> [!TIP]
> If this estimator is used at all, band-pass filter and decimate the input first so that $`\Omega`$ is
> not small, and normalise the amplitude so that the absolute energy floor is meaningful. These steps are
> not part of the registered estimator.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Five samples and a few multiplications per update; $`O(1)`$ apart from the moving average. | Extremely noise-sensitive when oversampled ($`\Omega \ll 1`$): 7–12 Hz RMSE at 30–80 dB SNR at 10 kHz. |
| Exact for a noise-free sinusoid of any frequency in band; no picket-fence effect, no nominal-frequency assumption. | Mono-component model: 5 % / 3 % harmonics alone give 5.6 Hz RMSE. |
| Short delay (8.5 ms effective at defaults) and per-sample output. | `valid` stays `True` after warm-up regardless of signal quality; failures are silent. |
| Amplitude cancels in the ratio (above the energy floor). | Absolute energy floor ($`10^{-4}`$) ties behaviour to signal scaling; low-amplitude input returns the held value. |
| | Gates (band, 5 Hz jump) can latch onto a wrong value; reported structural latency is one sample short of the first valid index. |

## 📚 References

1. **(Primary)** P. Maragos, J. F. Kaiser, T. F. Quatieri, "Energy separation in signal modulations with application to speech analysis," IEEE Trans. Signal Processing, vol. 41, no. 10, 1993.
2. J. F. Kaiser, "On a simple algorithm to calculate the 'energy' of a signal," IEEE ICASSP, 1990.
3. B. Boashash, "Estimating and interpreting the instantaneous frequency of a signal — Part 1: Fundamentals; Part 2: Algorithms and applications," Proceedings of the IEEE, vol. 80, no. 4, 1992.
4. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772. (Benchmark context.)

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `smooth_win` | `167` | `16`, `83`, `167`, `334` | Smoothing MA filter length (samples) |

## 📈 Simulation

![TKEO_DESA2 on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/TKEO_DESA2.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 10.51 Hz | 17.0 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 12.42 Hz | 17.0 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 7.24 Hz | 17.0 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 37.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.7 % |
| `G1_E2_Gaussian_Noise` | 9.19 Hz | 99.2 % |
| `G2_E6_Freq_Step_60_to_59p5` | 27.4 mHz | 99.2 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 3.3 mHz | 99.7 % |
| `G3_E12_Phase_Jump` | 0.0 mHz | 99.2 % |
| `G3_E14_Noise_Harmonics` | 1.96 Hz | 99.2 % |
| `IBR_Nightmare` | 10.23 Hz | 99.7 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("TKEO_DESA2").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method TKEO_DESA2 --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-tkeo_desa2
```

---

⬅️ [Hilbert_IF](Estimator-Hilbert_IF) · [All estimators](Estimators) · [MLP_Window](Estimator-MLP_Window) ➡️
