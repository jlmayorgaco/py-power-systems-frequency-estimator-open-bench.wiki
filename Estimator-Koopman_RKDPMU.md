[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **Koopman_RKDPMU**

# Koopman / DMD Estimator (RK-DPMU)

![registry id: Koopman_RKDPMU](https://img.shields.io/badge/registry%20id-Koopman__RKDPMU-1F3B64) ![family: Data-Driven](https://img.shields.io/badge/family-Data--Driven-245780) ![complexity: O(N r² + r³)](https://img.shields.io/badge/complexity-O%28N%20r%C2%B2%20%2B%20r%C2%B3%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `KoopmanRKDPMUEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/koopman_rkdpmu.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/koopman_rkdpmu.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "rank": 8, "kernel": "rbf", "gamma": 0.1, "hop_size": 128}` |

---

> [!WARNING]
> Despite the family label "Data-Driven", **nothing is trained and no weights are stored**: the
> operator is refitted from the last 512 voltage samples at every block. The source describes it as
> "a local implementation for this benchmark" and cites no publication; the acronym `RKDPMU` is not
> expanded anywhere in the code, and the code contains no robust-statistics or recursive step.
> It is an extended DMD with ten fixed Gaussian observables, not a kernel (Gram-matrix) method.
> At the default rank it is accurate on a clean tone only: about 0.15 Hz RMSE with measurement noise
> and 0.7–1.1 Hz with harmonics.

## 💡 Idea

A sinusoid is the output of a linear oscillator, and a linear system's eigenvalues give its
frequency directly. Dynamic mode decomposition (DMD) fits, by least squares, the linear map that
advances a set of measured snapshots by one sample, and reads oscillation frequencies from the
angles of that map's eigenvalues. The Koopman view extends this to nonlinear observables of the
state ("extended DMD"): the map is fitted in a lifted feature space. Here the state is a
two-sample delay embedding of the voltage and the features are Gaussian bumps.

## 📐 Signal model

Within one window the normalised voltage is embedded with a delay of $`d = \mathrm{round}(f_s/240)`$
samples (42 at 10 kHz, a quarter of a 60 Hz cycle), so a nominal tone traces a near-circle:

```math
\mathbf z[n] = \big(x[n],\, y[n]\big) = \big(\tilde v[n],\ \tilde v[n-d]\big), \qquad
\tilde v = \frac{v - \operatorname{mean}(v)}{\operatorname{std}(v)}
```

The lifted state stacks the two coordinates and $`K-2`$ radial basis functions:

```math
\boldsymbol\psi(\mathbf z) = \Big[\, x,\ y,\ e^{-\gamma \lVert \mathbf z - \mathbf c_1 \rVert^2},\ \dots,\ e^{-\gamma \lVert \mathbf z - \mathbf c_{K-2} \rVert^2} \Big]^{T}
```

and the model assumed is a linear one-sample advance in that space:

```math
\boldsymbol\psi(\mathbf z[n+1]) \approx \mathbf K\, \boldsymbol\psi(\mathbf z[n]), \qquad
\lambda_i = \operatorname{eig}(\mathbf K), \qquad f_i = \frac{f_s}{2\pi}\arg\lambda_i
```

## ⚙️ Algorithm

Every `hop_size` samples, once the buffer holds $`N`$ samples:

1. **Normalise** the window to zero mean and unit standard deviation (no estimate if the standard
   deviation is below $`10^{-12}`$).
2. **Embed** with delay $`d`$: $`N-d`$ points $`\mathbf z[n]`$.
3. **Lift.** Eight fixed centres at $`(\pm1,0)`$, $`(0,\pm1)`$, $`(\pm1,\pm1)`$. Only if `rank` > 10,
   `rank` − 10 further centres are added on a circle of radius 2. The dictionary size is therefore
   $`K = \max(10, \texttt{rank})`$.
4. **Snapshot pair.** $`\boldsymbol\Psi_0`$ = all columns but the last, $`\boldsymbol\Psi_1`$ = all
   but the first ($`10 \times 469`$ at the defaults).
5. **Rank-truncated DMD.** With $`\boldsymbol\Psi_0 = \mathbf U \mathbf S \mathbf V^{T}`$ and
   $`r = \min(\texttt{rank}, \#\{s_i > 10^{-9} s_1\})`$ (no estimate if $`r < 2`$):

   ```math
   \tilde{\mathbf K} = \mathbf U_r^{T}\, \boldsymbol\Psi_1\, \mathbf V_r\, \mathbf S_r^{-1} \in \mathbb R^{r \times r}
   ```

6. **Mode selection.** Compute $`f_i`$ for all $`r`$ eigenvalues; among those with
   $`40 \le f_i \le 80`$ Hz return the one whose modulus is closest to one:

   ```math
   \hat f = f_{i^\star}, \qquad i^\star = \arg\min_{i:\ 40 \le f_i \le 80} \big|\, |\lambda_i| - 1 \,\big|
   ```

   If no eigenvalue falls in the band there is no estimate for this block.

```mermaid
flowchart LR
  A["v[n]"] --> B["Window N = 512<br/>every 128 samples"]
  B --> C["Zero mean, unit std"]
  C --> D["Delay embedding<br/>(v[n], v[n−d])"]
  D --> E["Lift: x, y, 8 Gaussian RBFs"]
  E --> F["SVD, truncate to rank r"]
  F --> G["Reduced operator<br/>eigenvalues"]
  G --> H["In-band mode with<br/>|λ| closest to 1"]
  H --> I["f̂[n], held"]
```

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/koopman_rkdpmu.py`,
class `KoopmanRKDPMUEstimator` (derives directly from `BaseEstimator`).

- **State:** a FIFO of the last $`N`$ samples, a sample counter and the held block estimate.
- **Latency and update rate:** strictly causal. First estimate at sample index $`N-1`$ (51.1 ms at
  the defaults), then one new value every `hop_size` = 128 samples (12.8 ms), held in between.
- **Validity:** `valid` is true while the most recent block produced an in-band mode. A failed
  block returns $`f_0`$ with `valid = False` until the next block. A non-finite voltage triggers a
  full `reset()`. The timestamp is not used.
- **Configuration checks:** $`160 < f_s \le 10^6`$, $`N > d + 2\cdot\texttt{rank}`$,
  $`2 \le \texttt{rank} \le 32`$, $`0 < \gamma \le 10`$; `kernel` must be `"rbf"` (no other option exists).
- **Tuning parameters:**
  - `window_size` ($`N`$): samples used for each fit; sets latency and noise averaging.
  - `rank`: truncation rank $`r`$ of the SVD and, above 10, also the dictionary size. It bounds the
    number of oscillatory modes the model can hold: $`r = 8`$ leaves room for a constant and about
    three conjugate pairs.
  - `gamma` ($`\gamma`$): Gaussian width in normalised units. At 0.1 the bumps are much wider than
    the trajectory, so the features are smooth and nearly collinear (on a clean tone the singular
    values fall to $`2\cdot10^{-2}`$ by the fourth and $`6\cdot10^{-5}`$ by the eighth).

> [!NOTE]
> **Default-configuration behaviour (verified by experiment).** Tail RMSE over the last 0.3 s of
> 1 s, 60 Hz signals at 10 kHz, default configuration unless stated:
>
> | Signal | RMSE |
> |---|---|
> | clean tone | < 10⁻⁴ Hz |
> | tone + noise, 40 dB / 30 dB SNR | 0.08 / 0.16 Hz |
> | 5 % 3rd + 3 % 5th, no noise | 0.30 Hz |
> | 5 % 3rd only, no noise | 1.63 Hz |
> | 5 % 3rd + 3 % 5th, 30 dB SNR (demo) | 0.74 Hz |
> | demo signal, `rank` 4 / 8 / 16 / 32 | 0.46 / 0.74 / 0.18 / 0.12 Hz |
> | demo signal, `gamma` 0.01 / 0.5 / 1.0 | 0.39 / 0.34 / 0.38 Hz |
> | demo signal, `window_size` 256 / 1024 | 0.88 / 0.62 Hz |
>
> Printing the eigenvalues of one window shows the mechanism. On a clean tone the rank-8 model
> holds exactly the lines the Gaussian observables generate along a closed orbit: 0, 60.000,
> 120.01 and 180.01 Hz. With the distorted (noise-free) waveform the same model returns 0, 59.89,
> 121.0 and 232.7 Hz: the nonlinear observables of a non-sinusoidal orbit contain more harmonic
> lines than three conjugate pairs can represent, and the least-squares operator spreads the
> misfit over all eigenvalues, including the fundamental. Only one eigenvalue falls in 40–80 Hz in
> these windows, so the selection rule is not the cause; the model capacity is. Raising `rank`
> to 16 or 32 (which also enlarges the dictionary) reduces the noise-free error to 0.027 and
> 0.0007 Hz. The remaining noise sensitivity is a property of fitting an unregularised operator to
> nearly collinear features. The same mechanism explains the coverage-matrix rows for
> noise + harmonics (1.09 Hz) and `IBR_Nightmare` (0.93 Hz).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| No training data, no stored weights, no optional dependency | Biased by harmonics at the default rank (0.7–1.1 Hz RMSE) |
| Near-exact on a clean tone (coverage matrix: ≈ 7·10⁻⁶ Hz) | Noise-sensitive: 0.15 Hz RMSE on the Gaussian-noise scenario, about 20× the subspace methods |
| Grid-free frequency read-out | Default `rank` 8 is smaller than the 10-observable dictionary; rank ≤ 10 never changes the dictionary |
| Window normalisation makes it amplitude- and offset-invariant | One SVD of a $`K \times (N-d)`$ matrix per block; output updates only every 12.8 ms |
| Strictly causal with an explicit validity flag | Fixed centres assume a near-circular orbit; no regularisation, no noise model |
| | Whole-window estimate: lag on ramps; no amplitude, phase or RoCoF output |

## 📚 References

The source file cites no reference. The items below are background for the technique, not the
origin of this particular implementation.

1. **Primary (background):** P. J. Schmid, "Dynamic mode decomposition of numerical and
   experimental data," Journal of Fluid Mechanics, vol. 656, 2010.
2. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency
   Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE,
   doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `256`, `512`, `1024` | Snapshot window length for EDMD (samples). |
| `rank` | `8` | `4`, `8`, `16`, `32` | Truncation rank r for the Koopman operator. |
| `gamma` | `0.1` | range `[0.01, 1.0, 6]` | RBF kernel bandwidth gamma. |

## 📈 Simulation

![Koopman_RKDPMU on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/Koopman_RKDPMU.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 61.2 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 95.8 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 741.9 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 161.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 146.6 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 56.6 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 12.5 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 338.9 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 1.09 Hz | 97.4 % |
| `IBR_Nightmare` | 932.7 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("Koopman_RKDPMU").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method Koopman_RKDPMU --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-koopman_rkdpmu
```

---

⬅️ [EchoState_Reservoir](Estimator-EchoState_Reservoir) · [All estimators](Estimators) · [PI_GRU](Estimator-PI_GRU) ➡️
