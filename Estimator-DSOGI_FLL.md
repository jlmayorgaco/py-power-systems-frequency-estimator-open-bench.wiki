[🏠 Home](Home) › [Estimators](Estimators) › 🔁 Phase- and frequency-locked loops › **DSOGI_FLL**

# Dual SOGI Frequency-Locked Loop

![registry id: DSOGI_FLL](https://img.shields.io/badge/registry%20id-DSOGI__FLL-1F3B64) ![family: PLL](https://img.shields.io/badge/family-PLL-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 166 samples · 16.6 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-166%20samples%20%C2%B7%2016.6%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `DSOGIFLLEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f0_pll/dsogi_fll.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f0_pll/dsogi_fll.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "k": 1.414, "gamma": 50.0}` |

---

> [!WARNING]
> This class is **not** the three-phase DSOGI-FLL of the literature. It takes one voltage channel, and the
> second SOGI cell it computes has no effect on any output: the frequency estimate is bit-identical to that
> of a single forward-Euler SOGI-FLL (verified by experiment). There is no Clarke transform and no
> positive-sequence calculation. In addition, the default gain gives a frequency-loop time constant of
> roughly 10 s, so with defaults the estimate stays close to its 60 Hz initial value.

> [!TIP]
> **Update, December 2026.** The slow response is explained and has an opt-in correction ([#292](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/292)). The code divides by signal energy but omits the factor k·ω of the normalised FLL, so the time constant is k·ω/γ, about 10.5 s at 60 Hz. The second SOGI cell only refilters the same single-phase signal, so the estimator is now documented as a single-cell loop. The default `adaptation_policy="legacy-v1"` is unchanged. `"normalized-v1"` restores the factor and tracks within tens of milliseconds, at a price: it reports large errors as valid during a cold start (up to 8.0 Hz), after a 90° phase jump (up to 16.0 Hz) and inside a signal dropout (about 19 Hz), where the slow legacy loop barely moves. Select it with `EstimatorRegistry.get("DSOGI_FLL")(config={"fs": 10000.0, "adaptation_policy": "normalized-v1"})`.
>
> **Channel access.** The registered method reads phase a only; no registered estimator reads three measured channels ([#308](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/308), [#226](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/226)). On a sag that affects only phases b and c it therefore sees no sag.

## 💡 Idea

The dual second-order generalized integrator FLL (DSOGI-FLL) is a three-phase synchronisation method. The
voltages are mapped to the stationary $`\alpha\beta`$ frame, each axis is filtered by its own SOGI resonator,
and the in-phase and quadrature outputs of the two resonators are combined to extract the positive-sequence
component. A frequency-locked loop (FLL) retunes both resonators so that their tracking error is
uncorrelated with their quadrature output. The estimated centre frequency is the frequency estimate; no
angle or PI controller is involved.

## 📐 Signal model

Textbook (three-phase) form, with $`v_\alpha, v_\beta`$ from the Clarke transform and $`v', qv'`$ the
in-phase and quadrature outputs of each SOGI:

```math
v_\alpha^{+} = \tfrac12\,\bigl(v'_\alpha - qv'_\beta\bigr), \qquad
v_\beta^{+} = \tfrac12\,\bigl(qv'_\alpha + v'_\beta\bigr)
```

```math
\dot{\hat\omega} = -\Gamma\,\frac{k\,\hat\omega}{(v_\alpha^{+})^2 + (v_\beta^{+})^2}\cdot
\tfrac12\,\bigl(e_\alpha\, qv'_\alpha + e_\beta\, qv'_\beta\bigr)
```

Implemented (single-phase) model: only one signal is available,

```math
v(t) = A\sin\varphi(t), \qquad f(t) = \frac{1}{2\pi}\frac{d\varphi}{dt}
```

and the quadrature signal is the low-pass output $`qv_\alpha`$ of one SOGI driven by $`v`$
($`v_\alpha \to A\sin\varphi`$, $`qv_\alpha \to -A\cos\varphi`$ when tuned).

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> ERR(("−"))
    ERR -- "e₁" --> S1["SOGI-1<br/>(forward Euler)"]
    S1 -- "v_α" --> ERR
    S1 -- "qv_α" --> MUL(("×"))
    ERR -- "e₁" --> MUL
    MUL --> NORM["× (−γ) ÷ (v_α² + qv_α²)"]
    NORM --> INT["∫ + clip 40–80 Hz"]
    INT -- "ω̂" --> S1
    INT --> OUT["f̂ = ω̂ / 2π"]
    S1 -- "qv_α" --> S2["SOGI-2<br/>(states unused)"]
    INT -. "ω̂" .-> S2
```

Per sample, with $`\hat\omega = \hat\omega[n-1]`$:

1. **SOGI-1 (forward Euler)** on the input:

```math
\begin{aligned}
e_1[n] &= v[n] - v_\alpha[n-1] \\
v_\alpha[n] &= v_\alpha[n-1] + T_s\,\hat\omega\,\bigl(k\,e_1[n] - qv_\alpha[n-1]\bigr) \\
qv_\alpha[n] &= qv_\alpha[n-1] + T_s\,\hat\omega\, v_\alpha[n-1]
\end{aligned}
```

2. **SOGI-2 (forward Euler)** on the quadrature output of SOGI-1:

```math
\begin{aligned}
e_2[n] &= qv_\alpha[n] - v_\beta[n-1] \\
v_\beta[n] &= v_\beta[n-1] + T_s\,\hat\omega\,\bigl(k\,e_2[n] - qv_\beta[n-1]\bigr) \\
qv_\beta[n] &= qv_\beta[n-1] + T_s\,\hat\omega\, v_\beta[n-1]
\end{aligned}
```

   $`v_\beta`$ and $`qv_\beta`$ are stored but are not read by step 3, by the amplitude output or by anything
   else.

3. **Normalised FLL**, from SOGI-1 only:

```math
\hat\omega[n] = \mathrm{clip}\Bigl(\hat\omega[n-1] - \gamma\,T_s\,
\frac{e_1[n]\; qv_\alpha[n]}{\max\bigl(v_\alpha^2[n] + qv_\alpha^2[n],\ 10^{-6}\bigr)},\ 2\pi\cdot 40,\ 2\pi\cdot 80\Bigr),
\qquad \hat f[n] = \frac{\hat\omega[n]}{2\pi}
```

**Differences from the textbook form.** (i) Single channel, cascade instead of two parallel SOGIs, and
no positive-sequence calculator. (ii) The normalisation divides by the instantaneous energy but omits the
factor $`k\hat\omega`$. Since the averaged error product is
$`\overline{e_1\,qv_\alpha} \approx A^2(\hat\omega - \omega)/(k\hat\omega)`$, the averaged loop is

```math
\dot{\hat\omega} \approx -\frac{\gamma}{k\,\hat\omega}\,(\hat\omega - \omega),
\qquad \tau = \frac{k\,\hat\omega}{\gamma}
```

so `gamma` is not the loop bandwidth; $`\gamma = \Gamma\,k\,\omega_0`$ would give a time constant $`1/\Gamma`$.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f0_pll/dsogi_fll.py`, class `DSOGIFLLEstimator`.
- **State:** $`v_\alpha, qv_\alpha`$ (SOGI-1), $`v_\beta, qv_\beta`$ (SOGI-2, unused), $`\hat\omega`$ (starts at
  $`\omega_0`$), sample counter. All SOGI states start at 0.
- **Validity:** `valid` is true after more than `int(fs/60)` samples (166 samples, 16.6 ms at 10 kHz) and
  while the estimate is within 40–80 Hz (always true because of the clip).
- **No output filter:** the reported value is the instantaneous $`\hat\omega/2\pi`$.
- **Other outputs:** `amplitude_pu` is $`\sqrt{v_\alpha^2 + qv_\alpha^2}`$. `phase_rad` is
  `(timestamp · ω̂) mod 2π`, which is not a tracked phase.
- **Tuning parameters:**
  - `k` — SOGI damping. Sets the resonator bandwidth and, through $`\tau = k\hat\omega/\gamma`$, also the FLL
    time constant.
  - `gamma` — FLL integrator gain; amplitude-independent because of the energy normalisation.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment on noise-free signals, 10 kHz, unless marked).
>
> 1. *SOGI-2 is inert.* A replica of the update with SOGI-2 removed reproduces the class output exactly
>    (maximum absolute difference 0.0 Hz over a 2 s noisy step signal).
> 2. *Slow loop.* With `gamma = 50`, `k = 1.414` the predicted time constant is
>    $`k\omega_0/\gamma \approx 10.7`$ s; a fit to a 30 s step response gives ≈ 12.6 s. After a 60 → 59.5 Hz
>    step the error is 0.47 Hz at 0.3 s, 0.44 Hz at 1 s and 0.20 Hz at 10 s. This is the 0.46 Hz RMSE of the
>    step panel and the 0.88 Hz of the ramp panel. The largest `gamma` in the tuning grid (200) still leaves
>    0.39 Hz at 0.3 s. With `gamma = 50·k·ω₀ ≈ 26 650` the error falls to 0.05 Hz in 50 ms.
> 3. *Small bias and ripple from the Euler discretisation.* The equilibrium is offset by +0.028 Hz at
>    10 kHz (+0.007 Hz at 20 kHz, +0.001 Hz at 50 kHz, independent of $`k`$). With the fast gain of item 2 a
>    120 Hz ripple of 0.054 Hz RMS becomes visible; it is negligible at the default gain.
> 4. *Reading the coverage matrix (interpretation, not separately tested).* The low RMSE on rows whose
>    frequency stays near 60 Hz (pure tone, noise, phase jump) and the high RMSE on the step and ramp rows
>    are both consistent with an estimate that barely moves from its initial value. The low values should
>    not be read as evidence of disturbance rejection by a dual-SOGI structure.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Constant, very low cost per sample; no trigonometric functions. | Not a DSOGI-FLL: single channel, no sequence separation; the second SOGI is dead code. |
| Energy normalisation makes the loop gain independent of amplitude. | Default gain gives a ≈ 10 s time constant: steps and ramps are not tracked. |
| No PI controller or angle state, so phase jumps do not produce large frequency spikes at the default gain. | `gamma` is not a bandwidth; the time constant also depends on $`k`$ and $`\hat\omega`$. |
| Clip keeps the estimate bounded. | Forward-Euler SOGI: +0.028 Hz equilibrium bias at 10 kHz and 120 Hz ripple at higher gains. |
| | No output filter; `phase_rad` is not a phase estimate. |

## 📚 References

1. **(Primary)** P. Rodríguez, A. Luna, M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "Advanced grid synchronization system for power converters under unbalanced and distorted operating conditions," IEEE IECON, 2006.
2. P. Rodríguez, A. Luna, I. Candela, R. Mujal, R. Teodorescu, F. Blaabjerg, "Multiresonant frequency-locked loop for grid synchronization of power converters under distorted grid conditions," IEEE Trans. Industrial Electronics, vol. 58, no. 1, 2011. (FLL gain normalisation.)
3. M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "A new single-phase PLL structure based on second order generalized integrator," IEEE PESC, 2006.
4. R. Teodorescu, M. Liserre, P. Rodríguez, *Grid Converters for Photovoltaic and Wind Power Systems*, Wiley-IEEE Press, 2011.
5. S. Golestan, J. M. Guerrero, J. C. Vasquez, "Three-phase PLLs: A review of recent advances," IEEE Trans. Power Electronics, vol. 32, no. 3, 2017.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `k` | `1.414` | `0.5`, `0.707`, `1`, `1.414`, `2`, `2.828` | SOGI damping factor k. √2 ≈ 1.414 is the critically damped value. Lower k → faster but more oscillatory; higher k → slower but overdamped. |
| `gamma` | `50.0` | `5`, `10`, `20`, `50`, `100`, `200` | Normalised FLL adaptation gain [rad/s]. Because the FLL error is normalised by signal energy, gamma is amplitude-invariant. Increase for faster lock; decrease to reduce noise sensitivity. |

## 📈 Simulation

![DSOGI_FLL on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/DSOGI_FLL.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 462.5 mHz | 16.6 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 879.7 mHz | 16.6 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 17.2 mHz | 16.6 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 16.9 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 12.0 mHz | 99.7 % |
| `G1_E2_Gaussian_Noise` | 16.7 mHz | 99.2 % |
| `G2_E6_Freq_Step_60_to_59p5` | 392.8 mHz | 99.2 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 896.5 mHz | 99.7 % |
| `G3_E12_Phase_Jump` | 12.0 mHz | 99.2 % |
| `G3_E14_Noise_Harmonics` | 16.7 mHz | 99.2 % |
| `IBR_Nightmare` | 8.2 mHz | 99.7 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("DSOGI_FLL").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method DSOGI_FLL --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-dsogi_fll
```

---

⬅️ [SOGI_FLL](Estimator-SOGI_FLL) · [All estimators](Estimators) · [DDSRF_PLL](Estimator-DDSRF_PLL) ➡️
