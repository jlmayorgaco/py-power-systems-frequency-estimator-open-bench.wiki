[🏠 Home](Home) › [Estimators](Estimators) › 🔁 Phase- and frequency-locked loops › **SRF_PLL**

# Synchronous Reference Frame PLL

![registry id: SRF_PLL](https://img.shields.io/badge/registry%20id-SRF__PLL-1F3B64) ![family: PLL](https://img.shields.io/badge/family-PLL-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 333 samples · 33.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-333%20samples%20%C2%B7%2033.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `SRFPLLEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f0_pll/srf_pll.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f0_pll/srf_pll.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "kp": 125.0, "ki": 3906.25, "k_sogi": 1.414}` |

---

> [!WARNING]
> `SRF_PLL` is a **single-phase** loop: the textbook three-phase Clarke transform is replaced by a
> SOGI quadrature generator, so the structure is a SOGI-QSG + SRF-PLL. The reported frequency is the raw
> PI output (proportional term included, no output filter), and with the default gains it carries a
> deterministic 120 Hz ripple of about 0.2 Hz peak even on a clean 60 Hz tone (see the note below).

> [!TIP]
> **Update, December 2026.** The ripple is now attributed by ablation ([#292](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/292)): it comes from the forward-Euler quadrature generator. The 0.396 Hz peak-to-peak ripple on a clean tone drops to 0.012 Hz with Heun integration and to zero with the trapezoidal rule. This was an analysis only; the estimator is unchanged.
>
> **Channel access.** The registered method reads phase a only; no registered estimator reads three measured channels ([#308](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/308), [#226](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/226)). On a sag that affects only phases b and c it therefore sees no sag.

## 💡 Idea

A synchronous-reference-frame PLL rotates the measured voltage vector into a frame that spins at the
estimated angle $`\hat\theta`$. When the frame is locked to the voltage, the q-axis component is zero; any
phase mismatch shows up as a non-zero $`v_q`$, which a PI controller converts into a frequency correction.
The PI output is the frequency estimate and its integral is the angle that closes the loop. This is the
PLL commonly used as a bus-frequency estimator in converter controls and in power-system simulation
(Milano & Ortega, 2020, Ch. 3).

## 📐 Signal model

```math
v(t) = A\sin\varphi(t), \qquad f(t) = \frac{1}{2\pi}\frac{d\varphi}{dt}
```

A three-phase SRF-PLL obtains the stationary-frame pair $`(v_\alpha, v_\beta)`$ from the Clarke transform of
$`(v_a, v_b, v_c)`$. With one channel there is no second axis, so a second-order generalized integrator
(SOGI) tuned at $`\hat\omega`$ synthesises it:

```math
\frac{V_\alpha(s)}{V(s)} = \frac{k\hat\omega s}{s^2 + k\hat\omega s + \hat\omega^2},
\qquad
\frac{V_\beta(s)}{V(s)} = \frac{k\hat\omega^2}{s^2 + k\hat\omega s + \hat\omega^2}
```

At $`\omega = \hat\omega`$ the band-pass output is $`v_\alpha = A\sin\varphi`$ and the low-pass output lags it by
90°, $`v_\beta = -A\cos\varphi`$. The pair behaves like a balanced positive-sequence vector only while the SOGI
is tuned and settled.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> SOGI["SOGI-QSG<br/>(forward Euler)"]
    SOGI -- "v_α, v_β" --> PARK["Park transform<br/>q-axis only"]
    PARK -- "v_q" --> PI["PI<br/>Kp, Ki + clamp"]
    PI --> SUM(("+"))
    W0["ω₀"] --> SUM
    SUM -- "ω̂" --> VCO["∫ (mod 2π)"]
    VCO -- "θ̂" --> PARK
    SUM -- "ω̂" --> SOGI
    SUM --> OUT["f̂ = ω̂ / 2π"]
```

Per sample, with $`\hat\omega[n-1]`$ and $`\hat\theta[n-1]`$ from the previous step:

1. **SOGI (forward Euler).**

```math
\begin{aligned}
e[n] &= v[n] - v_\alpha[n-1] \\
v_\alpha[n] &= v_\alpha[n-1] + T_s\,\hat\omega[n-1]\,\bigl(k\,e[n] - v_\beta[n-1]\bigr) \\
v_\beta[n] &= v_\beta[n-1] + T_s\,\hat\omega[n-1]\,v_\alpha[n-1]
\end{aligned}
```

2. **Phase detector.** Only the q-axis of the Park transform is computed:

```math
v_q[n] = -v_\alpha[n]\sin\hat\theta[n-1] + v_\beta[n]\cos\hat\theta[n-1]
```

   With the pair above, $`v_q = -A\cos(\varphi - \hat\theta)`$, so the stable lock point is
   $`\hat\theta = \varphi - \pi/2`$ and near lock $`v_q \approx A\,(\varphi - \pi/2 - \hat\theta)`$.

3. **PI controller and clamps.**

```math
\begin{aligned}
u_i[n] &= \mathrm{clip}\bigl(u_i[n-1] + K_i T_s\, v_q[n],\ \pm 2\pi\cdot 20\bigr) \\
\hat\omega[n] &= \mathrm{clip}\bigl(\omega_0 + K_p\, v_q[n] + u_i[n],\ 2\pi\cdot 40,\ 2\pi\cdot 80\bigr)
\end{aligned}
```

4. **Oscillator and output.**

```math
\hat\theta[n] = \bigl(\hat\theta[n-1] + T_s\,\hat\omega[n]\bigr) \bmod 2\pi,
\qquad \hat f[n] = \frac{\hat\omega[n]}{2\pi}
```

Linearised around lock, the loop is second order with characteristic polynomial
$`s^2 + K_p A\, s + K_i A`$:

```math
\omega_n = \sqrt{K_i A}, \qquad \zeta = \frac{K_p}{2}\sqrt{\frac{A}{K_i}}
```

The defaults $`K_p = 125`$, $`K_i = K_p^2/4`$ give $`\omega_n = 62.5`$ rad/s (≈ 10 Hz) and $`\zeta = 1`$ at
$`A = 1`$ pu. The loop gain is proportional to the amplitude because $`v_q`$ is not normalised.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f0_pll/srf_pll.py`, class `SRFPLLEstimator`.
- **State:** SOGI outputs $`v_\alpha, v_\beta`$ (start at 0), angle $`\hat\theta`$ (0), PI integrator
  $`u_i`$ (0), $`\hat\omega`$ (starts at $`\omega_0`$), sample counter.
- **Validity:** `valid` is true once more than `int(2·fs/60)` samples have been processed (333 samples,
  33.3 ms at 10 kHz) and the estimate lies in 40–80 Hz. The second condition is always met because
  $`\hat\omega`$ is clipped to that range, so a clipped (saturated) estimate is still flagged valid.
- **Anti-windup:** the integrator is clipped to ±20 Hz equivalent; the output to 40–80 Hz.
- **Other outputs:** `phase_rad` is $`\hat\theta`$ (cosine-referenced, see step 2) and `amplitude_pu` is
  $`\sqrt{v_\alpha^2 + v_\beta^2}`$.
- **Tuning parameters:**
  - `kp` — proportional gain. Sets damping and, directly, how much of any ripple in $`v_q`$ appears in
    $`\hat f`$ (gain $`K_p/2\pi`$ Hz per pu).
  - `ki` — integral gain. Sets the natural frequency $`\sqrt{K_i A}`$, i.e. how fast a frequency offset is
    absorbed by the integrator.
  - `k_sogi` — SOGI damping $`k`$. Larger values make the quadrature generator faster but widen its
    pass-band, so more harmonics and noise reach the phase detector.

> [!NOTE]
> **Default-configuration behaviour.** On a noise-free 60 Hz tone the default configuration outputs a
> stationary 120 Hz oscillation of 0.198 Hz peak (0.140 Hz RMS) around the correct mean; this is the
> ≈ 0.14 Hz RMSE seen in the step and ramp demo panels and the 0.19 Hz RMSE on the pure-tone coverage row.
> Cause: the forward-Euler integrator of $`v_\beta`$ adds a phase lag of about $`\hat\omega T_s/2`$
> (1.08° at 10 kHz), so the pair is not exactly orthogonal. A non-orthogonal pair is equivalent to a small
> negative-sequence component, which appears at $`2\omega`$ in $`v_q`$ and is passed to the output by the
> proportional gain: $`K_p\,(\omega_0 T_s/2)/2/(2\pi) \approx 0.19`$ Hz peak. **Verified by experiment:** the ripple
> is at exactly 120 Hz, is independent of the initial phase, scales with `kp` (0.098 / 0.198 / 0.408 Hz
> peak for `kp` = 62.5 / 125 / 250 with `ki = kp²/4`) and with $`T_s`$ (0.039 Hz peak at
> $`f_s`$ = 50 kHz). The mean of the estimate is unbiased (below 1 nHz in the same test). `DDSRF_PLL` uses
> the same front end and removes this component with its decoupling cell.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Constant cost per sample; five scalar states. | Raw PI output: the default configuration has a deterministic 120 Hz ripple (≈ 0.14 Hz RMS at 10 kHz) caused by the Euler SOGI. |
| Zero mean error on a constant frequency; the integrator removes a frequency offset (type-2 loop). | Low-order harmonics inside the SOGI pass-band reach $`\hat f`$ through $`K_p`$ (0.23 Hz RMS with 5 % 3rd + 3 % 5th, noise-free test). |
| Provides phase and amplitude estimates as by-products. | Loop gain scales with amplitude $`A`$: a voltage sag slows the loop and changes its damping. |
| Gains map to a textbook second-order design ($`\omega_n`$, $`\zeta`$). | A phase jump is seen as a large transient frequency excursion (0.61 Hz RMSE on the phase-jump coverage row). |
| Anti-windup and output clamps keep the loop bounded. | Saturated outputs remain flagged `valid`; ripple grows as $`f_s`$ decreases. |

## 📚 References

1. **(Primary)** V. Kaura, V. Blasko, "Operation of a phase locked loop system under distorted utility conditions," IEEE Trans. Industry Applications, vol. 33, no. 1, 1997.
2. S.-K. Chung, "A phase tracking system for three phase utility interface inverters," IEEE Trans. Power Electronics, vol. 15, no. 3, 2000.
3. M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "A new single-phase PLL structure based on second order generalized integrator," IEEE PESC, 2006. (SOGI quadrature generator.)
4. R. Teodorescu, M. Liserre, P. Rodríguez, *Grid Converters for Photovoltaic and Wind Power Systems*, Wiley-IEEE Press, 2011. (Gain design cited in the source docstring.)
5. S. Golestan, J. M. Guerrero, J. C. Vasquez, "Single-phase PLLs: A review of recent advances," IEEE Trans. Power Electronics, vol. 32, no. 12, 2017.
6. F. Milano, Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020, Ch. 3.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `kp` | `125.0` | `31.4`, `62.8`, `125`, `250`, `500` | PI proportional gain. Sets loop bandwidth: ωn ≈ Kp·A/2 → Kp=125 gives ~10 Hz bandwidth at A=1. |
| `ki` | `3906.25` | `250`, `1000`, `3906`, `15625`, `62500` | PI integral gain. Critical damping: Ki = Kp²/4. |
| `k_sogi` | `1.414` | `0.5`, `0.707`, `1`, `1.414`, `2` | SOGI damping factor k (√2 → critically damped). |

## 📈 Simulation

![SRF_PLL on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/SRF_PLL.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 142.1 mHz | 33.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 142.9 mHz | 33.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 247.5 mHz | 33.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 273.0 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 189.3 mHz | 99.3 % |
| `G1_E2_Gaussian_Noise` | 251.3 mHz | 98.3 % |
| `G2_E6_Freq_Step_60_to_59p5` | 247.5 mHz | 98.3 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 187.7 mHz | 99.3 % |
| `G3_E12_Phase_Jump` | 607.3 mHz | 98.3 % |
| `G3_E14_Noise_Harmonics` | 273.0 mHz | 98.3 % |
| `IBR_Nightmare` | 869.0 mHz | 99.3 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("SRF_PLL").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method SRF_PLL --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-srf_pll
```

---

⬅️ [Baseline_Passthrough](Estimator-Baseline_Passthrough) · [All estimators](Estimators) · [SOGI_PLL](Estimator-SOGI_PLL) ➡️
