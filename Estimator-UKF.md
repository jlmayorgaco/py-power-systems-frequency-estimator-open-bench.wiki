[🏠 Home](Home) › [Estimators](Estimators) › 🎯 Kalman filters › **UKF**

# Unscented Kalman Filter

![registry id: UKF](https://img.shields.io/badge/registry%20id-UKF-1F3B64) ![family: Kalman](https://img.shields.io/badge/family-Kalman-227357) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 333 samples · 33.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-333%20samples%20%C2%B7%2033.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `UKFEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f1_kalman/ukf.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f1_kalman/ukf.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "q_omega": 1.0, "r": 0.01, "alpha": 0.001, "beta": 2.0, "kappa": 0.0}` |

---

> [!WARNING]
> - With the **default configuration** the output has about 1.15 Hz RMSE on a clean, steady 60 Hz tone. The
>   cause is the external amplitude tracker combined with a large default `q_omega`, the same mechanism as in
>   `EKF_Freq`; see "Default-configuration behaviour".
> - With the default `alpha = 1e-3` the sigma points lie so close to the mean that the filter is numerically
>   a finite-difference EKF. In the experiments below it did not differ from `EKF_Freq` by more than 0.5 %.
> - `kappa = -2.0`, a value listed in the estimator's own tuning grid, raises `ZeroDivisionError` in `reset()`
>   (verified), because $`L+\kappa = 0`$ makes $`L+\lambda = 0`$.

> [!TIP]
> **Update, December 2026.** The crash described above is fixed ([#293](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/293)). The constructor now raises a clear `ValueError` when α²(L+κ) ≤ 0, and `kappa = -2.0` was removed from the tuning grid. Output with the default configuration is unchanged. A new test builds every registered estimator once for each value in its tuning grid.
>
> **Startup and the 20 Hz floor.** The filter limits its internal frequency to no less than half of `MIN_VALID_FREQ_HZ` (20 Hz). A study on new records ([#279](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/279)) found that with the tuned noise pair and RMS amplitude the filter loses 35 of 720 records at 60 Hz from a matched start; the lost records stay near 20 Hz. With the original noise parameters none is lost. A post-hoc sweep shows the floor decides whether a lost record returns: at 50 Hz the same losses appear when the floor is lowered in proportion, so the absence of losses at 50 Hz is not evidence of a robust startup. The twelve failures recorded earlier are startup losses, not rounding. No correction has been validated.

## 💡 Idea

Instead of linearising the measurement function with a Jacobian (EKF), the unscented Kalman filter propagates a
small deterministic set of *sigma points* through the nonlinear model and recovers the predicted mean,
covariance and cross-covariance from weighted sample statistics (Julier & Uhlmann, 2004). No derivatives are
needed and second-order effects of the nonlinearity are captured when the points are spread on the scale of
the state uncertainty.

## 📐 Signal model

Identical to `EKF_Freq`: phase and angular frequency as states, constant-frequency process model, sinusoidal
measurement with an externally supplied amplitude $`A`$.

```math
x = \begin{bmatrix} \varphi \\ \omega \end{bmatrix},\qquad
\varphi[n] = \varphi[n-1] + T_s\,\omega[n-1],\quad \omega[n] = \omega[n-1] + w_\omega[n],\quad
\mathrm{var}(w_\omega) = q_\omega^2
```

```math
v[n] = A\sin\varphi[n] + e[n],\qquad e[n]\sim\mathcal N(0,r)
```

## ⚙️ Algorithm

```mermaid
flowchart LR
    XP["x, P (posterior)"] --> SP["5 sigma points"]
    SP --> PR["phase_i += Ts * omega_i"]
    PR --> ST["weighted mean, cov; add q^2 to P_ww"]
    PR --> Z["z_i = A sin(phase_i)"]
    Z --> G["S, cross-cov, gain K"]
    ST --> G
    V["v[n]"] --> G
    G --> XP
    V --> AMP["A: EMA of sqrt(2)*abs(v)"]
    AMP --> Z
```

**Sigma points and weights** ($`L = 2`$, $`\lambda = \alpha^2(L+\kappa) - L`$). With the lower Cholesky factor
$`C C^{\top} = (L+\lambda)\,P`$ and $`c_j`$ its columns:

```math
\mathcal X_0 = x,\qquad \mathcal X_j = x + c_j,\qquad \mathcal X_{j+L} = x - c_j,\qquad j = 1,2
```

```math
W^{(m)}_0 = \frac{\lambda}{L+\lambda},\qquad W^{(c)}_0 = W^{(m)}_0 + (1-\alpha^2+\beta),\qquad
W^{(m)}_i = W^{(c)}_i = \frac{1}{2(L+\lambda)}\quad (i\ge 1)
```

**Shared update kernel** (`sigma_update` in `_sigma.py`, also used by `CKF`), per sample:

1. Propagate each point: $`\mathcal X_i^{\varphi} \leftarrow \mathcal X_i^{\varphi} + T_s\,\mathcal X_i^{\omega}`$.
2. Predicted statistics; the process noise is added afterwards, on the frequency variance only:

```math
x^- = \sum_i W^{(m)}_i \mathcal X_i,\qquad
P^- = \sum_i W^{(c)}_i (\mathcal X_i - x^-)(\mathcal X_i - x^-)^{\top} + \begin{bmatrix} 0 & 0 \\ 0 & q_\omega^2 \end{bmatrix}
```

3. Measurement through the **same** propagated points (they are not redrawn from $`P^-`$):

```math
\mathcal Z_i = A\sin\mathcal X_i^{\varphi},\qquad \hat z = \sum_i W^{(m)}_i \mathcal Z_i,\qquad
S = \sum_i W^{(c)}_i (\mathcal Z_i-\hat z)^2 + r
```

```math
P_{xz} = \sum_i W^{(c)}_i (\mathcal X_i - x^-)(\mathcal Z_i-\hat z),\qquad K = \frac{P_{xz}}{S}
```

4. Update ($`K = 0`$ if $`|S| < 10^{-12}`$):

```math
x = x^- + K\,(v[n]-\hat z),\qquad P = P^- - K K^{\top} S
```

5. Constraints and amplitude, as in `EKF_Freq`: $`\varphi \bmod 2\pi`$; $`\omega`$ clamped to
   $`2\pi[20,160]`$ rad/s; $`A \leftarrow A + 0.01(\sqrt2\,|v[n]| - A)`$, $`A \ge 10^{-3}`$. Output
   $`\hat f = \omega/2\pi`$.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f1_kalman/ukf.py`, class `UKFEstimator`; shared kernel in
  `src/openfreqbench/estimators/monophasic/f1_kalman/_sigma.py`.
- State variables: $`x = [\varphi,\omega]`$ initialised to $`[0,\ 2\pi f_0]`$; $`P = 10\,I`$; amplitude
  $`A = 1`$; weights computed once in `reset()`; sample counter. The `timestamp` argument is ignored.
- Validity: finite output, more than $`\lfloor 2f_s/f_0\rfloor = 333`$ samples processed (33.3 ms) and
  $`40\le\hat f\le 80`$ Hz. There is no fallback if the Cholesky factorisation fails: the exception is caught
  in `update()` and the sample is returned as `NaN`, `valid = False`. No such failure occurred in the runs
  reported here.
- The covariance update is the plain form $`P^- - KK^{\top}S`$ without symmetrisation or clipping.
- Tuning parameters:
  - `q_omega` (default 1.0): standard deviation of the frequency random walk in rad/s per sample
    ($`q_\omega^2`$ is added to $`P_{\omega\omega}`$ every sample, not scaled by $`T_s`$).
  - `r` (default 0.01): measurement-noise variance, V².
  - `alpha` (default 1e-3), `kappa` (default 0), `beta` (default 2): unscented-transform scaling. With the
    defaults $`L+\lambda = 2\times10^{-6}`$, so the points sit at $`\pm 1.4\times10^{-3}`$ Cholesky columns
    from the mean and the weights are $`W^{(m)}_0 \approx -10^{6}`$, $`W_i = 2.5\times10^{5}`$. The transform
    then acts as a numerical derivative. Changing `alpha` to 0.1 or 1.0, or `kappa` to −1 or 2, changed the
    clean-tone RMSE only in the fourth digit (1.1522–1.1524 Hz).

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, clean 60 Hz tone, 1 pu, $`f_s`$ = 10 kHz,
> RMSE over the last 0.3 s of 1 s).
>
> The amplitude tracker averages $`\sqrt2\,|v|`$, which converges to $`2\sqrt2/\pi \approx 0.900\,A`$ and
> ripples at $`2f_0`$ (0.82–0.98 for a 1 pu input). The model $`0.9\sin\hat\varphi`$ cannot fit the peaks of
> the real waveform, and the default `q_omega` makes the frequency state agile enough to turn that periodic
> misfit into a 120 Hz frequency ripple (about 1.6 Hz amplitude) plus a +0.29 Hz mean offset.
>
> | Experiment | RMSE (Hz) |
> |---|---|
> | Defaults | 1.152 |
> | Defaults, amplitude frozen at the true value (tracker disabled) | 0.006 |
> | `q_omega = 0.1` | 0.108 |
> | `q_omega = 0.01` (inside the tuning range) | 0.011 |
> | `q_omega = 10` | 8.85 |
> | `r = 1.0`, `q_omega = 1` | 0.120 |
>
> With `q_omega = 0.01` the demo signals give 0.011 Hz (step tail), 0.113 Hz (−2 Hz/s ramp, tracking lag) and
> 0.015 Hz (harmonics). The ≈1.2 Hz entries of the published coverage matrix are this default-configuration
> artefact, not a property of the unscented transform.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Derivative-free: no Jacobian to derive or maintain | Default configuration gives ~1.15 Hz RMSE on a clean tone (amplitude bias × high bandwidth) |
| Constant cost per sample (5 points, 2 states) | With default `alpha` it is numerically equivalent to the EKF; no accuracy gain was observed |
| Same kernel as `CKF`, which makes the two directly comparable | Weights of order 1e6 with opposite signs; `kappa = -2` in the tuning grid crashes `reset()` |
| With a small `q_omega` it reaches ~0.01 Hz on steady and step signals | No Cholesky fallback, no symmetrisation of $`P`$ |
| | Amplitude is external and biased to 0.90 A; harmonics and DC are not modelled |
| | `q_omega` is per sample, so tuning does not transfer across sampling rates |

## 📚 References

1. **(Primary)** S. J. Julier, J. K. Uhlmann, "Unscented filtering and nonlinear estimation," Proceedings of the IEEE, vol. 92, no. 3, 2004.
2. S. J. Julier, J. K. Uhlmann, "A new extension of the Kalman filter to nonlinear systems," Proc. AeroSense: 11th Int. Symp. on Aerospace/Defense Sensing, Simulation and Controls, 1997 (as cited in the source).
3. E. A. Wan, R. van der Merwe, "The unscented Kalman filter for nonlinear estimation," Adaptive Systems for Signal Processing, Communications, and Control Symposium (AS-SPCC), 2000 (as cited in the source).
4. D. Simon, *Optimal State Estimation: Kalman, H∞, and Nonlinear Approaches*, Wiley, 2006.
5. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `q_omega` | `1.0` | range `[0.0001, 10.0, 8]` | Process noise for angular frequency state. Larger → faster adaptation to frequency changes but noisier output. |
| `r` | `0.01` | range `[0.0001, 1.0, 8]` | Measurement noise variance (V²). |
| `alpha` | `0.001` | `0.0001`, `0.001`, `0.01`, `0.1`, `1` | UKF spread parameter alpha. Controls spread of sigma points. |
| `beta` | `2.0` | `1`, `2`, `3`, `4`, `5` | UKF parameter β. Incorporates prior knowledge of distribution (2.0 optimal for Gaussian). |
| `kappa` | `0.0` | `-2`, `-1`, `0`, `1`, `2` | UKF secondary scaling parameter κ. Usually set to 0 or 3-L. |

## 📈 Simulation

![UKF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/UKF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 1.16 Hz | 33.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 1.17 Hz | 33.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 1.48 Hz | 33.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 1.04 Hz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 1.71 Hz | 99.3 % |
| `G1_E2_Gaussian_Noise` | 1.02 Hz | 98.3 % |
| `G2_E6_Freq_Step_60_to_59p5` | 631.4 mHz | 98.3 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 707.7 mHz | 99.3 % |
| `G3_E12_Phase_Jump` | 1.04 Hz | 98.3 % |
| `G3_E14_Noise_Harmonics` | 1.03 Hz | 98.3 % |
| `IBR_Nightmare` | 1.70 Hz | 99.3 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("UKF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method UKF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-ukf
```

---

⬅️ [EKF_Freq](Estimator-EKF_Freq) · [All estimators](Estimators) · [CKF](Estimator-CKF) ➡️
