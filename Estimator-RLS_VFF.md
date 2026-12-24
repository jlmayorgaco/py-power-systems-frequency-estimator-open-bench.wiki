[🏠 Home](Home) › [Estimators](Estimators) › ⏱️ Time-domain and recursive methods › **RLS_VFF**

# RLS with Variable Forgetting Factor

![registry id: RLS_VFF](https://img.shields.io/badge/registry%20id-RLS__VFF-1F3B64) ![family: Recursive](https://img.shields.io/badge/family-Recursive-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 1000 samples · 100.0 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-1000%20samples%20%C2%B7%20100.0%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `RLSVFFEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f3_recursive/rls_vff.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f3_recursive/rls_vff.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "lambda_min": 0.9, "sigma_ref": 0.1, "win_smooth": 20, "decim": 50}` |

---

> [!WARNING]
> **The forgetting-factor rule is a simple heuristic, and at the defaults it does not speed up tracking.**
> The code maps the instantaneous normalised prediction error to $`\lambda`$ through a fixed exponential; it is
> not the variable-forgetting-factor algorithm of the papers cited in its docstring. In the checks run for this
> page $`\lambda`$ stayed between about 0.97 and 1.00 during a 0.5 Hz step (never near `lambda_min` = 0.90), and
> the step response was no faster than fixed-$`\lambda`$ `RLS`. The class also keeps the zero-padded start-up and
> the reduced covariance update that `RLS` offers stricter alternatives for.

## 💡 Idea

Fixed-$`\lambda`$ RLS has to trade noise averaging (large $`\lambda`$) against tracking speed (small
$`\lambda`$). A variable forgetting factor tries to get both: keep $`\lambda`$ close to 1 while the model
predicts the signal well, and lower it when the prediction error grows, so that old data are discarded quickly
after a change. The underlying estimator is the same AR(2) fit used by `RLS`.

## 📐 Signal model

A sinusoid sampled with period $`T_e`$ satisfies

```math
y[m] = a_1\,y[m-1] + a_2\,y[m-2], \qquad a_1 = 2\cos(\omega T_e),\quad a_2 = -1
```

and the frequency follows from

```math
f = \frac{1}{2\pi T_e}\arccos\!\left(\frac{a_1}{2}\right)
```

The estimator runs on the decimated sequence $`y[m] = v[mD + D - 1]`$, $`T_e = D/f_s`$. With the default
$`D = 50`$ the effective rate is 200 Hz and $`\omega_0 T_e = 0.6\pi`$, near the point where the arccosine is
least sensitive to errors in $`a_1`$. A frequency change $`\Delta f`$ changes $`a_1`$ by
$`-4\pi T_e \sin(\omega T_e)\,\Delta f`$, about 0.03 for a 0.5 Hz step: this is the size of the prediction error
the adaptation rule has to detect.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> DEC["Keep every<br/>D-th sample"]
    DEC --> NORM["Normalise by ‖φ‖"]
    NORM --> ERR["Innovation e"]
    ERR --> LAM["λ = λmin + (1−λmin)·exp(−|e|/σref)"]
    LAM --> RLS["RLS update<br/>θ = [a1, a2], P"]
    ERR --> RLS
    RLS --> AC["f = acos(a1/2) / (2π Te)"]
    AC --> CL["Clamp to [40, 80] Hz"]
    CL --> MA["Moving average<br/>win_smooth"]
```

**Textbook variable-forgetting RLS.** Published schemes (Fortescue et al.; Paleologu et al.) derive
$`\lambda[m]`$ from running statistics, e.g. by keeping the information content of the estimator constant or by
comparing smoothed powers of the a-priori error and of the noise.

**As implemented**, every $`D`$-th input sample:

1. $`\varphi = [y[m-1],\ y[m-2]]^{\mathsf T}`$; normalise with $`s = \lVert\varphi\rVert_2 + 10^{-12}`$:
   $`u = \varphi/s`$, $`d = y[m]/s`$.
2. Innovation $`e = d - u^{\mathsf T}\theta`$.
3. Forgetting factor from the single current innovation, clipped to $`[\lambda_{\min}, 1]`$:

```math
\lambda[m] = \lambda_{\min} + (1-\lambda_{\min})\,\exp\!\left(-\frac{|e[m]|}{\sigma_{\mathrm{ref}}}\right)
```

4. Gain and parameters: $`K = Pu/(\lambda[m] + u^{\mathsf T}Pu)`$, $`\theta \leftarrow \theta + Ke`$.
5. Covariance, with $`A = I - Ku^{\mathsf T}`$, followed by symmetrisation:

```math
P \leftarrow \frac{A P A^{\mathsf T}}{\lambda[m]}
```

6. Store $`y[m]`$; clip $`\hat a_1`$ to ±1.9999; $`f = \arccos(\hat a_1/2)/(2\pi T_e)`$; clamp to [40, 80] Hz.
7. Append to a buffer of length `win_smooth`; once it is full, the output is the buffer mean.

**Differences from the textbook.** (i) $`\lambda`$ depends on one unsmoothed innovation, so noise lowers it as
readily as a real change does. (ii) Because of the normalisation, $`e`$ is relative to $`\lVert\varphi\rVert`$
and is inflated when both lagged samples are small. (iii) The covariance line is labelled "Joseph form" in the
source but lacks the $`+KK^{\mathsf T}`$ term; it equals the standard RLS covariance minus $`KK^{\mathsf T}`$
(same as the `legacy-v1` policy of `RLS`). (iv) When $`e \to 0`$, $`\lambda \to 1`$ and $`P`$ keeps shrinking, so
on a clean stationary signal the gain decays towards zero.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f3_recursive/rls_vff.py`, class `RLSVFFEstimator` (registry name
`RLS_VFF`). A separate class in `vff_rls.py` (registry name `VFF_RLS`) is a different implementation and is not
described here.

**State variables**

| Variable | Meaning | Initial value |
|---|---|---|
| `_theta` | $`[\hat a_1, \hat a_2]`$ | $`[2\cos(\omega_0 T_e),\ -1]`$ |
| `_P` | 2×2 covariance | $`100\,I`$ |
| `_y_sr` | last three decimated samples | zeros (always padded) |
| `_decim_cnt` | decimation counter | 0 |
| `_f_buf`, `_last_f` | smoothing buffer and held output | empty, 60 Hz |

$`\lambda`$ is recomputed at every update and is not stored.

**Validity rule.** `valid` is true once the smoothing buffer holds `win_smooth` values; the clamped frequency is
not range-checked afterwards. Structural latency is `win_smooth × decim` = 1000 samples at the defaults (first
valid output at 99.9 ms), which is the buffer warm-up and not the response time. Unlike `RLS`, there are no
`startup_policy` or `covariance_policy` options and no finiteness checks on the input.

**Tuning parameters**

- `lambda_min` (default 0.90): lower bound of $`\lambda`$, reached only when $`|e| \gg \sigma_{\mathrm{ref}}`$.
  It limits how short the memory may become during a large transient (10 decimated samples at 0.90).
- `sigma_ref` (default 0.10): error scale, in normalised units, at which $`\lambda`$ has dropped by 63 % of the way
  to `lambda_min`. It should be comparable to the steady-state normalised prediction error; smaller values make
  the rule more reactive to both changes and noise.
- `win_smooth` (default 20): length of the output moving average in decimated samples (100 ms).
- `decim` ($`D`$, default 50): decimation factor; sets $`T_e`$. No anti-alias filter precedes it, so content above
  $`f_s/(2D)`$ = 100 Hz aliases into the fit.

> [!NOTE]
> **Default-configuration behaviour (verified by experiment, single trials, fs = 10 kHz).**
>
> - *Adaptation barely engages.* For a 60 → 59.5 Hz step the normalised innovation is of order 0.03, well below
>   `sigma_ref` = 0.10. The observed $`\lambda`$ in the 0.2 s after the step had a median of 0.982–0.984 and a
>   minimum of 0.973 (clean and 40 dB SNR). Before the step it was 1.000 on a clean signal and 0.995 at 40 dB.
> - *Step response.* Clean step: error 0.46 Hz after 0.2 s, 0.32 Hz after 0.6 s, 0.13 Hz after 1.6 s and 0.07 Hz
>   after 2.6 s. Tail RMSE (0.3–0.6 s after the step) was 0.376 Hz clean and 0.293 Hz at 40 dB SNR, against 0.345
>   and 0.298 Hz for fixed-$`\lambda`$ `RLS`. This is the ≈ 0.3 Hz residual of the demo figure. On the clean signal
>   $`\lambda = 1`$ before the step lets $`P`$ shrink (diagonal ≈ 0.001–0.003 against 0.010 for `RLS`), which is
>   why the clean response is slower than the noisy one.
> - *Start-phase dependence.* The zero-padded start-up gives the same phase-dependent initial error as default
>   `RLS` (RMSE 0.5–20 Hz over 0.1–0.4 s on a clean 60 Hz tone, depending on initial phase). Here the large
>   innovations do lower $`\lambda`$, and the error fell to 0.24–0.96 Hz over 0.7–1.0 s, where default `RLS` was
>   still at 0.3–20 Hz. This is the one situation in these tests where the variable factor helped.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Same small cost as `RLS`: one 2×2 update every `decim` samples | $`\lambda`$ rule is ad hoc and driven by a single noisy innovation |
| Recovers from large errors (e.g. a bad start-up) faster than fixed-$`\lambda`$ `RLS` | For a 0.5 Hz step at defaults, tracking is no faster than `RLS` (≈ 0.3 Hz residual 0.3–0.6 s after the step) |
| Exact on a clean stationary tone once converged | On clean signals $`\lambda \to 1`$ and the gain decays, slowing the next response |
| Two parameters expose the noise/tracking trade-off explicitly | Zero-padded start-up and reduced covariance update, with no stricter policy available |
| Decimation keeps the arccosine well conditioned at 60 Hz | No anti-alias filter; output clamped to [40, 80] Hz and still flagged valid when saturated |

## 📚 References

1. **(Primary, for the variable-forgetting concept)** T. R. Fortescue, L. S. Kershenbaum, B. E. Ydstie, "Implementation of self-tuning regulators with variable forgetting factors," Automatica, vol. 17, no. 6, 1981.
2. C. Paleologu, J. Benesty, S. Ciochină, "A robust variable forgetting factor recursive least-squares algorithm for system identification," IEEE Signal Processing Letters, vol. 15, 2008 (cited in the source; the code does not implement this algorithm).
3. S. Haykin, *Adaptive Filter Theory*, Prentice Hall.
4. P. K. Dash, A. K. Pradhan, G. Panda, "Frequency estimation of distorted power system signals using extended complex Kalman filter," IEEE Trans. Power Delivery, vol. 14, no. 3, 1999.
5. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

The source docstring also lists Leung & So (2005) and Karimi-Ghartemani, Iravani & Bhatt (2004); these were not
confirmed and are not relied on here.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `lambda_min` | `0.9` | `0.8`, `0.85`, `0.9`, `0.95`, `0.99` | Minimum forgetting factor applied during large prediction errors (transients). |
| `sigma_ref` | `0.1` | range `[0.01, 1.0, 6]` | Reference innovation standard deviation (normalised). Set to expected steady-state RMS prediction error. |
| `win_smooth` | `20` | `5`, `10`, `20`, `50` | MA post-filter length for frequency smoothing. |
| `decim` | `50` | `10`, `20`, `50`, `100` | Decimation factor before RLS update. |

## 📈 Simulation

![RLS_VFF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/RLS_VFF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 293.4 mHz | 99.9 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 751.4 mHz | 99.9 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 181.9 mHz | 99.9 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 315.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 183.7 mHz | 98.0 % |
| `G1_E2_Gaussian_Noise` | 314.5 mHz | 95.0 % |
| `G2_E6_Freq_Step_60_to_59p5` | 242.0 mHz | 95.0 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 315.6 mHz | 98.0 % |
| `G3_E12_Phase_Jump` | 249.2 mHz | 95.0 % |
| `G3_E14_Noise_Harmonics` | 190.2 mHz | 95.0 % |
| `IBR_Nightmare` | 260.0 mHz | 98.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("RLS_VFF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method RLS_VFF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-rls_vff
```

---

⬅️ [RLS](Estimator-RLS) · [All estimators](Estimators) · [WLS](Estimator-WLS) ➡️
