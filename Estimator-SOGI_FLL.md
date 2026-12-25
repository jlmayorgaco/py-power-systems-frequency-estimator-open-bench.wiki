[🏠 Home](Home) › [Estimators](Estimators) › 🔁 Phase- and frequency-locked loops › **SOGI_FLL**

# SOGI Frequency-Locked Loop

![registry id: SOGI_FLL](https://img.shields.io/badge/registry%20id-SOGI__FLL-1F3B64) ![family: PLL](https://img.shields.io/badge/family-PLL-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 166 samples · 16.6 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-166%20samples%20%C2%B7%2016.6%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `SOGIFLLEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f0_pll/sogi_fll.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f0_pll/sogi_fll.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "k_gain": 1.414, "gamma": 50.0}` |

---

> [!WARNING]
> With its default configuration this estimator does **not** track frequency changes on the time scale of
> the benchmark signals: the frequency loop has a time constant of about 10 s, and its equilibrium is biased
> by about −0.8 Hz at $`f_s`$ = 10 kHz (both verified by experiment, see "Default-configuration behaviour").
> Results obtained with the defaults mostly reflect the 60 Hz initial value plus a slow drift. The source
> docstring also calls the loop "unnormalised", but the code divides the error by the signal energy.

> [!TIP]
> **Update, December 2026.** The slow response is explained and has an opt-in correction ([#292](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/292)). The code divides by signal energy but omits the factor k·ω of the normalised FLL, so the time constant is k·ω/γ, about 10.5 s at 60 Hz. The steady offset is a separate effect of the Heun integration; the true equilibrium for a 60 Hz tone is 59.212 Hz. The default `adaptation_policy="legacy-v1"` is unchanged. `"normalized-v1"` restores the factor and tracks within tens of milliseconds, at a price: it reports large errors as valid during a cold start (up to 8.6 Hz), after a 90° phase jump (up to 9.8 Hz) and inside a signal dropout (about 19 Hz), where the slow legacy loop barely moves. Select it with `EstimatorRegistry.get("SOGI_FLL")(config={"fs": 10000.0, "adaptation_policy": "normalized-v1"})`.

## 💡 Idea

A second-order generalized integrator (SOGI) is a resonator tuned at $`\hat\omega`$. Fed with the voltage, it
returns a band-pass filtered copy $`v_\alpha`$ and a quadrature copy $`v_\beta`$. If the resonator is tuned
below the input frequency the tracking error $`e = v - v_\alpha`$ is in phase with $`v_\beta`$; if it is tuned
above, they are in anti-phase. The frequency-locked loop (FLL) integrates the product $`e\,v_\beta`$ to move
$`\hat\omega`$ until the product averages to zero. No angle is estimated and there is no PI controller: the
resonator's centre frequency *is* the frequency estimate.

## 📐 Signal model

```math
v(t) = A\sin\varphi(t), \qquad f(t) = \frac{1}{2\pi}\frac{d\varphi}{dt}
```

SOGI in continuous time, with centre frequency $`\hat\omega`$ and damping $`k`$:

```math
\dot v_\alpha = \hat\omega\,\bigl(k\,(v - v_\alpha) - v_\beta\bigr), \qquad \dot v_\beta = \hat\omega\, v_\alpha
```

For an input at $`\omega`$ the averaged error product near tuning is

```math
\overline{e\,v_\beta} \;\approx\; \frac{A^2}{k\,\hat\omega}\,(\hat\omega - \omega)
```

The textbook FLL with gain normalisation (Rodríguez et al., 2011) is

```math
\dot{\hat\omega} = -\Gamma\,\frac{k\,\hat\omega}{v_\alpha^2 + v_\beta^2}\; e\, v_\beta
\quad\Longrightarrow\quad
\dot{\hat\omega} \approx -\Gamma\,(\hat\omega - \omega)
```

i.e. a first-order response with time constant $`1/\Gamma`$, independent of amplitude and frequency.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> ERR(("−"))
    ERR -- "e" --> SOGI["SOGI resonator<br/>(Heun)"]
    SOGI -- "v_α" --> ERR
    SOGI -- "v_β" --> MUL(("×"))
    ERR -- "e" --> MUL
    SOGI -- "v_α² + v_β²" --> AVG["half-cycle mean"]
    MUL --> NORM["× (−γ) ÷ mean energy"]
    AVG --> NORM
    NORM --> INT["∫ + clip 40–80 Hz"]
    INT -- "ω̂" --> SOGI
    INT --> MA["one-cycle<br/>moving average"]
    MA --> OUT["f̂[n]"]
```

Per sample, with $`x = (v_\alpha, v_\beta)`$ and $`g(x, v) = \hat\omega\,\bigl(k(v - v_\alpha) - v_\beta,\; v_\alpha\bigr)`$:

1. **SOGI, Heun predictor–corrector.** The input sample is held for both stages:

```math
\tilde x = x[n-1] + T_s\, g(x[n-1], v[n]), \qquad
x[n] = x[n-1] + \tfrac{T_s}{2}\bigl(g(x[n-1], v[n]) + g(\tilde x, v[n])\bigr)
```

2. **Energy estimate.** $`E[n]`$ is the mean of $`v_\alpha^2 + v_\beta^2`$ over the last half nominal cycle
   (`int(fs/60/2)` = 83 samples; the buffer is seeded with one value of 0.5), floored at $`10^{-4}`$.

3. **Frequency adaptation**, using the updated states:

```math
\hat\omega[n] = \mathrm{clip}\Bigl(\hat\omega[n-1] - \gamma\, T_s\,\frac{(v[n] - v_\alpha[n])\, v_\beta[n]}{E[n]},\ 2\pi\cdot 40,\ 2\pi\cdot 80\Bigr)
```

4. **Output.** Once valid, the reported value is the mean of $`\hat\omega/2\pi`$ over the last nominal cycle
   (`int(fs/60)` = 166 samples); before that it is the instantaneous value.

**Difference from the textbook form.** The normalisation divides by the energy but omits the factor
$`k\hat\omega`$. The averaged loop is therefore

```math
\dot{\hat\omega} \approx -\frac{\gamma}{k\,\hat\omega}\,(\hat\omega - \omega),
\qquad \tau = \frac{k\,\hat\omega}{\gamma}
```

so `gamma` is not the loop bandwidth: $`\gamma = \Gamma\, k\,\omega_0`$ is needed for a time constant
$`1/\Gamma`$.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f0_pll/sogi_fll.py`, class `SOGIFLLEstimator`.
- **State:** $`v_\alpha, v_\beta`$ (start at 0), $`\hat\omega`$ (starts at $`\omega_0`$), half-cycle energy
  buffer, one-cycle frequency buffer, sample counter.
- **Validity:** `valid` is true after more than `int(fs/60)` samples (166 samples, 16.6 ms at 10 kHz) and
  while the estimate is within 40–80 Hz (always true because of the clip).
- **Other outputs:** `amplitude_pu` is $`\sqrt{E}`$. `phase_rad` is `(timestamp · ω̂) mod 2π`; this is not a
  tracked phase and should not be used as a phase estimate.
- **Tuning parameters:**
  - `k_gain` — SOGI damping $`k`$. Sets the resonator bandwidth (harmonic rejection vs. speed) and, because
    of the missing factor, also scales the FLL time constant.
  - `gamma` — FLL integrator gain. The time constant is $`k\hat\omega/\gamma`$, not $`1/\gamma`$.

> [!NOTE]
> **Default-configuration behaviour** (all figures verified by experiment on noise-free signals, 10 kHz).
>
> 1. *Slow loop.* With `gamma = 50`, `k_gain = 1.414` the predicted time constant is
>    $`k\omega_0/\gamma \approx 10.7`$ s. After a 60 → 59.5 Hz step the error is still 0.39 Hz at 0.3 s and
>    0.32 Hz at 1 s. This is the ≈ 0.38 Hz RMSE of the step panel and the ≈ 0.8 Hz of the ramp panel.
>    The largest `gamma` in the tuning grid (150) leaves 0.21 Hz at 0.3 s.
> 2. *Biased equilibrium.* The loop does not settle at the true frequency. Left running, the estimate after
>    the same step crosses 59.5 Hz about 5 s later and keeps falling (−0.70 Hz at 29 s). With
>    `gamma = 50·k·ω₀ ≈ 26 650` the loop settles within about 0.1 s, at 58.73 Hz for a 59.5 Hz input. The
>    offset measured for $`f_s`$ = 10/20/50 kHz, $`k`$ = 0.707/1.414 and inputs of 59.5/60/61 Hz follows
>    $`\hat f - f \approx -\pi k f^2/(2 f_s)`$ within about 2 % (−0.79 Hz at 60 Hz with the defaults;
>    −0.16 Hz at 50 kHz).
> 3. *Consequence.* On a clean 60 Hz tone the default estimate drifts from 60 Hz towards ≈ 59.2 Hz
>    (−0.05 Hz at 0.1 s, −0.11 Hz at 1 s, −0.68 Hz at 20 s), which explains the 0.21 Hz RMSE on the pure-tone
>    coverage row.
>
> *Hypothesis for the bias (not isolated by a code change):* the adaptation multiplies $`v[n]`$ by states
> that the Heun step, which holds $`v[n]`$ over the interval, has already advanced; the resulting
> fraction-of-a-sample misalignment leaves a non-zero mean in $`e\,v_\beta`$ at exact tuning. The observed
> scaling with $`T_s`$, $`k`$ and $`f^2`$ is consistent with this.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Very small state and constant cost per sample. | Default gain gives a ≈ 10 s time constant: steps and ramps are not tracked. |
| No angle, no PI controller, no trigonometric functions. | Equilibrium biased by $`\approx -\pi k f^2/(2 f_s)`$ (−0.8 Hz at 10 kHz, defaults). |
| Energy normalisation removes the amplitude dependence of the loop gain. | `gamma` is not a bandwidth; the time constant also depends on $`k`$ and $`\hat\omega`$. |
| Phase jumps do not create large frequency spikes at the default (slow) gain. | Output moving average adds about half a cycle of delay. |
| Clip keeps the estimate bounded. | `phase_rad` output is not a phase estimate. |

## 📚 References

1. **(Primary)** P. Rodríguez, A. Luna, M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "Advanced grid synchronization system for power converters under unbalanced and distorted operating conditions," IEEE IECON, 2006.
2. P. Rodríguez, A. Luna, I. Candela, R. Mujal, R. Teodorescu, F. Blaabjerg, "Multiresonant frequency-locked loop for grid synchronization of power converters under distorted grid conditions," IEEE Trans. Industrial Electronics, vol. 58, no. 1, 2011. (FLL gain normalisation.)
3. M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "A new single-phase PLL structure based on second order generalized integrator," IEEE PESC, 2006.
4. R. Teodorescu, M. Liserre, P. Rodríguez, *Grid Converters for Photovoltaic and Wind Power Systems*, Wiley-IEEE Press, 2011.
5. F. Milano, Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020, Ch. 3.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `k_gain` | `1.414` | `0.707`, `1`, `1.414`, `2` | SOGI damping factor k. √2 ≈ 1.414 is critically damped. Lower k → faster but more oscillatory; higher k → slower but overdamped. |
| `gamma` | `50.0` | `10`, `50`, `100`, `150` | FLL adaptation gain [rad/s]. Governs frequency convergence speed. Increase for faster lock; decrease to reduce noise sensitivity. |

## 📈 Simulation

![SOGI_FLL on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/SOGI_FLL.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 378.0 mHz | 16.6 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 795.8 mHz | 16.6 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 101.0 mHz | 16.6 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 213.0 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 213.0 mHz | 99.7 % |
| `G1_E2_Gaussian_Noise` | 118.2 mHz | 99.2 % |
| `G2_E6_Freq_Step_60_to_59p5` | 299.2 mHz | 99.2 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 697.1 mHz | 99.7 % |
| `G3_E12_Phase_Jump` | 112.9 mHz | 99.2 % |
| `G3_E14_Noise_Harmonics` | 117.7 mHz | 99.2 % |
| `IBR_Nightmare` | 207.4 mHz | 99.7 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("SOGI_FLL").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method SOGI_FLL --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-sogi_fll
```

---

⬅️ [SOGI_PLL](Estimator-SOGI_PLL) · [All estimators](Estimators) · [DSOGI_FLL](Estimator-DSOGI_FLL) ➡️
