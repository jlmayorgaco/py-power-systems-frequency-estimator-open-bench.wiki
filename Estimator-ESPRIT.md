[🏠 Home](Home) › [Estimators](Estimators) › 🧮 Parametric (subspace) methods › **ESPRIT**

# ESPRIT

![registry id: ESPRIT](https://img.shields.io/badge/registry%20id-ESPRIT-1F3B64) ![family: Parametric](https://img.shields.io/badge/family-Parametric-227357) ![complexity: O(N·M² + M³)](https://img.shields.io/badge/complexity-O%28N%C2%B7M%C2%B2%20%2B%20M%C2%B3%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `ESPRITEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f5_parametric/esprit.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f5_parametric/esprit.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 32, "model_order": 2}` |

---

> [!WARNING]
> At the default `model_order: 2` the signal subspace holds exactly **one real sinusoid** and the
> window mean is not removed. Anything else of significant energy (a DC offset, a strong harmonic)
> competes for those two dimensions. Verified by experiment: with a 0.5 pu DC offset the default
> configuration produces no valid output at all; `model_order: 3` or `4` restores normal operation.

## 💡 Idea

ESPRIT (Estimation of Signal Parameters via Rotational Invariance Techniques) uses the fact that a
sum of complex exponentials, observed through two identical sub-arrays shifted by one element,
differs only by a rotation whose eigenvalues are the exponentials themselves. The frequencies come
out of a small eigenvalue problem; no spectrum is scanned and no grid limits the resolution.

## 📐 Signal model

The window is assumed to contain $`p`$ complex exponentials (a real sinusoid is a conjugate pair):

```math
v[n] = \sum_{k=1}^{p} c_k\, z_k^{\,n} + w[n], \qquad z_k = e^{\,j\omega_k T_s}
```

Length-$`M`$ snapshots of such a signal lie in the column space of a Vandermonde matrix
$`\mathbf A`$. Removing its last row ($`\mathbf A_1`$) or its first row ($`\mathbf A_2`$) gives the
shift-invariance relation

```math
\mathbf A_2 = \mathbf A_1\, \boldsymbol\Phi, \qquad \boldsymbol\Phi = \operatorname{diag}(z_1, \dots, z_p)
```

The signal subspace $`\mathbf U_s`$ spans the same space as $`\mathbf A`$, so
$`\mathbf U_{s,2} = \mathbf U_{s,1}\boldsymbol\Psi`$ with $`\boldsymbol\Psi`$ similar to
$`\boldsymbol\Phi`$. In the implementation the snapshot entries are $`d`$ samples apart
($`d = 10`$ at the defaults), so the rotation is by $`z_k = e^{\,j\omega_k d T_s}`$.

## ⚙️ Algorithm

For every completed frame of $`N`$ samples (scaled by its peak absolute value):

1. **Snapshots.** One row per start index $`m`$:
   $`\mathbf s_m = [\,v[m], v[m+d], \dots, v[m+(M-1)d]\,]`$ with $`M = 16`$, giving a
   $`362 \times 16`$ matrix $`\mathbf S`$ at the defaults.
2. **Covariance.** $`\mathbf R = \mathbf S^{T}\mathbf S`$ (real, symmetric, unnormalised).
3. **Signal subspace.** Keep the $`r`$ = `model_order` dominant eigenvectors of $`\mathbf R`$,
   dropping any whose eigenvalue is below $`10^{-4}`$ of the largest. Fewer than two left → frame rejected.
4. **Rotation.** Least-squares solution of the shift equation (ordinary LS, not total LS):

   ```math
   \boldsymbol\Psi = \arg\min_{\boldsymbol\Psi} \big\lVert \mathbf U_{s}[0{:}M{-}1]\,\boldsymbol\Psi - \mathbf U_{s}[1{:}M] \big\rVert_F
   ```

   The frame is rejected if this system is rank deficient (relative tolerance $`10^{-9}`$).
5. **Poles and frequencies.** $`z_k = \operatorname{eig}(\boldsymbol\Psi)`$ and

   ```math
   f_k = \frac{f_s}{2\pi d}\,\arg z_k, \qquad |f_k| < \frac{f_s}{2d} = 500\ \text{Hz at the defaults}
   ```

   The pole radius is not used.
6. **Fundamental selection.** Among candidates inside 40–80 Hz, keep the one with the largest
   full-rate correlation energy, provided it exceeds the floor

   ```math
   \Big|\sum_{n=0}^{N-1} v[n]\, e^{\,j 2\pi f_k n / f_s}\Big|^2 \;>\; 0.05\, N \sum_{n=0}^{N-1} v[n]^2
   ```

   A clean sinusoid gives about ten times the floor. No passing candidate → no estimate.

```mermaid
flowchart LR
  A["v[n]"] --> B["Causal window<br/>N samples, hop H"]
  B --> C["Lag-d snapshots<br/>M = 16"]
  C --> D["R = SᵀS<br/>eigendecomposition"]
  D --> E["Signal subspace<br/>rank = model_order"]
  E --> F["Shift equation<br/>least squares → Ψ"]
  F --> G["eig(Ψ) → pole angles → Hz"]
  G --> H["Band + energy test → f̂[n], held"]
```

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f5_parametric/esprit.py`, class `ESPRITEstimator`,
built on `SubspaceEstimator` / `ModeEstimator` (`f5_parametric/_modes.py`) and
`CausalWindowEstimator` (`monophasic/_causal_window.py`).

- **State:** a FIFO of the last $`N`$ samples, a countdown to the next solve, and the held
  (frequency, valid) pair. The covariance and subspace are recomputed from scratch at every solve.
- **Snapshot geometry:** $`M = 16`$ fixed; $`d = \max(1, \min(\lfloor f_s/1000 \rfloor, \lfloor N/(2M) \rfloor))`$;
  aperture $`(M-1)d = 150`$ samples (15 ms, about 0.9 cycle at 60 Hz).
- **Windowing and latency:** rectangular, strictly causal. First solve at sample index $`N-1`$
  (51.1 ms at the defaults), then every `hop_size` = 32 samples, held in between. The estimate
  describes the whole window: on a ramp it lags by about half a window (≈ 0.054 Hz at −2 Hz/s in the demo).
- **Validity:** true only if the latest solve returned an in-band pole that passed the energy
  test. A failed solve sets the output to $`f_0`$ with `valid = False` until the next solve. A
  non-finite voltage or timestamp clears the buffer and a full new window is required.
- **Tuning parameters:**
  - `window_size` ($`N`$): number of snapshots averaged in $`\mathbf R`$; larger lowers variance,
    raises latency and ramp lag.
  - `model_order` (accepted 2–8, tuning grid 2–4): number of **complex** poles, i.e. the
    signal-subspace dimension. 2 = one real sinusoid; 4 = two real sinusoids; an odd value leaves
    one real pole, which is what a DC offset needs. Note the convention differs from `MUSIC`,
    where `model_order` counts real sinusoids.

> [!NOTE]
> **Default-configuration behaviour.** The demo figures are unremarkable (tail RMSE 0.004 Hz step,
> 0.047 Hz harmonics), but the two-dimensional default subspace is fragile. Verified by experiment
> (1 s signals, 10 kHz, 60 Hz tone, RMSE over the last 0.3 s):
>
> | Signal | order 2 | order 3 | order 4 |
> |---|---|---|---|
> | 5 % 3rd + 3 % 5th, 30 dB SNR (demo) | 0.047 Hz | – | 0.021 Hz |
> | DC offset 0.02 pu | 0.016 Hz | 0.006 Hz | 0.006 Hz |
> | DC offset 0.1 pu | 0.083 Hz | 0.004 Hz | 0.004 Hz |
> | DC offset 0.5 pu | no valid output | 0.005 Hz | 0.005 Hz |
>
> Also at order 2: a 20 % 5th harmonic gives 0.10 Hz, and a 30 % interharmonic at 50 Hz gives
> 1.5 Hz. The likely cause (a hypothesis consistent with these runs, not separately verified) is that the
> retained eigenvectors mix the fundamental with the unmodelled component, so the rotation no
> longer has the fundamental as an eigenvalue.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Closed form: no frequency grid, no scan | Default subspace fits a single real sinusoid; biased by unmodelled harmonics, disabled by a large DC offset |
| Exact on a noise-free tone (coverage matrix: ≈ 3·10⁻¹⁴ Hz on pure 60 Hz) | No mean removal and no automatic order selection |
| Lowest Gaussian-noise error among Prony, MUSIC and ESPRIT in the coverage matrix (0.007 Hz) | Ordinary least squares for the rotation (no TLS variant) |
| Cheap per solve: a 16 × 16 eigendecomposition and an $`r \times r`$ eigenproblem | Two tones inside 40–80 Hz are resolved only by "largest energy" |
| Strictly causal with an explicit validity flag | Whole-window estimate: ≈ $`N/2`$ samples of lag on ramps; 0.29 Hz RMSE on the phase-jump scenario |
| | No amplitude, phase, damping or RoCoF output |

## 📚 References

1. **Primary (cited in the source file):** R. Roy, T. Kailath, "ESPRIT — Estimation of signal
   parameters via rotational invariance techniques," IEEE Trans. Acoustics, Speech, and Signal
   Processing, vol. 37, no. 7, 1989.
2. P. Stoica, R. Moses, *Spectral Analysis of Signals*, Prentice Hall, 2005.
3. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency
   Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE,
   doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `256`, `512`, `1024` | Signal snapshot window length. |
| `model_order` | `2` | `2`, `3`, `4` | Number of complex poles to extract. |

## 📈 Simulation

![ESPRIT on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/ESPRIT.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 4.3 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 54.5 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 47.5 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 49.9 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 7.1 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 51.6 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 10.5 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 292.0 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 32.2 mHz | 97.4 % |
| `IBR_Nightmare` | 337.5 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("ESPRIT").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method ESPRIT --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-esprit
```

---

⬅️ [MUSIC](Estimator-MUSIC) · [All estimators](Estimators) · [Hilbert_IF](Estimator-Hilbert_IF) ➡️
