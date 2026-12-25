[🏠 Home](Home) › [Estimators](Estimators) › 🎯 Kalman filters › **LKF**

# Linear Kalman Filter

![registry id: LKF](https://img.shields.io/badge/registry%20id-LKF-1F3B64) ![family: Kalman](https://img.shields.io/badge/family-Kalman-227357) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 166 samples · 16.6 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-166%20samples%20%C2%B7%2016.6%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `LinearKalmanEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f1_kalman/linear_kalman.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f1_kalman/linear_kalman.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "q": 1.0, "r": 0.01}` |

---

> [!WARNING]
> Two points where the name promises more than the code delivers:
>
> 1. The filter is **not linear**. The frequency is a state and the measurement row depends on the state, so
>    the recursion is an extended (linearised) Kalman filter. The source header also mentions a "DFT
>    state-space model"; no DFT is computed.
> 2. The phase is modelled as $`\omega\,t`$ with $`t`$ counted from `reset()`. After any frequency change the
>    output converges to the **average frequency since reset**, not to the instantaneous frequency. The
>    estimator is accurate on stationary signals only (verified, see "Default-configuration behaviour").

> [!TIP]
> **Update, December 2026.** The step behaviour is now characterised ([#295](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/295)). After a step from f₁ to f₂ at time t₀ since `reset()`, the output follows f(t) = f₂ + (f₁ − f₂)·t₀/t: it is the mean frequency since reset. Reaching 95 % of the step therefore takes 19 s when the step occurs at 1 s and 190 s when it occurs at 10 s. None of the ten `q`/`r` pairs tried turns it into a tracker, so no configuration is offered as a fix. The estimator is unchanged.
>
> **Near-zero input.** The state is limited to 40–80 Hz. In the three-phase study of [#226](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/226), an input that falls to 0.02 pu during a fault drives the estimate to the 40 Hz limit at 50 Hz nominal, and the error just after the fault rises from about 590 to about 7,965 mHz (586 to 3,709 mHz at 60 Hz). The cause is the input amplitude, not the sequence front end used in that study.

## 💡 Idea

For a sinusoid of *known* frequency the voltage is linear in its in-phase and quadrature coefficients, and a
linear Kalman filter estimates them optimally (Girgis & Hwang, 1984). Here the frequency is appended as a third
state so that the same recursion also refines $`\omega`$: the filter fits a single stationary sinusoid
$`a_c\cos\omega t + a_s\sin\omega t`$ to all samples received since reset.

## 📐 Signal model

```math
x = \begin{bmatrix} a_c \\ a_s \\ \omega \end{bmatrix},\qquad
x[n] = x[n-1] + w[n],\qquad Q = \mathrm{diag}\bigl(0,\ 0,\ q\,T_s\bigr)
```

```math
v[n] = a_c\cos(\omega\,t_n) + a_s\sin(\omega\,t_n) + e[n],\qquad t_n = n\,T_s,\qquad e[n]\sim\mathcal N(0,r)
```

Textbook linear form: with $`\omega`$ fixed at $`\omega_0`$ the measurement row is
$`[\cos\omega_0 t_n,\ \sin\omega_0 t_n]`$, independent of the state, and the frequency deviation is obtained
afterwards from the rotation of the estimated phasor. The implementation differs in two ways: $`\omega`$ is
estimated inside the filter (making it nonlinear), and the phase is the product $`\omega\,t_n`$ with a fixed
origin instead of an accumulated phase $`\sum \omega[k]\,T_s`$. The coefficients have no process noise.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> INN(("−"))
    X["State: a_c, a_s, omega"] --> PH["phase = omega * t (t since reset)"]
    PH --> ZP["z_pred = a_c cos + a_s sin"]
    ZP --> INN
    INN --> K["Gain K (3x1)"]
    K --> X
    X --> F["f = omega / 2pi"]
```

Per sample:

1. **Predict** (identity transition): $`x^- = x`$, $`P^- = P + Q`$, then $`P^-`$ is symmetrised.

2. **Linearise** at $`\phi = \omega\,t`$, where $`t`$ is the internally accumulated time since reset:

```math
H = \begin{bmatrix} \cos\phi & \sin\phi & t\,\bigl(-a_c\sin\phi + a_s\cos\phi\bigr) \end{bmatrix},\qquad
\hat z = a_c\cos\phi + a_s\sin\phi
```

3. **Update**

```math
S = H P^- H^{\top} + r,\qquad K = \frac{P^- H^{\top}}{S},\qquad x = x^- + K\,(v[n]-\hat z)
```

```math
P = (I-KH)\,P^-\,(I-KH)^{\top} + r\,K K^{\top},\qquad P \leftarrow \tfrac12\,(P+P^{\top})
```

4. **Clamp** $`\omega`$ to $`2\pi\,[40,\ 80]`$ rad/s and write it back into the state; advance
   $`t \leftarrow t + T_s`$.

5. **Output** $`\hat f = \omega/2\pi`$; amplitude $`\sqrt{a_c^2+a_s^2}`$; reported phase
   $`\omega t \bmod 2\pi`$ (the model phase, which does not include the angle of $`(a_c,a_s)`$).

The third entry of $`H`$ grows linearly with elapsed time: the longer the record, the more a small change of
$`\omega`$ changes the predicted sample. This is what gives very high steady-state accuracy, and also what ties
the estimate to the whole history.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f1_kalman/linear_kalman.py`, class `LinearKalmanEstimator`.
- State variables: $`x=[a_c,a_s,\omega]`$ initialised to $`[0,\ 0,\ 2\pi f_0]`$; $`P = 10\,I`$; elapsed time
  $`t`$; sample counter. The `timestamp` argument is ignored. Because $`a_c=a_s=0`$ at start, the frequency
  column of $`H`$ is zero on the first sample and $`\omega`$ only becomes observable once the coefficients move.
- Validity: finite output, more than $`\lfloor f_s/f_0\rfloor = 166`$ samples processed (one nominal cycle,
  16.6 ms) and $`40 \le \hat f \le 80`$ Hz. Exceptions inside the step are caught and returned as `NaN`,
  `valid = False`.
- Tuning parameters:
  - `q` (default 1.0): frequency diffusion in (rad/s)²/s; $`q\,T_s`$ is added to $`P_{\omega\omega}`$ each
    sample. Physically it is meant to set how quickly the frequency state may drift.
  - `r` (default 0.01): measurement-noise variance in V².

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, $`f_s`$ = 10 kHz).
>
> *Stationary signals*: excellent. Clean 60 Hz tone: RMSE about 1e-6 Hz; 5 % third + 3 % fifth harmonic at
> 30 dB SNR: 0.005 Hz.
>
> *Frequency step*: the estimate does not settle on the new frequency. If the frequency changes from
> $`\omega_1`$ to $`\omega_2`$ at $`t_0`$, the true phase is $`\omega_2 t + (\omega_1-\omega_2)\,t_0`$. The model
> can only represent $`\hat\omega\,t`$ plus a constant phase held in $`(a_c,a_s)`$, and by then the
> coefficient covariance has collapsed (diagonal about 1e-4 and 5e-6 at $`t`$ = 0.4 s) with no process noise to
> reopen it. The filter therefore matches the total phase with
>
> ```math
> \hat\omega(t) \approx \omega_2 + (\omega_1-\omega_2)\,\frac{t_0}{t}
> ```
>
> that is, the mean frequency since reset. Measured on a clean 60 → 59.5 Hz step at $`t_0`$ = 0.4 s:
>
> | $`t`$ (s) | 0.5 | 0.6 | 0.8 | 1.0 | 5.0 |
> |---|---|---|---|---|---|
> | $`\hat f`$ measured (Hz) | 59.902 | 59.835 | 59.751 | 59.700 | 59.540 |
> | $`59.5 + 0.5\,t_0/t`$ (Hz) | 59.900 | 59.833 | 59.750 | 59.700 | 59.540 |
>
> This explains the ≈0.24 Hz tail RMSE of the demo step and the 0.22 Hz in the coverage matrix. On the
> −2 Hz/s ramp the output at $`t`$ = 1 s is 59.641 Hz, equal to the mean frequency since reset (59.640 Hz),
> while the true value is 58.80 Hz.
>
> *Tuning does not remove it*: the step tail RMSE stays between 0.236 and 0.241 Hz for `q` from 1e-4 to 1e6 and
> for `r` from 1e-4 to 1. The limitation is in the phase model $`\omega t`$, not in the noise settings. The
> residual also depends on how long the estimator has been running before the event, so dynamic scores of this
> method are not comparable between records of different length.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Very high accuracy on stationary tones (≈1e-6 Hz clean, 0.005 Hz with harmonics and noise) | Reports the mean frequency since reset after any frequency change; steps and ramps are not tracked |
| Amplitude is part of the state (no external amplitude tracker, no 2f ripple) | Not a linear filter despite the name; first-order linearisation in $`\omega`$ |
| Constant cost per sample, 3×3 covariance, Joseph-form update | Dynamic error depends on elapsed time since reset; `q` and `r` do not change this |
| Short warm-up (one nominal cycle) | Sensitivity to $`\omega`$ grows with elapsed time; behaviour on very long records was not characterised |
| | Coefficients have no process noise, so amplitude or phase changes are absorbed slowly or not at all |
| | Reported phase is $`\omega t \bmod 2\pi`$, not the phase of the voltage |

## 📚 References

1. **(Primary)** A. A. Girgis, T. L. D. Hwang, "Optimal estimation of voltage phasors and frequency deviation using linear and non-linear Kalman filtering: theory and limitations," IEEE Trans. Power Apparatus and Systems, vol. PAS-103, no. 10, 1984.
2. R. E. Kalman, "A new approach to linear filtering and prediction problems," Trans. ASME — Journal of Basic Engineering, vol. 82, 1960.
3. R. G. Brown, P. Y. C. Hwang, *Introduction to Random Signals and Applied Kalman Filtering*, 1997 (as cited in the source).
4. D. Simon, *Optimal State Estimation: Kalman, H∞, and Nonlinear Approaches*, Wiley, 2006.
5. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `q` | `1.0` | range `[0.0001, 100.0, 8]` | Frequency diffusion variance in (rad/s)^2/s. Larger → faster adaptation to frequency changes but noisier output. |
| `r` | `0.01` | range `[0.0001, 1.0, 8]` | Measurement noise variance (V²). |

## 📈 Simulation

![LKF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/LKF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 239.4 mHz | 16.6 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 669.5 mHz | 16.6 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 5.2 mHz | 16.6 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 108.3 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.7 % |
| `G1_E2_Gaussian_Noise` | 1.9 mHz | 99.2 % |
| `G2_E6_Freq_Step_60_to_59p5` | 218.0 mHz | 99.2 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 562.3 mHz | 99.7 % |
| `G3_E12_Phase_Jump` | 72.2 mHz | 99.2 % |
| `G3_E14_Noise_Harmonics` | 17.1 mHz | 99.2 % |
| `IBR_Nightmare` | 83.0 mHz | 99.7 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("LKF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method LKF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-lkf
```

---

⬅️ [ANF](Estimator-ANF) · [All estimators](Estimators) · [EKF_Freq](Estimator-EKF_Freq) ➡️
