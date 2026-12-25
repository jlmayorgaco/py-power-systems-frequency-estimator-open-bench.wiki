[🏠 Home](Home) › [Estimators](Estimators) › ⏱️ Time-domain and recursive methods › **RLS**

# Recursive Least Squares

![registry id: RLS](https://img.shields.io/badge/registry%20id-RLS-1F3B64) ![family: Recursive](https://img.shields.io/badge/family-Recursive-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 1000 samples · 100.0 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-1000%20samples%20%C2%B7%20100.0%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `RLSEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f3_recursive/rls.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f3_recursive/rls.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "lam": 0.99, "win_smooth": 20, "decim": 50}` |

---

> [!WARNING]
> **Default start-up and convergence are weak.** With the default policies (`startup_policy = "padded-v1"`,
> `covariance_policy = "legacy-v1"`) the first fit uses a zero-padded lag, which makes the initial estimate depend
> on the phase of the signal at the first processed sample: on a clean 60 Hz tone the output stayed pinned at the
> 80 Hz clamp for more than a second for some start phases while `valid` was true. After a frequency change the
> estimate converges with a time constant of about 1 s, far longer than the 1000-sample structural latency
> suggests. Both effects are verified by experiment and detailed under Implementation.

> [!TIP]
> **Update, December 2026.** **Tail errors.** In a paired study on new records ([#280](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/280)) the default `RLS` has a higher 99th-percentile error than the frozen `rls` control in 56 of 60 blocks in three strata. After a frequency step the size of the excursion is set mainly by the phase of the wave at the event and by the covariance accumulated before it, not by the noise draw: the same record gives 5.5 to 3,100 Hz at different phases (post hoc).

## 💡 Idea

A sampled sinusoid obeys a two-term linear recurrence whose first coefficient depends only on its frequency.
Recursive least squares (RLS) with exponential forgetting fits that coefficient sample by sample, and the
frequency is recovered from it with an arccosine. No amplitude or phase needs to be estimated.

## 📐 Signal model

For $`y[m] = A\sin(\omega m T_e + \varphi)`$ sampled with period $`T_e`$:

```math
y[m] = a_1\,y[m-1] + a_2\,y[m-2], \qquad a_1 = 2\cos(\omega T_e),\quad a_2 = -1
```

so that

```math
f = \frac{1}{2\pi T_e}\arccos\!\left(\frac{a_1}{2}\right)
```

The sensitivity $`|\partial f/\partial a_1| = 1/(4\pi T_e \sin\omega T_e)`$ is smallest when
$`\omega T_e \approx \pi/2`$. For that reason the estimator works on a decimated sequence
$`y[m] = v[mD + D - 1]`$ with $`T_e = D/f_s`$. The default $`D = 50`$ gives an effective rate of 200 Hz and
$`\omega_0 T_e = 0.6\pi`$ (108°), close to the optimum. The model is exact only for a noise-free single
sinusoid; noise enters the regressors as well as the observation, and the textbook value $`a_2 = -1`$ is
estimated rather than imposed.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> DEC["Keep every<br/>D-th sample"]
    DEC --> NORM["Normalise by<br/>‖φ‖"]
    NORM --> RLS["RLS update<br/>θ = [a1, a2], P"]
    RLS --> AC["f = acos(a1/2) / (2π Te)"]
    AC --> CL["Clamp to<br/>[40, 80] Hz"]
    CL --> MA["Moving average<br/>win_smooth"]
    MA --> OUT["f̂ (held between<br/>decimated updates)"]
```

**Textbook RLS** (Haykin) with regressor $`\varphi[m] = [y[m-1],\ y[m-2]]^{\mathsf T}`$ and forgetting factor
$`\lambda`$:

```math
K = \frac{P\varphi}{\lambda + \varphi^{\mathsf T}P\varphi}, \qquad
\theta \leftarrow \theta + K\,(y[m] - \varphi^{\mathsf T}\theta), \qquad
P \leftarrow \frac{1}{\lambda}\,(I - K\varphi^{\mathsf T})\,P
```

**As implemented**, every $`D`$-th input sample:

1. Form $`\varphi`$ from the two previously stored decimated samples (the current sample is not included).
2. Normalise: $`s = \lVert\varphi\rVert_2 + 10^{-12}`$, $`u = \varphi/s`$, $`d = y[m]/s`$.
3. Innovation $`e = d - u^{\mathsf T}\theta`$, gain $`K = Pu/(\lambda + u^{\mathsf T}Pu)`$, update
   $`\theta \leftarrow \theta + Ke`$.
4. Covariance, with $`A = I - Ku^{\mathsf T}`$:

```math
P \leftarrow \frac{A P A^{\mathsf T}}{\lambda} \quad (\texttt{legacy-v1}, \text{default}), \qquad
P \leftarrow \frac{A P A^{\mathsf T}}{\lambda} + KK^{\mathsf T} \quad (\texttt{joseph-v1})
```

   followed by symmetrisation. Since $`APA^{\mathsf T} = AP - \lambda KK^{\mathsf T}`$, the `joseph-v1` form is
   algebraically the textbook update, and `legacy-v1` equals the textbook covariance **minus** $`KK^{\mathsf T}`$.
5. Store $`y[m]`$; clip $`\hat a_1`$ to ±1.9999; compute $`f = \arccos(\hat a_1/2)/(2\pi T_e)`$; clamp $`f`$ to
   [40, 80] Hz.
6. Append $`f`$ to a buffer of length `win_smooth`; once the buffer is full the output is its mean.

Two differences from the textbook deserve attention. The normalisation by $`\lVert\varphi\rVert`$ gives every
equation unit regressor norm, i.e. it is a weighted least-squares fit that up-weights instants where both lagged
samples are small. And the default covariance is smaller than the textbook one, so the gain is lower than
$`\lambda`$ alone implies.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f3_recursive/rls.py`, class `RLSEstimator` (registry name `RLS`).

**State variables**

| Variable | Meaning | Initial value |
|---|---|---|
| `_theta` | $`[\hat a_1, \hat a_2]`$ | $`[2\cos(\omega_0 T_e),\ -1]`$ |
| `_P` | 2×2 covariance | $`100\,I`$ |
| `_y_sr` | last three decimated samples | zeros (`padded-v1`) or empty (`measured-v1`) |
| `_decim_cnt` | decimation counter | 0 |
| `_f_buf`, `_last_f` | smoothing buffer and held output | empty, 60 Hz |

**Validity rule.** `valid` is true once the smoothing buffer holds `win_smooth` values. There is no range check
at this stage because the per-update frequency is already clamped to [40, 80] Hz; a saturated estimate is
therefore reported as valid. Structural latency is `(win_smooth + startup_lags) × decim` = 20 × 50 = 1000 samples
at the defaults (first valid output at 99.9 ms). This is the warm-up of the smoothing buffer, not the response
time of the filter.

**Tuning parameters**

- `lam` ($`\lambda`$, default 0.99): forgetting factor. Nominal memory is $`1/(1-\lambda)`$ = 100 decimated
  samples (0.5 s); with the default covariance the observed memory is about twice that.
- `win_smooth` (default 20): length of the output moving average, in decimated samples (100 ms at defaults).
- `decim` ($`D`$, default 50): decimation factor. It sets $`T_e`$ and thereby the sensitivity of the arccosine.
  There is no anti-alias filter: the effective Nyquist frequency is $`f_s/(2D)`$ = 100 Hz, so harmonics and
  wide-band noise fold into the fitted sequence.

Optional, non-tuned keys: `startup_policy` (`padded-v1` default, or `measured-v1`, which waits for two real lags
before fitting) and `covariance_policy` (`legacy-v1` default, or `joseph-v1`, which also checks positive
definiteness and raises `FloatingPointError` on failure).

> [!NOTE]
> **Default-configuration behaviour (verified by experiment, single trials, fs = 10 kHz).**
>
> - *Slow convergence.* After a clean 60 → 59.5 Hz step the error was 0.44 Hz after 0.2 s, 0.30 Hz after 0.6 s,
>   0.11 Hz after 1.6 s and 0.04 Hz after 2.6 s, i.e. a time constant of about 1 s (200 decimated samples). This is
>   the ≈ 0.3 Hz tail residual in the demo figure, which only looks 0.3–0.6 s past the step. The steady-state
>   covariance diagonal was 0.0102 with `legacy-v1` against 0.0205 with `joseph-v1`: the missing
>   $`KK^{\mathsf T}`$ term halves the gain. With `joseph-v1` the tail RMSE fell from 0.35 to 0.16 Hz; with
>   `lam = 0.98` it was 0.25 Hz.
> - *Start-phase dependence.* With `padded-v1` the second processed sample is fitted against a lag that is zero
>   only by padding, and with $`P = 100\,I`$ that single equation sets $`\hat a_1 \approx y[1]/y[0]`$. On a clean
>   60 Hz tone, RMSE over 0.1–0.4 s ranged from 0.5 Hz to 20 Hz (output clamped at 80 Hz) depending on the initial
>   phase, and recovery took seconds. The error is zero only when the padded lag happens to be true. With
>   `startup_policy = "measured-v1"` the error was zero for all six start phases tested. This is the likely
>   origin of the ≈ 0.2 Hz on the pure 60 Hz row of the coverage matrix (hypothesis: that scenario's start phase
>   was not checked).
> - *Shorter decimation is not a remedy under noise.* `decim = 10` reduced the clean-step tail error to 0.07 Hz
>   but gave 0.5–1.1 Hz RMSE at 40 dB SNR, because $`\omega T_e`$ moves away from $`\pi/2`$.
> - The 0.79 Hz tail RMSE on the −2 Hz/s ramp of the demo figure is consistent with the same lag (not tested
>   separately).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Constant, very small cost: one 2×2 update every `decim` samples | Convergence time constant ≈ 1 s at defaults; 1000-sample latency figure is only the validity warm-up |
| No amplitude or phase estimate needed | Default zero-padded start-up makes the first seconds depend on the initial phase |
| Exact on a clean stationary tone once converged | Default covariance omits $`KK^{\mathsf T}`$, halving the effective gain |
| Decimation places 60 Hz near the best-conditioned point of the arccosine | No anti-alias filter before decimation; harmonics above 100 Hz alias |
| Stricter `measured-v1` / `joseph-v1` policies exist and fix the start-up issue | Output is clamped to [40, 80] Hz and still flagged valid when saturated |

## 📚 References

1. **(Primary)** S. Haykin, *Adaptive Filter Theory*, Prentice Hall (the source cites the 4th ed., 2002, Chapter 9, RLS algorithm).
2. S. M. Kay, *Modern Spectral Estimation: Theory and Application*, Prentice Hall, 1988 (as cited in the source, for AR frequency estimation).
3. P. K. Dash, A. K. Pradhan, G. Panda, "Frequency estimation of distorted power system signals using extended complex Kalman filter," IEEE Trans. Power Delivery, vol. 14, no. 3, 1999.
4. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

The source docstring also lists Proakis & Manolakis (2007) and Sidhu, Sachdev & Wood (1995); these could not be
confirmed as relevant to this estimator and are not relied on here.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `lam` | `0.99` | `0.98`, `0.99`, `0.995`, `0.999` | Forgetting factor λ. Larger → more noise averaging; smaller → faster transient tracking. |
| `win_smooth` | `20` | `5`, `10`, `20`, `50` | MA post-filter length for frequency smoothing. |
| `decim` | `50` | `10`, `20`, `50`, `100` | Decimation factor before RLS update. Effective rate = fs / decim. |

## 📈 Simulation

![RLS on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/RLS.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 298.1 mHz | 99.9 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 789.0 mHz | 99.9 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 81.0 mHz | 99.9 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 371.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 198.0 mHz | 98.0 % |
| `G1_E2_Gaussian_Noise` | 371.6 mHz | 95.0 % |
| `G2_E6_Freq_Step_60_to_59p5` | 242.1 mHz | 95.0 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 333.2 mHz | 98.0 % |
| `G3_E12_Phase_Jump` | 284.6 mHz | 95.0 % |
| `G3_E14_Noise_Harmonics` | 206.5 mHz | 95.0 % |
| `IBR_Nightmare` | 265.9 mHz | 98.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("RLS").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method RLS --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-rls
```

---

⬅️ [RDFT](Estimator-RDFT) · [All estimators](Estimators) · [RLS_VFF](Estimator-RLS_VFF) ➡️
