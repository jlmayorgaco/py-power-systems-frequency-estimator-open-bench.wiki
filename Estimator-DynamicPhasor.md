[🏠 Home](Home) › [Estimators](Estimators) › 📊 Window and spectral methods › **DynamicPhasor**

# Dynamic Phasor

![registry id: DynamicPhasor](https://img.shields.io/badge/registry%20id-DynamicPhasor-1F3B64) ![family: Window](https://img.shields.io/badge/family-Window-1F3B64) ![complexity: O(N·K)](https://img.shields.io/badge/complexity-O%28N%C2%B7K%29-6B7280) ![output: block](https://img.shields.io/badge/output-block-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `DynamicPhasorEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f2_window/dynamic_phasor.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f2_window/dynamic_phasor.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "nominal_hz": 60.0, "window_size": 512, "taylor_order": 2}` |

---

## 💡 Idea

A static phasor assumes constant amplitude and phase over the observation window, which fails during
power-system dynamics. The dynamic-phasor (Taylor–Fourier) approach lets the complex envelope of the
fundamental vary inside the window and approximates it by a low-order Taylor polynomial around the window
centre. The polynomial coefficients are obtained by weighted least squares; the ratio of the first-order to
the zeroth-order coefficient gives the frequency deviation from nominal directly, without any spectral
peak search.

## 📐 Signal model

Around the centre $`t_c`$ of an $`N`$-sample window, with $`\tau = t - t_c`$ and $`\omega_0 = 2\pi f_0`$:

```math
v(t) \approx \mathrm{Re}\!\left\{ p(\tau)\, e^{\,j\omega_0 t} \right\}, \qquad
p(\tau) = \sum_{m=0}^{K} p_m\, \tau^{m}, \qquad p_m = A_m - jB_m
```

In real form, sampled at $`t_n = n/f_s`$ (counted from the start of the frame) and
$`\tau_n = \left(n - \tfrac{N-1}{2}\right)/f_s`$:

```math
v[n] \approx \sum_{m=0}^{K} \tau_n^{m}\left[A_m\cos(\omega_0 t_n) + B_m\sin(\omega_0 t_n)\right]
```

The unknown vector is $`\theta = [A_0, B_0, A_1, B_1, \dots, A_K, B_K]^{\top}`$ ($`2K+2`$ reals). The powers
$`\tau^m`$ are used without the $`1/m!`$ factor, so $`p_m`$ equals the $`m`$-th derivative of the envelope
divided by $`m!`$. Only the fundamental is modelled; harmonics are left to the window to suppress.

## ⚙️ Algorithm

```mermaid
flowchart LR
    A["v[n]"] --> B["buffer, N samples, hop N/2"]
    B --> C["theta = Phi_pinv * frame (precomputed Hann-weighted LS)"]
    C --> D["p0 = A0 - jB0, p1 = A1 - jB1, p2 = A2 - jB2"]
    D --> E["f = f0 + Im(p1/p0) / 2pi"]
    D --> F["ROCOF, amplitude"]
    E --> G["band check, zero-order hold"]
    G --> H["f_hat[n]"]
```

1. **Design matrix** $`\Phi \in \mathbb{R}^{N\times(2K+2)}`$ with columns
   $`\Phi_{n,2m} = \tau_n^m\cos(\omega_0 t_n)`$ and $`\Phi_{n,2m+1} = \tau_n^m\sin(\omega_0 t_n)`$.
2. **Weighted least squares** with $`W = \mathrm{diag}(w)`$, $`w`$ the symmetric Hann window (`np.hanning`):

```math
\theta^{\star} = \arg\min_{\theta}\,\bigl\| W^{1/2}\,(v - \Phi\theta) \bigr\|^{2}
= \underbrace{(\Phi^{\top} W \Phi)^{-1}\Phi^{\top} W}_{\Phi^{\dagger}}\; v
```

   $`\Phi^{\dagger}`$ depends only on $`N`$, $`K`$, $`f_0`$, $`f_s`$ and is computed once in `reset()`; each frame costs
   one $`(2K+2)\times N`$ matrix–vector product.
3. **Frequency** at the window centre ($`\tau = 0`$), from the phase derivative of $`p(\tau)`$:

```math
\hat f = f_0 + \frac{1}{2\pi}\,\mathrm{Im}\!\left\{\frac{p_1}{p_0}\right\}
       = f_0 + \frac{B_0 A_1 - A_0 B_1}{2\pi\,(A_0^{2} + B_0^{2})}
```

4. **ROCOF** (only if $`K \ge 2`$) and amplitude, returned as auxiliary outputs:

```math
\widehat{\mathrm{ROCOF}} = \frac{1}{2\pi}\,\mathrm{Im}\!\left\{\frac{2p_2}{p_0} - \left(\frac{p_1}{p_0}\right)^{2}\right\},
\qquad \hat A = \sqrt{A_0^{2}+B_0^{2}}
```

5. **Guards**: the frame is rejected if $`A_0^2 + B_0^2`$ is non-finite or below $`10^{-20}`$, or if $`\hat f`$ is
   outside $`(40, 80)`$ Hz.

**Textbook versus implementation.** The model and the WLS solution follow the Taylor–Fourier formulation.
Two points differ from the way it is normally used in a PMU. First, the estimate is evaluated at the window
*centre* but published at the window *end* (see below). Second, the basis is fixed at $`f_0`$: there is no
frequency feedback or resampling, so accuracy degrades as the true frequency moves away from nominal.
With `taylor_order = 0` the model has no derivative term and the output is the constant $`f_0`$.

**Timing and causality.** Frames of $`N`$ samples overlap by 50 % (hop $`N/2`$). A frame is solved when its
last sample arrives and the result is held until the next frame; no future sample is used. Structural
latency: $`N-1`$ samples (511 samples, 51.1 ms). The published number is the model's frequency at the
window centre, $`(N-1)/2`$ samples (25.6 ms) before the publication instant, and it is then held for up to
$`N/2 - 1`$ further samples. The estimator therefore lags a moving reference by 25.6–51.1 ms, 38.4 ms on
average. This is structural latency and is visible in the metrics; it is not compensated.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f2_window/dynamic_phasor.py`, class `DynamicPhasorEstimator`.
- State: sample buffer of length $`N`$ with fill counter (the last $`N/2`$ samples are shifted to the front after
  each frame), precomputed $`\Phi^{\dagger}`$, held `_f_est`, `_rocof_est`, `_amp_est`, flag `_frame_valid`.
- Warm-up / validity: nominal and `valid = False` until index $`N-1`$. Afterwards `valid` reflects the most
  recent frame: if a frame is rejected by the guards, the previous frequency is kept but flagged invalid
  until a later frame passes.
- `window_size` ($`N`$, minimum 8): observation length. Longer windows average more noise and narrow the
  pass-band around $`f_0`$ (better harmonic rejection), at the price of latency and a stronger smoothing of
  steps and ramps.
- `taylor_order` ($`K`$, clamped to 0–3): polynomial order of the envelope. $`K = 0`$ returns $`f_0`$ always,
  $`K = 1`$ is the minimum for frequency, $`K = 2`$ adds the ROCOF output, $`K = 3`$ widens the frequency range
  over which the model is accurate.
- `nominal_hz`: centre frequency $`f_0`$ of the basis (must lie inside 40–80 Hz).

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, `tools/agent_spectral/exp2.py`; noise-free
> signals unless stated).
> - Exactly nominal tone: error at machine precision ($`10^{-14}`$ Hz), as in the coverage matrix.
> - Off-nominal steady tone: bias of −1.4 mHz at 61 Hz, +1.4 mHz at 59 Hz, −11 mHz at 62 Hz and −0.16 Hz
>   at 65 Hz, because the polynomial envelope cannot represent a large constant frequency offset over a
>   51 ms window. With $`K = 3`$ the bias at 59 Hz falls below 1 µHz.
> - Ramp of −2 Hz/s: mean error +0.078 Hz, i.e. a lag of 38.8 ms, in agreement with the half-window plus
>   average hold derived above. This lag, not noise, is the 0.08 Hz in the demo figure.
> - Step 60 → 59.5 Hz: the output takes the values 59.99, 59.56, 59.50 Hz at the three frame ends following
>   the step; it crosses 50 % after 35 ms and is settled 61 ms after the step.
> - A single non-finite sample invalidates every frame that contains it (about $`N`$ samples).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| No picket-fence effect: exact at nominal, mHz-level bias within ±1 Hz of nominal at defaults. | Basis fixed at $`f_0`$; bias grows quickly with the frequency offset (−0.16 Hz at 65 Hz). |
| Envelope model tolerates slow amplitude and phase modulation inside the window. | Estimate refers to the window centre but is published at the window end: 26–51 ms lag at defaults. |
| Also returns ROCOF ($`K \ge 2`$) and amplitude. | Output updates only every $`N/2`$ samples (25.6 ms). |
| Per-frame cost is one small matrix–vector product; the pseudo-inverse is precomputed. | Harmonics are not modelled (see `TFT`); rejection relies on the Hann weighting only. |
| Causal, with explicit rejection of frames with negligible amplitude or out-of-band result. | Higher $`K`$ increases noise sensitivity; $`K = 0`$ is a degenerate setting that outputs $`f_0`$. |

## 📚 References

1. **(Primary)** J. A. de la O Serna, "Dynamic phasor estimates for power system oscillations," IEEE Trans. Instrumentation and Measurement, vol. 56, no. 5, 2007.
2. M. A. Platas-Garza, J. A. de la O Serna, "Dynamic phasor and frequency estimates through maximally flat differentiators," IEEE Trans. Instrumentation and Measurement, vol. 59, no. 7, 2010.
3. A. G. Phadke, J. S. Thorp, *Synchronized Phasor Measurements and Their Applications*, Springer, 2008.
4. IEEE/IEC 60255-118-1:2018, "Measuring relays and protection equipment — Part 118-1: Synchrophasor for power systems — Measurements."
5. F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," Proceedings of the IEEE, vol. 66, no. 1, 1978.
6. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772. (Benchmark context.)

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `128`, `256`, `512`, `1024` | Analysis window length N. Larger → lower bias on slowly varying signals; smaller → faster transient response. |
| `taylor_order` | `2` | `0`, `1`, `2`, `3` | Taylor polynomial order K for the phasor envelope. K=1 gives instantaneous frequency; K=2 adds ROCOF. |

## 📈 Simulation

![DynamicPhasor on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/DynamicPhasor.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 9.3 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 79.6 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 27.9 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 114.7 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 10.0 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 67.4 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 16.2 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 241.8 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 1.2 mHz | 97.4 % |
| `IBR_Nightmare` | 286.7 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("DynamicPhasor").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method DynamicPhasor --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-dynamicphasor
```

---

⬅️ [Goertzel](Estimator-Goertzel) · [All estimators](Estimators) · [TFT](Estimator-TFT) ➡️
