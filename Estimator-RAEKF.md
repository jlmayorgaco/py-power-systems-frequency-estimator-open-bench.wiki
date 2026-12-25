[🏠 Home](Home) › [Estimators](Estimators) › 🎯 Kalman filters › **RAEKF**

# Robust Adaptive Extended Kalman Filter

![registry id: RAEKF](https://img.shields.io/badge/registry%20id-RAEKF-1F3B64) ![family: Kalman](https://img.shields.io/badge/family-Kalman-227357) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 333 samples · 33.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-333%20samples%20%C2%B7%2033.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `RAEKFEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f1_kalman/raekf.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f1_kalman/raekf.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "q_omega": 1.0, "r": 0.01, "huber_delta": 1.345, "forget_factor": 0.98}` |

---

> [!WARNING]
> - With the **default configuration** the output has about 0.4 Hz RMSE on a clean, steady 60 Hz tone (a 120 Hz
>   ripple). The cause is the ripple of the external amplitude tracker combined with a large default
>   `q_omega`; see "Default-configuration behaviour".
> - The module docstring and parameter descriptions promise more than the code does: **Q is not adapted**
>   (only R is), the floor of the adaptive R is `r`, not `r/100`, and the Huber weight is applied to the gain,
>   not as an inflated R. The accuracy figures quoted in the class docstring (≈0.005 Hz on a pure tone,
>   ≈0.12 Hz at 20 dB SNR) were not reproduced with the defaults (measured 0.405 Hz and 0.504 Hz).

> [!TIP]
> **Update, December 2026.** The source text was corrected to match the code ([#296](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/296)): only the measurement noise R is adapted online; the process noise Q stays fixed. The accuracy figures the docstring used to quote were removed because they did not reproduce. No executed code changed.

## 💡 Idea

The robust adaptive EKF adds two mechanisms to the phase/frequency EKF. *Robustness*: a Huber M-estimator
limits the influence of a single large innovation (an impulse, a switching spike) on the state.
*Adaptivity*: the measurement-noise variance is re-estimated online from the recent innovation power
(Sage–Husa style covariance matching), so the gain falls when the measurements become noisier.

## 📐 Signal model

Same two-state model as `EKF_Freq`; the amplitude $`A`$ is supplied by an external tracker.

```math
x = \begin{bmatrix} \varphi \\ \omega \end{bmatrix},\qquad
x[n] = \begin{bmatrix} 1 & T_s \\ 0 & 1 \end{bmatrix} x[n-1] + w[n],\qquad
Q = \begin{bmatrix} 0 & 0 \\ 0 & q_\omega^2 \end{bmatrix}\ \text{(fixed)}
```

```math
v[n] = A\sin\varphi[n] + e[n],\qquad \mathrm{var}(e[n]) = \hat r[n]\ \text{(adapted)}
```

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> INN(("−"))
    PRED["Predict phase, omega, P"] --> ZP["z_pred = A sin(phase)"]
    ZP --> INN
    INN --> HUB["Huber weight w on e / sqrt(S)"]
    HUB --> UPD["Update with gain w*K"]
    UPD --> PRED
    INN --> SH["r_hat from EMA of e^2"]
    SH --> HUB
    V --> AMP["A = sqrt(2 * EMA of v^2)"]
    AMP --> ZP
    UPD --> F["f = omega / 2pi"]
```

Per sample, in the order executed:

1. **Predict**: $`\varphi^- = \varphi + \omega T_s`$, $`\omega^- = \omega`$,
   $`P^- = F P F^{\top} + Q`$, entries clipped to $`\pm10^{8}`$.

2. **Innovation and nominal gain**, using $`\hat r`$ from the previous sample:

```math
\varepsilon = v[n] - A\sin\varphi^-,\qquad H = \begin{bmatrix} A\cos\varphi^- & 0\end{bmatrix},\qquad
S = \max\bigl(HP^-H^{\top} + \hat r,\ 10^{-12}\bigr),\qquad K = \frac{P^-H^{\top}}{S}
```

3. **Huber weight** on the normalised innovation $`\xi = \varepsilon/\sqrt{S}`$:

```math
w = \begin{cases} 1, & |\xi| \le \delta \\ \delta/|\xi|, & |\xi| > \delta \end{cases}
\qquad K_{\mathrm{eff}} = w\,K
```

4. **Update**:

```math
x = x^- + K_{\mathrm{eff}}\,\varepsilon,\qquad
P = (I-K_{\mathrm{eff}}H)\,P^-\,(I-K_{\mathrm{eff}}H)^{\top} + w^2\,\hat r\,K K^{\top}
```

   $`P`$ is clipped to $`\pm10^{8}`$. The state correction is thus bounded by $`\delta\sqrt{S}\,K`$.

5. **Adapt R** from the raw (unweighted) innovation, with forgetting factor $`b`$:

```math
C \leftarrow b\,C + (1-b)\,\varepsilon^2,\qquad
\hat r \leftarrow \max\bigl(C - HP^-H^{\top},\ r_{\min}\bigr),\qquad r_{\min} = \max(r,\ 10^{-8})
```

6. **Constraints**: $`\varphi \bmod 2\pi`$; $`\omega`$ clamped to $`2\pi[20,160]`$ rad/s.

7. **Amplitude tracker** (RMS based, used at the next sample):

```math
m \leftarrow m + 0.01\,(v[n]^2 - m),\qquad A = \max\bigl(\sqrt{2m},\ 10^{-3}\bigr)
```

Differences from the description in the source docstring and from the textbook forms:

- Textbook Huber filtering inflates the measurement noise, $`R_{\mathrm{eff}} = R/w`$, and recomputes the
  gain. The code scales the already computed gain by $`w`$, which is not the same expression.
- The docstring describes a Sage–Husa update of $`Q`$. The code keeps $`Q`$ fixed.
- Because $`r_{\min} = r`$, the adaptive $`\hat r`$ can only **rise** above the configured `r`, never fall
  below it. The parameter description states a floor of `r/100`.
- In the docstring the roles of $`b`$ and $`1-b`$ in the innovation average are swapped relative to the code.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f1_kalman/raekf.py`, class `RAEKFEstimator`.
- State variables: $`x=[\varphi,\omega]`$ initialised to $`[0,\ 2\pi f_0]`$; $`P = 10\,I`$; $`A = 1`$ and
  $`m = 0.5`$; $`\hat r = C = r`$; sample counter. The `timestamp` argument is ignored.
- Validity: finite output, more than $`\lfloor 2f_s/f_0\rfloor = 333`$ samples processed (33.3 ms) and
  $`40\le\hat f\le 80`$ Hz. Exceptions inside the step are caught and returned as `NaN`, `valid = False`.
- Tuning parameters:
  - `q_omega` (default 1.0): standard deviation of the frequency random walk, rad/s per sample; fixed during
    the run (the description "adapted online" in the tuning spec does not match the code).
  - `r` (default 0.01): initial value **and lower bound** of the measurement-noise variance, V².
  - `huber_delta` (default 1.345): clipping threshold in units of innovation standard deviations. Smaller
    values reject outliers more aggressively and slow the response to genuine changes.
  - `forget_factor` (default 0.98): memory of the innovation-power average, about $`1/(1-b) = 50`$ samples
    (5 ms at 10 kHz).

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, clean 60 Hz tone, 1 pu, $`f_s`$ = 10 kHz,
> RMSE over the last 0.3 s).
>
> The RMS-based amplitude tracker is unbiased (mean 0.999 for a 1 pu input, unlike the 0.900 of
> `EKF_Freq`), but $`v^2`$ contains a $`2f_0`$ component and the tracker's 100-sample time constant lets it
> through: $`A`$ oscillates between 0.93 and 1.06. With the default `q_omega` the frequency state follows this
> periodic model error, giving a 120 Hz ripple of about 0.5 Hz amplitude.
>
> | Experiment | RMSE (Hz) |
> |---|---|
> | Defaults | 0.405 |
> | Defaults, amplitude frozen at the true value | < 1e-6 |
> | Defaults, amplitude smoothing coefficient 0.001 / 0.0001 instead of 0.01 | 0.041 / 0.004 |
> | `q_omega = 0.1` | 0.039 |
> | `q_omega = 0.01` (inside the tuning range) | 0.004 |
> | `q_omega = 10` | 3.70 |
> | `r = 1.0`, `q_omega = 1` | 0.039 |
>
> With `q_omega = 0.01` the demo signals give 0.004 Hz (step tail), 0.107 Hz (−2 Hz/s ramp, lag) and 0.008 Hz
> (harmonics). On the clean tone the Huber weight was never active and $`\hat r`$ stayed at its floor, so the
> default-configuration error is entirely the amplitude ripple; the robust and adaptive parts play no role
> in it. They do act on impulsive data: with 3 pu spikes every 50 ms added to a 40 dB SNR tone and
> `q_omega = 0.01`, RAEKF gave 0.004 Hz against 0.022 Hz for `EKF_Freq` (single run).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Bounded influence of single outliers (Huber weight) | Default configuration gives ~0.4 Hz RMSE on a clean tone (amplitude ripple × high bandwidth) |
| Measurement-noise variance rises automatically when the innovation power rises | Only R is adapted; Q is fixed, contrary to the docstring |
| Unbiased RMS amplitude estimate | $`\hat r`$ cannot fall below `r`; the adaptation is one-sided |
| Constant cost per sample; Joseph-type update with clipping | Huber weight applied to the gain, not the textbook $`R/w`$ form |
| With a small `q_omega` it reaches ~0.004 Hz on steady and step signals | Amplitude is still external to the filter; harmonics and DC are not modelled |
| | `q_omega` is per sample, so tuning does not transfer across sampling rates |

## 📚 References

1. **(Primary)** A. P. Sage, G. W. Husa, "Algorithms for sequential adaptive estimation of prior statistics," Proc. IEEE Symposium on Adaptive Processes, 1969 (as cited in the source).
2. P. J. Huber, *Robust Statistics*, Wiley, 1981 (as cited in the source).
3. W. Ding, J. Wang, C. Rizos, D. Kinlyside, "Improving adaptive Kalman estimation in GPS/INS integration," Journal of Navigation, vol. 60, no. 3, 2007 (as cited in the source).
4. R. K. Mehra, "On the identification of variances and adaptive Kalman filtering," IEEE Trans. Automatic Control, vol. 15, no. 2, 1970.
5. A. H. Mohamed, K. P. Schwarz, "Adaptive Kalman filtering for INS/GPS," Journal of Geodesy, vol. 73, 1999.
6. P. K. Dash, A. K. Pradhan, G. Panda, "Frequency estimation of distorted power system signals using extended complex Kalman filter," IEEE Trans. Power Delivery, vol. 14, no. 3, 1999.
7. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `q_omega` | `1.0` | range `[0.0001, 10.0, 8]` | Initial process noise std-dev on angular frequency (rad/s). Adapted online by Sage-Husa; this is the seed value. |
| `r` | `0.01` | range `[0.0001, 1.0, 8]` | Initial measurement noise variance (V²). Adapted online; sets the floor via R_min = r/100. |
| `huber_delta` | `1.345` | `0.5`, `1`, `1.345`, `2`, `3` | Huber threshold in units of normalised innovation. 1.345 gives 95 % Gaussian efficiency. Smaller → more robust, more bias; larger → less robust, less bias. |
| `forget_factor` | `0.98` | `0.95`, `0.97`, `0.98`, `0.99`, `0.995` | Sage-Husa exponential forgetting factor b ∈ (0,1). Controls the effective window: N_eff ≈ 1/(1-b). b=0.98 → N_eff≈50 samples (5 ms at 10 kHz). |

## 📈 Simulation

![RAEKF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/RAEKF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 411.8 mHz | 33.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 424.8 mHz | 33.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 817.1 mHz | 33.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 473.0 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 405.3 mHz | 99.3 % |
| `G1_E2_Gaussian_Noise` | 411.3 mHz | 98.3 % |
| `G2_E6_Freq_Step_60_to_59p5` | 411.2 mHz | 98.3 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 418.7 mHz | 99.3 % |
| `G3_E12_Phase_Jump` | 652.1 mHz | 98.3 % |
| `G3_E14_Noise_Harmonics` | 619.8 mHz | 98.3 % |
| `IBR_Nightmare` | 878.7 mHz | 99.3 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("RAEKF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method RAEKF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-raekf
```

---

⬅️ [Adaptive_EKF](Estimator-Adaptive_EKF) · [All estimators](Estimators) · [FFTPeak](Estimator-FFTPeak) ➡️
