[🏠 Home](Home) › [Estimators](Estimators) › 🔁 Phase- and frequency-locked loops › **EPLL**

# Enhanced PLL

![registry id: EPLL](https://img.shields.io/badge/registry%20id-EPLL-1F3B64) ![family: PLL](https://img.shields.io/badge/family-PLL-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 333 samples · 33.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-333%20samples%20%C2%B7%2033.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `EPLLEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f0_pll/epll.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f0_pll/epll.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "mu_theta": 50.0, "mu_A": 0.5, "mu_omega": 800.0}` |

---

> [!NOTE]
> The code is a direct discrete implementation of the enhanced PLL. Two points differ from what the source
> docstring states: the step sizes are scaled inconsistently by $`T_s`$ (the amplitude step is applied per
> sample, the other two per second), and the stability bounds quoted in the docstring do not correspond to
> the default values. The default loop is slow (natural frequency ≈ 3 Hz); see the notes below.

## 💡 Idea

A conventional PLL multiplies the input by a sinusoid and has to filter out the resulting double-frequency
term. The enhanced PLL (EPLL) instead builds a complete replica $`\hat A\sin\hat\theta`$ of the fundamental
and adapts amplitude, phase and frequency so as to minimise the instantaneous error between the input and
the replica. When the replica matches the input, the error itself is zero, so the double-frequency term
disappears at lock without a loop filter. No quadrature signal generator is needed: one voltage channel is
sufficient by construction. As with other PLLs, the frequency state of the loop can serve as an estimate of
the local bus frequency (Milano & Ortega, 2020, Ch. 3).

## 📐 Signal model

```math
v(t) = A\sin\varphi(t) + \text{disturbances}, \qquad f(t) = \frac{1}{2\pi}\frac{d\varphi}{dt}
```

Replica and cost:

```math
\varepsilon = v - \hat A\sin\hat\theta, \qquad J = \tfrac12\,\varepsilon^2
```

Gradient descent on $`J`$ with respect to $`\hat A`$ and $`\hat\theta`$, with the frequency as the integral
state of the phase loop, gives the EPLL equations

```math
\dot{\hat A} = \mu_1\,\varepsilon\sin\hat\theta, \qquad
\dot{\hat\omega} = \mu_2\,\varepsilon\,\hat A\cos\hat\theta, \qquad
\dot{\hat\theta} = \hat\omega + \mu_3\,\varepsilon\,\hat A\cos\hat\theta
```

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> ERR(("−"))
    ERR -- "ε" --> MA["× sin θ̂"]
    MA --> IA["Σ μ_A<br/>amplitude"]
    IA -- "Â" --> REP["Â · sin θ̂"]
    REP --> ERR
    ERR -- "ε" --> MC["× Â cos θ̂"]
    MC --> IW["∫ μ_ω<br/>frequency"]
    MC --> KP["μ_θ"]
    IW -- "ω̂" --> SUM(("+"))
    KP --> SUM
    SUM --> VCO["∫ (mod 2π)"]
    VCO -- "θ̂" --> REP
    IW --> OUT["f̂ = ω̂ / 2π"]
```

Per sample, all right-hand sides use the states of step $`n-1`$:

```math
\begin{aligned}
\varepsilon[n] &= v[n] - \hat A\sin\hat\theta \\
\hat A[n] &= \mathrm{clip}\bigl(\hat A + \mu_A\,\varepsilon[n]\sin\hat\theta,\ 10^{-3},\ 5\bigr) \\
\hat\omega[n] &= \mathrm{clip}\bigl(\hat\omega + \mu_\omega T_s\,\varepsilon[n]\,\hat A\cos\hat\theta,\ 2\pi\cdot 40,\ 2\pi\cdot 80\bigr) \\
\hat\theta[n] &= \bigl(\hat\theta + T_s\,\hat\omega + \mu_\theta T_s\,\varepsilon[n]\,\hat A\cos\hat\theta\bigr) \bmod 2\pi \\
\hat f[n] &= \hat\omega[n] / 2\pi
\end{aligned}
```

Relation to the continuous form: $`\mu_2 = \mu_\omega`$, $`\mu_3 = \mu_\theta`$, but
$`\mu_1 = \mu_A f_s`$, because the amplitude update has no $`T_s`$ factor.

**Small-signal behaviour.** Near lock, with phase error $`\delta = \varphi - \hat\theta`$, the cycle average of
$`\varepsilon\,\hat A\cos\hat\theta`$ is $`A^2\delta/2`$. The phase/frequency loop is then a PI loop with
proportional gain $`\mu_\theta A^2/2`$ and integral gain $`\mu_\omega A^2/2`$:

```math
\omega_n = A\sqrt{\frac{\mu_\omega}{2}}, \qquad \zeta = \frac{\mu_\theta A}{2\sqrt{2\mu_\omega}}
```

The reported frequency is the **integrator state** only; the proportional term acts on the phase and does
not appear in $`\hat f`$. On a frequency ramp of slope $`R`$ (Hz/s) the estimate therefore lags by

```math
\hat f - f \;\approx\; -\frac{\mu_\theta}{\mu_\omega}\, R
```

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f0_pll/epll.py`, class `EPLLEstimator`.
- **State:** $`\hat A`$ (starts at 1 pu), $`\hat\theta`$ (starts at 0), $`\hat\omega`$ (starts at $`\omega_0`$),
  sample counter.
- **Validity:** `valid` is true after more than `int(2·fs/60)` samples (333 samples, 33.3 ms at 10 kHz) and
  while the estimate is within 40–80 Hz (always true because of the clip). The loop is generally not yet
  settled when the flag turns true.
- **Other outputs:** `phase_rad` is $`\hat\theta`$ (sine-referenced) and `amplitude_pu` is $`\hat A`$.
- **Tuning parameters:**
  - `mu_theta` — phase (proportional) gain: sets damping, and the ramp lag $`\mu_\theta/\mu_\omega`$.
  - `mu_omega` — frequency (integral) gain: sets the natural frequency of the loop.
  - `mu_A` — amplitude step **per sample**. With the default 0.5 the amplitude loop has a time constant of
    about four samples, far faster than the phase loop, and its speed in seconds changes with $`f_s`$.
- **Docstring vs. code:** the docstring gives the bounds $`\mu_\theta A^2 < 2`$ and $`\mu_\theta \in (0, 2)`$,
  while the default is 50 and the tuning range reaches 200; the code multiplies $`\mu_\theta`$ by $`T_s`$, so
  the effective per-sample step is 0.005. A comment mentions scaling $`\mu_\omega`$ by $`T_s^2`$; the code
  uses $`T_s`$.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, noise-free signals, 10 kHz).
