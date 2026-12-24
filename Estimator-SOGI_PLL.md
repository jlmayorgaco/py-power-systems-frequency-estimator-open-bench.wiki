[🏠 Home](Home) › [Estimators](Estimators) › 🔁 Phase- and frequency-locked loops › **SOGI_PLL**

# SOGI-based PLL

![registry id: SOGI_PLL](https://img.shields.io/badge/registry%20id-SOGI__PLL-1F3B64) ![family: PLL](https://img.shields.io/badge/family-PLL-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 167 samples · 16.7 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-167%20samples%20%C2%B7%2016.7%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `SOGIPllEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f0_pll/sogi_pll.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f0_pll/sogi_pll.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "nominal_hz": 60.0, "k_sogi": 1.4142135623730951, "settling_time_s": 0.06, "kp_scale": 1.0, "ki_scale": 1.0, "output_smoothing": 0.015, "f_min_hz": null, "f_max_hz": null}` |

---

> [!NOTE]
> `SOGI_PLL` and `SRF_PLL` share the same structure (SOGI quadrature generator + q-axis phase detector +
> PI). `SOGI_PLL` differs in three places: the phase error is divided by the estimated amplitude, the PI
> gains are derived from a settling time, and the reported frequency is low-pass filtered.

## 💡 Idea

A single-phase voltage has no second axis from which to build a rotating vector. The SOGI-PLL creates one:
a second-order generalized integrator (SOGI) tuned at the estimated frequency outputs a filtered copy of the
input and a copy delayed by 90°. The pair is rotated by the estimated angle; the resulting q-axis component
is the phase error of a conventional PI phase-locked loop, whose output is the frequency estimate. The
estimated frequency is fed back to retune the SOGI, which makes the quadrature generator frequency-adaptive.
PLLs of this kind are the usual way to obtain a local bus-frequency signal from a voltage waveform
(Milano & Ortega, 2020, Ch. 3).

## 📐 Signal model

```math
v(t) = A\sin\varphi(t), \qquad f(t) = \frac{1}{2\pi}\frac{d\varphi}{dt}
```

The quadrature pair is produced by the SOGI transfer functions

```math
\frac{V_\alpha(s)}{V(s)} = \frac{k\hat\omega s}{s^2 + k\hat\omega s + \hat\omega^2},
\qquad
\frac{V_\beta(s)}{V(s)} = \frac{k\hat\omega^2}{s^2 + k\hat\omega s + \hat\omega^2}
```

which give $`v_\alpha = A\sin\varphi`$ and $`v_\beta = -A\cos\varphi`$ when $`\hat\omega`$ equals the input
frequency. The code realises them with the states $`v_\alpha`$ and $`x_\beta = \int v_\alpha\,dt`$:

```math
\dot v_\alpha = k\hat\omega\,(v - v_\alpha) - \hat\omega^2 x_\beta, \qquad
\dot x_\beta = v_\alpha, \qquad v_\beta = \hat\omega\, x_\beta
```

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> SOGI["SOGI-QSG<br/>states v_α, x_β"]
    SOGI -- "v_α, v_β" --> PD["q-axis projection<br/>÷ amplitude"]
    PD -- "ε" --> PI["PI<br/>conditional integration"]
    PI --> SUM(("+"))
    W0["ω₀"] --> SUM
    SUM --> CL["clip to<br/>f₀ ± 10 Hz"]
    CL -- "ω̂" --> VCO["∫ (wrap ±π)"]
    VCO -- "θ̂" --> PD
    CL -- "ω̂" --> SOGI
    CL --> EMA["first-order<br/>smoother"]
    EMA --> OUT["f̂[n]"]
```

Per sample, using $`\hat\omega[n-1]`$ and $`\hat\theta[n-1]`$:

1. **SOGI, forward Euler** (both derivatives are evaluated on the old states):

```math
\begin{aligned}
v_\alpha[n] &= v_\alpha[n-1] + T_s\bigl(k\hat\omega\,(v[n] - v_\alpha[n-1]) - \hat\omega^2 x_\beta[n-1]\bigr) \\
x_\beta[n] &= x_\beta[n-1] + T_s\, v_\alpha[n-1], \qquad v_\beta[n] = \hat\omega\, x_\beta[n]
\end{aligned}
```

2. **Normalised phase error:**

```math
v_q[n] = -v_\alpha[n]\sin\hat\theta + v_\beta[n]\cos\hat\theta,
\qquad
\varepsilon[n] = \frac{v_q[n]}{\max\bigl(\sqrt{v_\alpha^2 + v_\beta^2},\ 10^{-9}\bigr)}
```

   Near lock $`\varepsilon \approx \varphi - \pi/2 - \hat\theta`$, independent of the amplitude $`A`$.

3. **PI with conditional integration:**

```math
\begin{aligned}
I_c &= I[n-1] + K_i T_s\,\varepsilon[n], \qquad \omega_c = \omega_0 + K_p\,\varepsilon[n] + I_c \\
\hat\omega[n] &= \mathrm{clip}(\omega_c,\ \omega_{\min},\ \omega_{\max}), \qquad
I[n] = \begin{cases} I_c & \text{if } \omega_c \text{ was not clipped} \\ I[n-1] & \text{otherwise} \end{cases}
\end{aligned}
```

4. **Oscillator:** $`\hat\theta[n] = \hat\theta[n-1] + T_s\,\hat\omega[n]`$, wrapped to $`[-\pi, \pi)`$.

5. **Output smoother** (skipped when the coefficient is 0):

```math
\hat f[n] = (1-a)\,\hat f[n-1] + a\,\frac{\hat\omega[n]}{2\pi}
```

The PI gains come from a second-order design with $`\zeta = 1/\sqrt{2}`$ and a 2 % settling time $`t_s`$:

```math
\omega_n = \frac{4}{\zeta\, t_s}, \qquad K_p = 2\zeta\omega_n \cdot \texttt{kp\_scale}, \qquad
K_i = \omega_n^2 \cdot \texttt{ki\_scale}
```

With the default $`t_s = 0.06`$ s: $`\omega_n \approx 94.3`$ rad/s (15 Hz), $`K_p \approx 133`$, $`K_i \approx 8889`$.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f0_pll/sogi_pll.py`, class `SOGIPllEstimator`.
- **State:** $`v_\alpha`$, $`x_\beta`$, $`\hat\theta`$, PI integrator $`I`$, $`\hat\omega`$, smoothed output
  $`\hat f`$, sample counter.
- **Initial state:** $`v_\alpha = 0`$, $`x_\beta = -1/\omega_0`$ (so $`v_\beta = -1`$), $`\hat\theta = -\pi/2`$. This is
  the locked state for a 1 pu sine starting at phase zero; any other initial phase or amplitude produces a
  start-up transient.
- **Validity:** `valid` is true after more than `round(fs/nominal_hz)` samples (167 samples, 16.7 ms at
  10 kHz). There is no range check: an input outside the clamp range yields an estimate pinned at the clamp
  that is still flagged valid (a 45 Hz test tone returns ≈ 50.09 Hz, `valid = True`).
- **Clamp:** `f_min_hz` / `f_max_hz` default to $`f_0 \pm 10`$ Hz (50–70 Hz), narrower than the 40–80 Hz range
  declared in the estimator's `SPEC`.
- **Configuration check:** `reset()` raises `ValueError` for non-finite or non-positive parameters, a smoothing
  coefficient outside $`[0, 1]`$, or a clamp range that does not contain the nominal frequency.
- **Tuning parameters:**
  - `k_sogi` — SOGI damping $`k`$ (default $`\sqrt{2}`$). Higher values speed up the quadrature generator and
    widen its pass-band.
  - `settling_time_s` — target settling time of the phase loop; sets $`K_p`$ and $`K_i`$ as above.
  - `output_smoothing` — coefficient $`a`$ of the output smoother. It is a per-sample coefficient, so its
    time constant is $`\approx T_s/a`$ (6.7 ms at 10 kHz, corner near 24 Hz) and changes with $`f_s`$.
  - `kp_scale`, `ki_scale` — multipliers on the designed gains (configurable, not in the tuning grid).

> [!NOTE]
> **Default-configuration behaviour.** The forward-Euler SOGI leaves the pair slightly non-orthogonal, which
> produces a 120 Hz ripple in $`v_q`$ and, through $`K_p`$, in $`\hat\omega`$. **Verified by experiment** on a
> noise-free 60 Hz tone at 10 kHz: 0.212 Hz peak (0.150 Hz RMS) with `output_smoothing = 0`, reduced to
> 0.042 Hz peak (0.030 Hz RMS) by the default smoother. This residual ripple, not noise, accounts for most
> of the ≈ 0.03–0.04 Hz RMSE in the step and ramp demo panels and for the 0.031 Hz pure-tone coverage row.
> The mean of the estimate is unbiased.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Amplitude-normalised phase error: loop dynamics do not change with voltage magnitude. | Residual 120 Hz ripple (≈ 0.03 Hz RMS at 10 kHz, defaults) from the Euler SOGI. |
| Gains follow from one physical parameter (settling time). | Output smoother adds lag and its corner frequency depends on $`f_s`$. |
| Conditional integration prevents integrator wind-up at the clamp. | Clamp at $`f_0 \pm 10`$ Hz; a pinned estimate is still reported as valid. |
| Constant cost per sample. | Phase jumps appear as large transient frequency errors (0.54 Hz RMSE on the phase-jump coverage row). |
| Unbiased mean on a constant-frequency tone. | Initial state assumes a 1 pu sine at phase zero. |

## 📚 References

1. **(Primary)** M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "A new single-phase PLL structure based on second order generalized integrator," IEEE PESC, 2006.
2. S. Golestan, J. M. Guerrero, J. C. Vasquez, "Single-phase PLLs: A review of recent advances," IEEE Trans. Power Electronics, vol. 32, no. 12, 2017.
3. R. Teodorescu, M. Liserre, P. Rodríguez, *Grid Converters for Photovoltaic and Wind Power Systems*, Wiley-IEEE Press, 2011.
4. F. Milano, Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020, Ch. 3.

The source docstring states that the implementation is adapted from an "MIT-licensed P03 SOGI-PLL
reference" documented in `docs/next/validation/sogi_pll.md`; that file is not part of the `main` branch
snapshot used for this page, so the upstream reference is not identified here.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `k_sogi` | `1.4142135623730951` | `0.707`, `1`, `1.414`, `2` | — |
| `settling_time_s` | `0.06` | `0.03`, `0.06`, `0.1` | — |
| `output_smoothing` | `0.015` | `0`, `0.015`, `0.05` | — |

## 📈 Simulation

![SOGI_PLL on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/SOGI_PLL.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 35.3 mHz | 16.7 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 39.1 mHz | 16.7 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 69.1 mHz | 16.7 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 50.8 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 31.1 mHz | 99.7 % |
| `G1_E2_Gaussian_Noise` | 41.9 mHz | 99.2 % |
| `G2_E6_Freq_Step_60_to_59p5` | 50.8 mHz | 99.2 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 31.2 mHz | 99.7 % |
| `G3_E12_Phase_Jump` | 543.9 mHz | 99.2 % |
| `G3_E14_Noise_Harmonics` | 25.1 mHz | 99.2 % |
| `IBR_Nightmare` | 629.4 mHz | 99.7 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("SOGI_PLL").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method SOGI_PLL --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-sogi_pll
```

---

⬅️ [SRF_PLL](Estimator-SRF_PLL) · [All estimators](Estimators) · [SOGI_FLL](Estimator-SOGI_FLL) ➡️
