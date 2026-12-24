[🏠 Home](Home) › [Estimators](Estimators) › 📊 Window and spectral methods › **TFT**

# Taylor–Fourier Transform

![registry id: TFT](https://img.shields.io/badge/registry%20id-TFT-1F3B64) ![family: Spectral](https://img.shields.io/badge/family-Spectral-1F3B64) ![complexity: O(N²)](https://img.shields.io/badge/complexity-O%28N%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `TFTEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f2_window/tft.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f2_window/tft.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "nominal_hz": 60.0, "window_size": 512, "taylor_order": 2, "n_harmonics": 3}` |

---

> [!NOTE]
> `TFT` is the multi-harmonic extension of `DynamicPhasor`: same window, same least-squares
> machinery, same frequency formula and same frame timing. With `n_harmonics = 1` the two are identical.
> The harmonic basis is fixed at integer multiples of the **nominal** frequency; it is not adapted to the
> estimated frequency.

## 💡 Idea

The DFT projects a window of samples onto constant-amplitude sinusoids at the harmonic frequencies. The
Taylor–Fourier transform (TFT) replaces each constant amplitude with a low-order polynomial in time, so
every harmonic may change its amplitude and phase inside the window. Fitting all harmonics jointly keeps
their energy out of the fundamental's coefficients. The frequency is then read from the fundamental's
zeroth- and first-order Taylor coefficients.

## 📐 Signal model

With $`\tau = t - t_c`$ measured from the window centre and $`\omega_0 = 2\pi f_0`$:

```math
v(t) \approx \sum_{h=1}^{H} \mathrm{Re}\!\left\{ p_h(\tau)\, e^{\,j h\omega_0 t} \right\},
\qquad p_h(\tau) = \sum_{m=0}^{K} \left(A_{h,m} - jB_{h,m}\right)\tau^{m}
```

Sampled at $`t_n = n/f_s`$ (from the frame start), $`\tau_n = \left(n - \tfrac{N-1}{2}\right)/f_s`$:

```math
v[n] \approx \sum_{h=1}^{H}\sum_{m=0}^{K} \tau_n^{m}
\left[A_{h,m}\cos(h\omega_0 t_n) + B_{h,m}\sin(h\omega_0 t_n)\right]
```

There are $`2H(K+1)`$ real unknowns (18 at defaults: $`H = 3`$, $`K = 2`$). Harmonic orders are consecutive,
$`h = 1,\dots,H`$; the default therefore models 60, 120 and 180 Hz. Powers $`\tau^m`$ carry no $`1/m!`$ factor.

## ⚙️ Algorithm

```mermaid
flowchart LR
    A["v[n]"] --> B["buffer, N samples, hop N/2"]
    B --> C["theta = Phi_pinv * frame (H harmonics x (K+1) orders)"]
    C --> D["keep fundamental block: p0, p1, p2"]
    D --> E["f = f0 + Im(p1/p0) / 2pi"]
    D --> F["ROCOF, amplitude"]
    E --> G["band check, zero-order hold"]
    G --> H["f_hat[n]"]
```

1. **Design matrix** $`\Phi \in \mathbb{R}^{N \times 2H(K+1)}`$. For harmonic $`h`$ and order $`m`$, with column
   index $`c = 2\,[(h-1)(K+1) + m]`$:

```math
\Phi_{n,c} = \tau_n^{m}\cos(h\omega_0 t_n), \qquad \Phi_{n,c+1} = \tau_n^{m}\sin(h\omega_0 t_n)
```

2. **Hann-weighted least squares**, $`W = \mathrm{diag}(w)`$ with `np.hanning(N)`:

```math
\theta^{\star} = \Phi^{\dagger} v, \qquad \Phi^{\dagger} = (\Phi^{\top} W \Phi)^{-1}\Phi^{\top} W
```

   $`\Phi^{\dagger}`$ is computed once in `reset()` (`np.linalg.solve`, with a `lstsq` fallback if the normal
   matrix is singular).
3. **Fundamental coefficients** are the first $`2K+2`$ entries of $`\theta^{\star}`$:
   $`p_m = A_{1,m} - jB_{1,m}`$.
4. **Frequency, ROCOF, amplitude** at the window centre:

```math
\hat f = f_0 + \frac{B_{1,0}A_{1,1} - A_{1,0}B_{1,1}}{2\pi\left(A_{1,0}^{2} + B_{1,0}^{2}\right)},
\qquad
\widehat{\mathrm{ROCOF}} = \frac{1}{2\pi}\,\mathrm{Im}\!\left\{\frac{2p_2}{p_0} - \left(\frac{p_1}{p_0}\right)^{2}\right\}
```

   (ROCOF only for $`K \ge 2`$; amplitude $`\hat A = |p_0|`$.)
5. **Guards**: reject the frame if $`|p_0|^2`$ is non-finite or below $`10^{-20}`$, or if $`\hat f`$ is outside
   $`(40, 80)`$ Hz.

**Textbook versus implementation.** The Taylor–Fourier transform is defined as the full set of harmonic
Taylor coefficients, often evaluated with a filter bank at every sample. This implementation solves the
least-squares problem once per half window and uses only the fundamental's coefficients; the harmonic
coefficients are computed but discarded. The harmonic frequencies stay at $`h f_0`$, so when the grid
frequency is off-nominal the true $`h`$-th harmonic sits $`h\,\Delta f`$ away from its basis function and has to
be absorbed by the Taylor polynomial of that harmonic.

**Timing and causality.** Identical to `DynamicPhasor`: frames of $`N`$ samples with hop $`N/2`$, solved on
arrival of the last sample, value held until the next frame, no look-ahead. Structural latency is $`N-1`$
samples (511 samples, 51.1 ms). The number published is the model frequency at the window centre,
$`(N-1)/2`$ samples earlier, and it is held for up to $`N/2-1`$ samples, giving a lag of 25.6–51.1 ms
(38.4 ms on average) with respect to a moving reference. The source declares `latency_type = "causal"` for
this class and `"block"` for `DynamicPhasor`, although the frame timing code is the same.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f2_window/tft.py`, class `TFTEstimator`.
- State: sample buffer of length $`N`$ and fill counter, precomputed $`\Phi^{\dagger}`$ of size
  $`2H(K+1)\times N`$, held `_f_est`, `_rocof_est`, `_amp_est`, flag `_frame_valid`.
- Warm-up / validity: nominal and `valid = False` until index $`N-1`$; then the flag of the most recent frame
  is held. A rejected frame keeps the previous frequency but marks it invalid.
- `window_size` ($`N`$, minimum 8): observation length; trades noise averaging and harmonic separation
  against latency and smoothing of transients.
- `taylor_order` ($`K`$, clamped to 1–3): envelope polynomial order per harmonic; $`K = 2`$ adds ROCOF.
- `n_harmonics` ($`H \ge 1`$): number of consecutive harmonics included in the fit. Each added harmonic adds
  $`2(K+1)`$ unknowns and reduces the redundancy of the fit.
- `nominal_hz`: basis frequency $`f_0`$.
- The declared complexity in the class metadata is $`O(N^2)`$; the per-frame cost of the code is one
  matrix–vector product, $`O(N \cdot H \cdot K)`$.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, `tools/agent_spectral/exp2.py`).
> - Clean nominal tone: error at machine precision.
> - Clean tone with 5 % third and 3 % fifth harmonic: RMSE 0.33 mHz at 60 Hz and 0.36 mHz at 59.5 Hz,
>   against 2.0 mHz and 2.4 mHz for `DynamicPhasor` on the same signals. Note that the default $`H = 3`$
>   models the second and third harmonic but not the fifth.
> - Off-nominal bias, ramp lag and step response are the same as for `DynamicPhasor` to within a few µHz
>   to mHz: +1.4 mHz at 59 Hz, −11 mHz at 62 Hz, −0.16 Hz at 65 Hz; 38.9 ms lag on a −2 Hz/s ramp (mean
>   error +0.078 Hz); 50 % of a 0.5 Hz step after 35 ms.
> - In the demo figure (noise at 30–40 dB SNR) the two estimators are practically indistinguishable: there
>   the error is dominated by noise and by the structural lag, not by harmonics.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Joint fit removes modelled harmonics from the fundamental estimate (about 6× lower error than `DynamicPhasor` on the clean harmonic test). | Harmonic basis fixed at multiples of the nominal frequency; not adapted when the grid is off-nominal. |
| Exact at nominal; mHz-level bias within ±1 Hz. | Same structural lag as `DynamicPhasor` (26–51 ms at defaults); output updates every $`N/2`$ samples. |
| Returns ROCOF and amplitude as auxiliary outputs. | More unknowns per frame (18 at defaults) mean less noise averaging per coefficient than the single-harmonic fit. |
| Pseudo-inverse precomputed; cheap per frame. | Only consecutive orders $`1..H`$ can be modelled; with $`H = 3`$ the fifth and seventh harmonics are left to the Hann weighting. |
| Causal, with explicit frame rejection. | Bias grows with frequency offset (−0.16 Hz at 65 Hz), as for any fixed-basis Taylor–Fourier fit. |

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
| `window_size` | `512` | `128`, `256`, `512`, `1024` | Analysis window length N (samples). |
| `taylor_order` | `2` | `1`, `2`, `3` | Taylor polynomial order K. K=1 → frequency; K=2 → frequency + ROCOF. |
| `n_harmonics` | `3` | `1`, `2`, `3`, `5` | Number of harmonics modelled. Higher H → less harmonic-interference bias on fundamental frequency. |

## 📈 Simulation

![TFT on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/TFT.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 9.3 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 79.6 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 28.0 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 113.3 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 10.2 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 67.3 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 16.3 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 231.8 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 0.3 mHz | 97.4 % |
| `IBR_Nightmare` | 283.3 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("TFT").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method TFT --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-tft
```

---

⬅️ [DynamicPhasor](Estimator-DynamicPhasor) · [All estimators](Estimators) · [ZeroCrossing](Estimator-ZeroCrossing) ➡️
