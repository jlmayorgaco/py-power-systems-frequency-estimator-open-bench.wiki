[🏠 Home](Home) › [Estimators](Estimators) › 🎯 Kalman filters › **CKF**

# Cubature Kalman Filter

![registry id: CKF](https://img.shields.io/badge/registry%20id-CKF-1F3B64) ![family: Kalman](https://img.shields.io/badge/family-Kalman-227357) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 333 samples · 33.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-333%20samples%20%C2%B7%2033.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `CKFEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f1_kalman/ckf.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f1_kalman/ckf.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "q_omega": 1.0, "r": 0.01}` |

---

> [!WARNING]
> With the **default configuration** the output has about 1.15 Hz RMSE on a clean, steady 60 Hz tone. The cause
> is the external amplitude tracker combined with a large default `q_omega`, the same mechanism as in
> `EKF_Freq` and `UKF`; see "Default-configuration behaviour". For this two-state model and these settings the
> cubature rule gave no measurable advantage over the EKF.

> [!TIP]
> **Update, December 2026.** **Startup and the 20 Hz floor.** Like `UKF`, this filter limits its internal frequency to no less than half of `MIN_VALID_FREQ_HZ` (20 Hz). In the capture study of [#279](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/279) it loses the same twelve archived records as `UKF` when given `UKF`'s tuned noise pair. See the [UKF page](Estimator-UKF) for what the floor does to a record that loses lock at startup.

## 💡 Idea

The cubature Kalman filter (Arasaratnam & Haykin, 2009) approximates the Gaussian-weighted integrals of the
Bayesian filter with a third-degree spherical-radial cubature rule. For an $`L`$-dimensional state this means
$`2L`$ equally weighted points placed symmetrically at $`\pm\sqrt{L}`$ along the columns of a square root of
the covariance. Compared with the unscented filter there is no centre point, no negative weight and no scaling
parameter to choose.

## 📐 Signal model

Identical to `EKF_Freq` and `UKF`: phase and angular frequency as states, constant-frequency process model,
sinusoidal measurement with an externally supplied amplitude $`A`$.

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
    XP["x, P (posterior)"] --> SP["4 cubature points"]
    SP --> PR["phase_i += Ts * omega_i"]
    PR --> ST["mean, cov; add q^2 to P_ww"]
    PR --> Z["z_i = A sin(phase_i)"]
    Z --> G["S, cross-cov, gain K"]
    ST --> G
    V["v[n]"] --> G
    G --> XP
    V --> AMP["A: EMA of sqrt(2)*abs(v)"]
    AMP --> Z
```

**Cubature points** ($`L = 2`$). With the lower Cholesky factor $`C C^{\top} = P`$ and $`c_j`$ its columns:

```math
\mathcal X_j = x + \sqrt{L}\,c_j,\qquad \mathcal X_{j+L} = x - \sqrt{L}\,c_j,\qquad j = 1,2,\qquad
W_i = \frac{1}{2L} = \frac14
```

**Shared update kernel** (`sigma_update` in `_sigma.py`, also used by `UKF`; here the mean and covariance
weights are the same vector), per sample:

1. Propagate each point: $`\mathcal X_i^{\varphi} \leftarrow \mathcal X_i^{\varphi} + T_s\,\mathcal X_i^{\omega}`$.
2. Predicted statistics; process noise is added afterwards, on the frequency variance only:

```math
x^- = \sum_i W_i\,\mathcal X_i,\qquad
P^- = \sum_i W_i\,(\mathcal X_i - x^-)(\mathcal X_i - x^-)^{\top} + \begin{bmatrix} 0 & 0 \\ 0 & q_\omega^2 \end{bmatrix}
```

3. Measurement through the **same** propagated points:

```math
\mathcal Z_i = A\sin\mathcal X_i^{\varphi},\qquad \hat z = \sum_i W_i\,\mathcal Z_i,\qquad
S = \sum_i W_i\,(\mathcal Z_i-\hat z)^2 + r,\qquad
P_{xz} = \sum_i W_i\,(\mathcal X_i - x^-)(\mathcal Z_i-\hat z)
```

4. Update ($`K = 0`$ if $`|S| < 10^{-12}`$):

```math
K = \frac{P_{xz}}{S},\qquad x = x^- + K\,(v[n]-\hat z),\qquad P = P^- - K K^{\top} S
```

5. Constraints and amplitude: $`\varphi \bmod 2\pi`$; $`\omega`$ clamped to $`2\pi[20,160]`$ rad/s;
   $`A \leftarrow A + 0.01(\sqrt2\,|v[n]| - A)`$, $`A \ge 10^{-3}`$. Output $`\hat f = \omega/2\pi`$.

Difference from the textbook CKF: the standard algorithm draws a second set of cubature points from the
predicted covariance $`P^-`$ before the measurement update. The implementation reuses the propagated points, so
the added $`q_\omega^2`$ does not enter $`S`$ or $`P_{xz}`$ in the same step. Because the process noise acts on
$`\omega`$ only and the measurement depends on $`\varphi`$ only, the practical effect is expected to be small;
this was not tested.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f1_kalman/ckf.py`, class `CKFEstimator`; shared kernel in
  `src/openfreqbench/estimators/monophasic/f1_kalman/_sigma.py`.
- State variables: $`x = [\varphi,\omega]`$ initialised to $`[0,\ 2\pi f_0]`$; $`P = 10\,I`$; amplitude
  $`A = 1`$; sample counter. The `timestamp` argument is ignored.
- Cholesky safeguard: if the factorisation of $`P`$ fails, it is retried on $`P + 10^{-6} I`$. If that also
  fails, the exception is caught in `update()` and the sample is returned as `NaN`, `valid = False`. No
  failure occurred in the runs reported here.
- The covariance update is the plain form $`P^- - KK^{\top}S`$, without symmetrisation or clipping.
- Validity: finite output, more than $`\lfloor 2f_s/f_0\rfloor = 333`$ samples processed (33.3 ms) and
  $`40\le\hat f\le 80`$ Hz.
- Tuning parameters:
  - `q_omega` (default 1.0): standard deviation of the frequency random walk in rad/s per sample
    ($`q_\omega^2`$ is added to $`P_{\omega\omega}`$ every sample, not scaled by $`T_s`$). At 10 kHz the
    default allows about 16 Hz of drift per $`\sqrt{\text{s}}`$.
  - `r` (default 0.01): measurement-noise variance, V².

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
> | `r = 1.0`, `q_omega = 1` | 0.791 |
>
> With `q_omega = 0.01` the demo signals give 0.011 Hz (step tail), 0.113 Hz (−2 Hz/s ramp, tracking lag) and
> 0.015 Hz (harmonics). The ≈1.2 Hz entries of the published coverage matrix are this default-configuration
> artefact.
>
> One observation is **not explained**: at `r = 1.0` the CKF gives 0.79 Hz while `UKF` and `EKF_Freq` give
> 0.12 and 0.11 Hz on the same signal. No `NaN` samples were produced. A plausible reason is the wider point
> spread of the cubature rule when the phase variance is larger, but this is a hypothesis and was not tested.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Derivative-free; equal positive weights, no scaling parameters | Default configuration gives ~1.15 Hz RMSE on a clean tone (amplitude bias × high bandwidth) |
| Constant cost per sample (4 points, 2 states) | Results equal to `UKF`/`EKF_Freq` to three digits at default `r`; no accuracy gain observed |
| Cholesky retry with diagonal loading | Unexplained degradation relative to UKF/EKF at `r = 1.0` |
| With a small `q_omega` it reaches ~0.01 Hz on steady and step signals | Points are not redrawn after the prediction step, unlike the textbook algorithm |
| | Amplitude is external and biased to 0.90 A; harmonics and DC are not modelled |
| | `q_omega` is per sample, so tuning does not transfer across sampling rates |

## 📚 References

1. **(Primary)** I. Arasaratnam, S. Haykin, "Cubature Kalman filters," IEEE Trans. Automatic Control, vol. 54, no. 6, 2009.
2. S. J. Julier, J. K. Uhlmann, "Unscented filtering and nonlinear estimation," Proceedings of the IEEE, vol. 92, no. 3, 2004.
3. D. Simon, *Optimal State Estimation: Kalman, H∞, and Nonlinear Approaches*, Wiley, 2006.
4. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `q_omega` | `1.0` | range `[0.0001, 10.0, 8]` | Process noise std-dev on angular frequency (rad/s/sample). Larger → faster adaptation to frequency changes but noisier output. |
| `r` | `0.01` | range `[0.0001, 1.0, 8]` | Measurement noise variance (V²). |

## 📈 Simulation

![CKF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/CKF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 1.16 Hz | 33.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 1.17 Hz | 33.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 1.48 Hz | 33.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 1.20 Hz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 1.15 Hz | 99.3 % |
| `G1_E2_Gaussian_Noise` | 1.15 Hz | 98.3 % |
| `G2_E6_Freq_Step_60_to_59p5` | 1.16 Hz | 98.3 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 1.17 Hz | 99.3 % |
| `G3_E12_Phase_Jump` | 1.28 Hz | 98.3 % |
| `G3_E14_Noise_Harmonics` | 1.26 Hz | 98.3 % |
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

est = registered_method("CKF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method CKF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-ckf
```

---

⬅️ [UKF](Estimator-UKF) · [All estimators](Estimators) · [Adaptive_EKF](Estimator-Adaptive_EKF) ➡️