>
> - Defaults give $`\omega_n = 20`$ rad/s (3.2 Hz) and $`\zeta \approx 0.63`$ at $`A = 1`$ pu. After a
>   60 → 59.5 Hz step the error is 0.15 Hz at 100 ms, overshoots to −0.06 Hz at 200 ms and is below
>   0.01 Hz after 0.5 s.
> - Ramp panel (0.12 Hz RMSE): the predicted lag for −2 Hz/s is $`(50/800)\cdot 2 = 0.125`$ Hz; measured
>   0.122–0.124 Hz. This is a tracking lag of 62.5 ms, not noise.
> - The loop gains scale with $`A^2`$: at 0.5 pu the same step still shows −0.17 Hz error after 300 ms; at
>   2 pu it has settled to below 0.001 Hz by then.
> - The pure-tone coverage row ($`\approx 10^{-14}`$ Hz RMSE) is not a measure of accuracy: the initial state
>   ($`\hat A = 1`$, $`\hat\theta = 0`$, $`\hat\omega = \omega_0`$) coincides with a 1 pu sine starting at phase
>   zero, so the error is identically zero. Starting the same tone at 1 rad gives a start-up transient with
>   0.010 Hz RMS between 0.5 and 1 s.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Single channel by construction; no quadrature generator or window. | Slow at the defaults: ≈ 0.5 s to settle after a step, 62.5 ms lag on ramps. |
| No double-frequency ripple at lock; smooth output (2 mHz RMS with 5 % 3rd + 3 % 5th harmonic, noise-free). | Loop bandwidth and damping scale with $`A^2`$; a sag slows the loop and makes it more oscillatory. |
| Output is the integrator state, so input noise is filtered by the loop (3 mHz RMS at 30 dB SNR). | `valid` turns true after two cycles regardless of whether the loop has locked. |
| Delivers amplitude and phase estimates as loop states. | Step sizes are scaled inconsistently by $`T_s`$; behaviour is not invariant to $`f_s`$. |
| Three scalar states, constant cost per sample. | Phase jumps perturb the frequency state (0.15 Hz RMSE on the phase-jump coverage row). |

## 📚 References

1. **(Primary)** M. Karimi-Ghartemani, M. R. Iravani, "A method for synchronization of power electronic converters in polluted and variable-frequency environments," IEEE Trans. Power Systems, vol. 19, no. 3, 2004.
2. S. Golestan, J. M. Guerrero, J. C. Vasquez, "Single-phase PLLs: A review of recent advances," IEEE Trans. Power Electronics, vol. 32, no. 12, 2017.
3. F. Milano, Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020, Ch. 3.
4. As cited in the source docstring (not independently checked): M. Karimi-Ghartemani (2014), "Universal Integrated Synchronization and Control for Single-Phase DC/AC Converters," IEEE Trans. Power Electronics, 30(3), 1544-1557.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `mu_theta` | `50.0` | range `[1.0, 200.0, 8]` | Phase gradient step (rad⁻¹). Controls phase lock bandwidth. Stability bound: μ_θ·A² < 2. |
| `mu_A` | `0.5` | range `[0.01, 2.0, 8]` | Amplitude gradient step (pu⁻¹). Stability: μ_A < 2. |
| `mu_omega` | `800.0` | range `[10.0, 5000.0, 8]` | Frequency gradient step (rad⁻¹s⁻¹). Governs frequency convergence speed. Stability: μ_ω·A²·Ts < 2. |

## 📈 Simulation

![EPLL on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/EPLL.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 10.4 mHz | 33.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 123.0 mHz | 33.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 3.8 mHz | 33.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 110.2 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.3 % |
| `G1_E2_Gaussian_Noise` | 1.1 mHz | 98.3 % |
| `G2_E6_Freq_Step_60_to_59p5` | 86.2 mHz | 98.3 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 24.5 mHz | 99.3 % |
| `G3_E12_Phase_Jump` | 149.5 mHz | 98.3 % |
| `G3_E14_Noise_Harmonics` | 6.6 mHz | 98.3 % |
| `IBR_Nightmare` | 164.1 mHz | 99.3 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("EPLL").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method EPLL --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-epll
```

---

⬅️ [DDSRF_PLL](Estimator-DDSRF_PLL) · [All estimators](Estimators) · [ANF](Estimator-ANF) ➡️
