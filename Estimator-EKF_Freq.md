[🏠 Home](Home) › [Estimators](Estimators) › 🎯 Kalman filters › **EKF_Freq**

# Extended Kalman Filter

![registry id: EKF_Freq](https://img.shields.io/badge/registry%20id-EKF__Freq-1F3B64) ![family: Kalman](https://img.shields.io/badge/family-Kalman-227357) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 333 samples · 33.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-333%20samples%20%C2%B7%2033.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `EKFFreqEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f1_kalman/ekf_freq.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f1_kalman/ekf_freq.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "q_omega": 1.0, "r": 0.01}` |

---

> [!WARNING]
> With the **default configuration** this estimator shows about 1.15 Hz RMSE on a clean, steady 60 Hz tone
> (a 120 Hz ripple plus a +0.29 Hz mean bias). The cause is the built-in amplitude tracker combined with a very
> large default process noise, not the Kalman recursion itself; see "Default-configuration behaviour" below.
> Treat default results as a known-bad operating point, not as the capability of the EKF.

> [!TIP]
> **Update, December 2026.** **Startup and the 20 Hz floor.** Like `UKF`, this filter limits its internal frequency to no less than half of `MIN_VALID_FREQ_HZ` (20 Hz). In the capture study of [#279](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/279) it loses the same twelve archived records as `UKF` when given `UKF`'s tuned noise pair. See the [UKF page](Estimator-UKF) for what the floor does to a record that loses lock at startup.

## 💡 Idea

A sinusoid of unknown phase and frequency is a nonlinear function of its state, so the Kalman filter cannot be
applied directly. The extended Kalman filter (EKF) linearises the measurement equation around the predicted
phase at every sample and then runs the ordinary Kalman predict/update cycle. The frequency is not measured: it
is inferred from how fast the phase has to advance for the model to keep matching the voltage samples.

## 📐 Signal model

Two states, phase and angular frequency, with a constant-frequency (random-walk) process model:

```math
x[n] = \begin{bmatrix} \varphi[n] \\ \omega[n] \end{bmatrix},\qquad
x[n] = \underbrace{\begin{bmatrix} 1 & T_s \\ 0 & 1 \end{bmatrix}}_{F} x[n-1] + w[n],\qquad
Q = \begin{bmatrix} 0 & 0 \\ 0 & q_\omega^2 \end{bmatrix}
```

```math
v[n] = A\,\sin\varphi[n] + e[n],\qquad e[n]\sim\mathcal N(0,\,r)
```

The amplitude $`A`$ is **not** a state. It is supplied by a separate first-order tracker (see Algorithm) and
treated as a known constant inside the filter.

The textbook formulations for power-system frequency (Girgis & Hwang, 1984; Dash et al., 1999) carry the
amplitude information inside the state vector (in-phase/quadrature or complex phasor states). This
implementation differs: it is a real-valued two-state phase/frequency filter with an external amplitude
estimate, so amplitude errors enter the filter as unmodelled measurement error.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> INN(("−"))
    PRED["Predict: phase += omega*Ts"] --> H["z_pred = A sin(phase)"]
    H --> INN
    INN --> K["Kalman gain K"]
    K --> UPD["Update phase, omega"]
    UPD --> PRED
    UPD --> F["f = omega / 2pi"]
    V --> AMP["A: EMA of sqrt(2)*abs(v)"]
    AMP --> H
```

Per sample, in the order executed by the code:

1. **Predict**

```math
\varphi^- = \varphi + \omega T_s,\qquad \omega^- = \omega,\qquad P^- = F P F^{\top} + Q
```

   The entries of $`P^-`$ are clipped to $`\pm 10^{8}`$.

2. **Linearise and update** with the amplitude from the previous sample

```math
\hat z = A\sin\varphi^-,\qquad H = \begin{bmatrix} A\cos\varphi^- & 0 \end{bmatrix},\qquad
S = H P^- H^{\top} + r,\qquad K = \frac{P^- H^{\top}}{S}
```

```math
x = x^- + K\,(v[n]-\hat z),\qquad
P = (I-KH)\,P^-\,(I-KH)^{\top} + r\,K K^{\top}\quad\text{(Joseph form)}
```

3. **Constraints**: $`\varphi \leftarrow \varphi \bmod 2\pi`$; $`\omega`$ is clamped to
   $`2\pi\,[20,\ 160]`$ rad/s (half the minimum and twice the maximum valid frequency).

4. **Amplitude tracker** (outside the filter, used at the next sample)

```math
A \leftarrow A + 0.01\,\bigl(\sqrt{2}\,|v[n]| - A\bigr),\qquad A \ge 10^{-3}
```

5. **Output** $`\hat f[n] = \omega/2\pi`$, with no output smoothing.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f1_kalman/ekf_freq.py`, class `EKFFreqEstimator`.
- State variables: $`x=[\varphi,\omega]`$ initialised to $`[0,\ 2\pi f_0]`$; covariance $`P = 10\,I`$;
  amplitude $`A = 1`$; sample counter. The `timestamp` argument is ignored; time advances by $`T_s`$ per call.
- Validity: the output is flagged valid when it is finite, more than
  $`\lfloor 2 f_s/f_0\rfloor = 333`$ samples (two nominal cycles, 33.3 ms) have been processed, and
  $`40 \le \hat f \le 80`$ Hz. Note that the clamp in step 3 is wider than the validity range.
- Any exception inside the step is caught and returned as `NaN` with `valid = False`.
- Tuning parameters:
  - `q_omega` (default 1.0): standard deviation of the frequency random walk, in rad/s **per sample**. It enters
    as $`q_\omega^2`$ added to $`P_{\omega\omega}`$ at every sample, with no scaling by $`T_s`$. At 10 kHz the
    default corresponds to a random walk of 100 rad/s (about 16 Hz) per $`\sqrt{\text{s}}`$, i.e. a very
    high-bandwidth filter.
  - `r` (default 0.01): measurement-noise variance in V². Only the ratio $`q_\omega/\sqrt{r}`$ matters for the
    steady-state gain (verified: `r = 1` and `q_omega = 0.1` give the same RMSE to four digits).

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, clean 60 Hz tone, 1 pu, $`f_s`$ = 10 kHz,
> RMSE over the last 0.3 s of 1 s).
>
> The amplitude tracker averages $`\sqrt2\,|v|`$. For a sinusoid the mean of $`|\sin|`$ is $`2/\pi`$, so the
> tracker converges to $`2\sqrt2/\pi \approx 0.900\,A`$ instead of $`A`$, and with its 100-sample time constant
> it also ripples at $`2f_0`$ (measured 0.82–0.98 for a 1 pu input). The filter therefore tries to fit
> $`0.9\sin\hat\varphi`$ to $`\sin\varphi`$, which is impossible near the peaks. Because the default
> `q_omega` makes the frequency state very agile, this periodic misfit is converted into a 120 Hz frequency
> ripple of about 1.6 Hz amplitude plus a +0.29 Hz mean offset.
>
> | Experiment | RMSE (Hz) |
> |---|---|
> | Defaults (`q_omega = 1`, `r = 0.01`) | 1.148 |
> | Defaults, amplitude frozen at the true value (tracker disabled) | < 1e-6 |
> | Defaults, amplitude frozen at 0.900 | 1.142 |
> | `q_omega = 0.1` | 0.107 |
> | `q_omega = 0.01` (a value of the estimator's own tuning grid) | 0.011 |
> | `q_omega = 10` | 8.69 |
> | `r = 1.0` (grid value), `q_omega = 1` | 0.107 |
>
> The ripple is proportional to `q_omega` over the tested range, and it disappears when the amplitude is
> correct, so the amplitude bias is the root cause and the default `q_omega` is the amplifier. With
> `q_omega = 0.01` the demo signals give 0.011 Hz (step tail), 0.113 Hz (−2 Hz/s ramp, tracking lag) and
> 0.015 Hz (harmonics); the price is a slower step response (about 100 ms to come within 0.05 Hz of a
> 0.5 Hz step). The ~1.15–1.28 Hz values in the published coverage matrix are this default-configuration
> artefact and are nearly independent of the scenario.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Constant cost per sample, two states, 2×2 covariance | Default configuration gives ~1.15 Hz RMSE on a clean tone (amplitude bias × high bandwidth) |
| Sample-rate output with no window; latency set by the gain, not by a buffer | Amplitude is external to the filter and biased to 0.90 A; there is no amplitude state |
| Joseph-form update and covariance clipping keep $`P`$ well behaved | `q_omega` is per sample and not scaled by $`T_s`$, so a tuned value does not transfer across sampling rates |
| With a small `q_omega` it reaches ~0.01 Hz on steady and step signals | Constant-frequency model: steady lag on ramps (0.11 Hz at −2 Hz/s with `q_omega = 0.01`) |
| | Harmonics and DC offset are not modelled; they act as coloured measurement noise |
| | Exceptions are converted to invalid samples rather than raised |

## 📚 References

1. **(Primary)** P. K. Dash, A. K. Pradhan, G. Panda, "Frequency estimation of distorted power system signals using extended complex Kalman filter," IEEE Trans. Power Delivery, vol. 14, no. 3, 1999. Cited in the source; the implementation is a real-valued two-state variant, not the complex-state filter of this paper.
2. A. A. Girgis, T. L. D. Hwang, "Optimal estimation of voltage phasors and frequency deviation using linear and non-linear Kalman filtering: theory and limitations," IEEE Trans. Power Apparatus and Systems, vol. PAS-103, no. 10, 1984.
3. R. G. Brown, P. Y. C. Hwang, *Introduction to Random Signals and Applied Kalman Filtering*, 3rd ed., Wiley, 1997 (as cited in the source).
4. D. Simon, *Optimal State Estimation: Kalman, H∞, and Nonlinear Approaches*, Wiley, 2006.
5. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `q_omega` | `1.0` | `0.01`, `0.1`, `0.5`, `1`, `5`, `10`, `50` | Process noise std-dev on angular frequency (rad/s / sample). Larger → faster adaptation to frequency changes but noisier output. |
| `r` | `0.01` | `0.0001`, `0.001`, `0.01`, `0.1`, `1` | Measurement noise variance (V²). Should reflect the expected noise power on the voltage signal. |

## 📈 Simulation

![EKF_Freq on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/EKF_Freq.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 1.16 Hz | 33.3 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 1.17 Hz | 33.3 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 1.47 Hz | 33.3 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 1.20 Hz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 1.15 Hz | 99.3 % |
| `G1_E2_Gaussian_Noise` | 1.15 Hz | 98.3 % |
| `G2_E6_Freq_Step_60_to_59p5` | 1.16 Hz | 98.3 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 1.17 Hz | 99.3 % |
| `G3_E12_Phase_Jump` | 1.28 Hz | 98.3 % |
| `G3_E14_Noise_Harmonics` | 1.25 Hz | 98.3 % |
| `IBR_Nightmare` | 1.30 Hz | 99.3 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("EKF_Freq").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method EKF_Freq --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-ekf_freq
```

---

⬅️ [LKF](Estimator-LKF) · [All estimators](Estimators) · [UKF](Estimator-UKF) ➡️
