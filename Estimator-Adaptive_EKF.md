[🏠 Home](Home) › [Estimators](Estimators) › 🎯 Kalman filters › **Adaptive_EKF**

# Adaptive Extended Kalman Filter

![registry id: Adaptive_EKF](https://img.shields.io/badge/registry%20id-Adaptive__EKF-1F3B64) ![family: Kalman](https://img.shields.io/badge/family-Kalman-227357) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 333 samples · 33.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-333%20samples%20%C2%B7%2033.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `AdaptiveEKFEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f1_kalman/adaptive_ekf.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f1_kalman/adaptive_ekf.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "q_omega": 1.0, "r": 0.01, "window_size": 50, "forget_factor": 0.98}` |

---

> [!WARNING]
> - With the **default configuration** the output has about 1.18 Hz RMSE on a clean, steady 60 Hz tone. The
>   cause is the external amplitude tracker combined with a large default `q_omega`, the same mechanism as in
>   `EKF_Freq`; see "Default-configuration behaviour".
> - The adaptation is weak by construction: the measurement-noise variance used by the filter is
>   $`0.9\,r + 0.1\,\overline{\varepsilon^2}`$, a fixed 10 % blend of the innovation power. On a clean tone it
>   stayed within 0.0094–0.0097 for `r = 0.01`, so the estimator behaves almost exactly like `EKF_Freq`.
> - The configuration key `window_size` (default 50) is present in the default configuration but is never
>   read by the code.

## 💡 Idea

A Kalman filter is only optimal when its noise covariances match reality. Innovation-based adaptive filtering
(Mehra, 1970; Mohamed & Schwarz, 1999) monitors the innovation sequence, whose variance should equal
$`HP^-H^{\top} + R`$ when the filter is consistent, and corrects $`R`$ (or $`Q`$) when the observed innovation
power departs from that value. This estimator applies a simplified version of the idea to the measurement-noise
variance of the phase/frequency EKF.

## 📐 Signal model

Same two-state model as `EKF_Freq`; the amplitude $`A`$ comes from an external tracker.

```math
x = \begin{bmatrix} \varphi \\ \omega \end{bmatrix},\qquad
x[n] = \underbrace{\begin{bmatrix} 1 & T_s \\ 0 & 1 \end{bmatrix}}_{F} x[n-1] + w[n],\qquad
Q = \begin{bmatrix} 0 & 0 \\ 0 & q_\omega^2 \end{bmatrix}
```

```math
v[n] = A\sin\varphi[n] + e[n],\qquad \mathrm{var}(e[n]) = \hat r[n]
```

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> INN(("−"))
    PRED["Predict phase, omega, P"] --> ZP["z_pred = A sin(phase)"]
    ZP --> INN
    INN --> K["Gain K using r_hat"]
    K --> UPD["Update phase, omega, P"]
    UPD --> PRED
    INN --> EMA["EMA of e^2"]
    EMA --> RH["r_hat = 0.9 r + 0.1 EMA"]
    RH --> K
    V --> AMP["A: EMA of sqrt(2)*abs(v)"]
    AMP --> ZP
    UPD --> F["f = omega / 2pi"]
```

Per sample, in the order executed:

1. **Predict**

```math
\varphi^- = \varphi + \omega T_s,\qquad \omega^- = \omega,\qquad P^- = F P F^{\top} + Q
```

   $`P^-`$ is symmetrised and its entries clipped to $`\pm10^{8}`$.

2. **Update** with the adaptive variance $`\hat r`$ from the previous sample:

```math
\varepsilon = v[n] - A\sin\varphi^-,\qquad H = \begin{bmatrix} A\cos\varphi^- & 0 \end{bmatrix},\qquad
S = HP^-H^{\top} + \hat r,\qquad K = \frac{P^-H^{\top}}{S}
```

```math
x = x^- + K\varepsilon,\qquad P = (I-KH)\,P^-\,(I-KH)^{\top} + \hat r\,KK^{\top},\qquad
P \leftarrow \tfrac12\,(P+P^{\top})
```

3. **Constraints**: $`\varphi \bmod 2\pi`$; $`\omega`$ clamped to $`2\pi[20,160]`$ rad/s.

4. **Amplitude tracker**: $`A \leftarrow A + 0.01\,(\sqrt2\,|v[n]| - A)`$, $`A \ge 10^{-3}`$.

5. **Noise adaptation**, with forgetting factor $`\beta`$ (`forget_factor`):

```math
\overline{\varepsilon^2} \leftarrow \beta\,\overline{\varepsilon^2} + (1-\beta)\,\varepsilon^2,\qquad
\hat r \leftarrow r + 0.1\,\bigl(\overline{\varepsilon^2} - r\bigr),\qquad 10^{-6} \le \hat r \le 10
```

6. **Output** $`\hat f = \omega/2\pi`$.

Differences from the textbook innovation-based estimator: covariance matching sets
$`\hat R = \overline{\varepsilon^2} - HP^-H^{\top}`$, removing the part of the innovation power explained by
the state uncertainty. The implementation does not subtract $`HP^-H^{\top}`$ and moves only one tenth of the
way from the configured `r` toward the raw innovation power (the code comment gives divergence prevention as
the reason). $`Q`$ is not adapted, and there is no outlier weighting (that is the role of `RAEKF`).

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f1_kalman/adaptive_ekf.py`, class `AdaptiveEKFEstimator`.
- State variables: $`x=[\varphi,\omega]`$ initialised to $`[0,\ 2\pi f_0]`$; $`P = 10\,I`$; amplitude
  $`A = 1`$; $`\hat r = \overline{\varepsilon^2} = r`$; sample counter. The `timestamp` argument is ignored.
- Validity: finite output, more than $`\lfloor 2f_s/f_0\rfloor = 333`$ samples processed (33.3 ms) and
  $`40\le\hat f\le 80`$ Hz. Exceptions inside the step are caught and returned as `NaN`, `valid = False`.
- Tuning parameters:
  - `q_omega` (default 1.0): standard deviation of the frequency random walk in rad/s per sample
    ($`q_\omega^2`$ is added to $`P_{\omega\omega}`$ every sample, not scaled by $`T_s`$).
  - `r` (default 0.01): base measurement-noise variance, V²; it carries 90 % of the weight in $`\hat r`$.
  - `forget_factor` (default 0.98): memory of the innovation-power average, about $`1/(1-\beta) = 50`$
    samples (5 ms at 10 kHz). Values nearer 1 give a smoother, slower $`\hat r`$.
  - `window_size`: unused.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, clean 60 Hz tone, 1 pu, $`f_s`$ = 10 kHz,
> RMSE over the last 0.3 s of 1 s).
>
> The amplitude tracker averages $`\sqrt2\,|v|`$, which converges to $`2\sqrt2/\pi \approx 0.900\,A`$ and
> ripples at $`2f_0`$ (0.82–0.98 for a 1 pu input). The model $`0.9\sin\hat\varphi`$ cannot fit the peaks of
> the real waveform, and the default `q_omega` makes the frequency state agile enough to turn that periodic
> misfit into a 120 Hz frequency ripple (about 1.6 Hz amplitude) plus a +0.30 Hz mean offset. The adaptive
> $`\hat r`$ does not counteract it: it settles slightly *below* `r` (0.0094–0.0097), which makes the gain
> marginally higher than in `EKF_Freq` and explains the slightly larger error (1.178 vs 1.148 Hz).
>
> | Experiment | RMSE (Hz) |
> |---|---|
> | Defaults | 1.178 |
> | Defaults, amplitude frozen at the true value (tracker disabled) | < 1e-6 |
> | `q_omega = 0.1` | 0.110 |
> | `q_omega = 0.01` (inside the tuning range) | 0.011 |
> | `q_omega = 10` | 8.86 |
> | `r = 1.0`, `q_omega = 1` | 0.113 |
>
> With `q_omega = 0.01` the demo signals give 0.011 Hz (step tail), 0.111 Hz (−2 Hz/s ramp, tracking lag) and
> 0.015 Hz (harmonics). The ≈1.2–1.3 Hz entries of the published coverage matrix are this
> default-configuration artefact.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Constant cost per sample; Joseph-form update with symmetrisation and clipping | Default configuration gives ~1.18 Hz RMSE on a clean tone (amplitude bias × high bandwidth) |
| Measurement-noise variance follows the innovation power without a restart | Adaptation limited to a 10 % blend; in the tests it behaved like `EKF_Freq` |
| Bounded $`\hat r`$ (1e-6 to 10) prevents a degenerate gain | Innovation power is used without subtracting $`HP^-H^{\top}`$, so it is not a covariance-matching estimate of R |
| With a small `q_omega` it reaches ~0.01 Hz on steady and step signals | Q is not adapted; no outlier rejection |
| | Amplitude is external and biased to 0.90 A; harmonics and DC are not modelled |
| | `window_size` is a dead configuration key; `q_omega` is per sample and does not transfer across sampling rates |

## 📚 References

1. **(Primary)** R. K. Mehra, "On the identification of variances and adaptive Kalman filtering," IEEE Trans. Automatic Control, vol. 15, no. 2, 1970.
2. A. H. Mohamed, K. P. Schwarz, "Adaptive Kalman filtering for INS/GPS," Journal of Geodesy, vol. 73, 1999.
3. A. P. Sage, J. L. Melsa, *Estimation Theory with Applications to Communications and Control*, McGraw-Hill, 1971 (as cited in the source).
4. P. S. Maybeck, *Stochastic Models, Estimation, and Control*, Volume 1, Academic Press, 1982 (as cited in the source).
5. P. K. Dash, A. K. Pradhan, G. Panda, "Frequency estimation of distorted power system signals using extended complex Kalman filter," IEEE Trans. Power Delivery, vol. 14, no. 3, 1999.
6. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `q_omega` | `1.0` | range `[0.0001, 10.0, 8]` | Process noise for angular frequency state. Larger → faster adaptation to frequency changes but noisier output. |
| `r` | `0.01` | range `[0.0001, 1.0, 8]` | Base measurement noise variance (V²). |
| `forget_factor` | `0.98` | `0.95`, `0.97`, `0.98`, `0.99`, `0.995` | Exponential forgetting factor for innovation variance estimate. Values closer to 1.0 → slower adaptation but smoother estimates. |

## 📈 Simulation

![Adaptive_EKF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/Adaptive_EKF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 1.19 Hz | 33.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 1.20 Hz | 33.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 1.50 Hz | 33.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 1.20 Hz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 1.18 Hz | 99.3 % |
| `G1_E2_Gaussian_Noise` | 1.18 Hz | 98.3 % |
| `G2_E6_Freq_Step_60_to_59p5` | 1.19 Hz | 98.3 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 1.20 Hz | 99.3 % |
| `G3_E12_Phase_Jump` | 1.30 Hz | 98.3 % |
| `G3_E14_Noise_Harmonics` | 1.28 Hz | 98.3 % |
| `IBR_Nightmare` | 1.31 Hz | 99.3 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("Adaptive_EKF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method Adaptive_EKF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-adaptive_ekf
```

---

⬅️ [CKF](Estimator-CKF) · [All estimators](Estimators) · [RAEKF](Estimator-RAEKF) ➡️
