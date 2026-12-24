[🏠 Home](Home) › [Estimators](Estimators) › 🧮 Parametric (subspace) methods › **MUSIC**

# MUSIC

![registry id: MUSIC](https://img.shields.io/badge/registry%20id-MUSIC-1F3B64) ![family: Parametric](https://img.shields.io/badge/family-Parametric-227357) ![complexity: O(N·M² + M³ + B·M·p)](https://img.shields.io/badge/complexity-O%28N%C2%B7M%C2%B2%20%2B%20M%C2%B3%20%2B%20B%C2%B7M%C2%B7p%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `MUSICEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f5_parametric/music.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f5_parametric/music.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 32, "model_order": 2, "n_freq_bins": 1024}` |

---

> [!NOTE]
> This is a **band-limited MUSIC**: the pseudo-spectrum is evaluated only between 40 and 80 Hz, on
> a real-valued, lag-spaced snapshot covariance. It returns a single frequency (the deepest null in
> that band), not a list of components.

## 💡 Idea

MUSIC (MUltiple SIgnal Classification) splits the eigenvectors of a signal covariance matrix into a
signal subspace and a noise subspace. A sinusoid at the true frequency is orthogonal to the noise
subspace, so scanning a test sinusoid over frequency and looking for the point where its projection
on the noise subspace vanishes locates the tone with a resolution finer than the DFT of the same window.

## 📐 Signal model

The window is assumed to hold $`K`$ real sinusoids in white noise:

```math
v[n] = \sum_{k=1}^{K} A_k \cos(\omega_k n T_s + \varphi_k) + w[n]
```

Each real sinusoid spans **two** dimensions of the covariance. Textbook MUSIC forms
$`\mathbf R = E[\mathbf x \mathbf x^{H}]`$ from length-$`M`$ snapshots, takes the $`M-2K`$ smallest
eigenvectors $`\mathbf U_n`$ and evaluates

```math
P_{\text{MUSIC}}(f) = \frac{1}{\mathbf a^{H}(f)\, \mathbf U_n \mathbf U_n^{H}\, \mathbf a(f)}
```

The implementation uses snapshots whose $`M = 16`$ entries are $`d`$ samples apart
($`d = 10`$ at the defaults, i.e. 1 ms), so the steering vector is

```math
\mathbf a(f) = \big[\,1,\; e^{\,j 2\pi f d / f_s},\; \dots,\; e^{\,j 2\pi f (M-1) d / f_s}\,\big]^{T},
\qquad \lVert \mathbf a \rVert^2 = M
```

## ⚙️ Algorithm

For every completed frame of $`N`$ samples (scaled by its peak absolute value):

1. **Snapshots.** One row per start index $`m`$:
   $`\mathbf s_m = [\,v[m], v[m+d], \dots, v[m+(M-1)d]\,]`$, giving a
   $`(N-(M-1)d) \times M`$ matrix $`\mathbf S`$ ($`362 \times 16`$ at the defaults).
2. **Covariance.** $`\mathbf R = \mathbf S^{T}\mathbf S`$ — real, symmetric, unnormalised, no
   forward–backward averaging and no mean removal.
3. **Signal subspace.** Symmetric eigendecomposition; keep the $`r = 2 \times`$ `model_order`
   largest eigenvectors, then drop any whose eigenvalue is below $`10^{-4}`$ of the largest
   (1 % in amplitude). If fewer than two remain the frame is rejected.
4. **Null spectrum.** Instead of the noise eigenvectors the code uses the equivalent complement:

   ```math
   D(f) = M - \big\lVert \mathbf U_s^{T}\, \mathbf a(f) \big\rVert^2 = \mathbf a^{H}(f)\,\mathbf U_n \mathbf U_n^{H}\,\mathbf a(f)
   ```

   evaluated on a fixed grid of $`B`$ = `n_freq_bins` points from 40 to 80 Hz
   (step $`40/(B-1) \approx 0.039`$ Hz for $`B = 1024`$) plus one guard bin on each side.
   The steering matrix is precomputed at reset.
5. **Peak refinement.** With $`i`$ the index of the minimum, a parabola through the three
   neighbouring values of $`D`$ (not of $`1/D`$) gives the sub-bin offset:

   ```math
   \delta = \frac{1}{2}\,\frac{D_{i-1} - D_{i+1}}{D_{i-1} + D_{i+1} - 2 D_i},
   \qquad \hat f = f_i + \delta\, \Delta f
   ```

   $`\delta = 0`$ if $`D_i < 10^{-12}`$ (an exact grid hit). The frame is rejected if the minimum
   falls on a guard bin (the null lies outside the band) or the curvature is not positive.
6. **Energy test.** The result is accepted only if its full-rate correlation with the frame is large enough:

   ```math
   \Big|\sum_{n=0}^{N-1} v[n]\, e^{\,j 2\pi \hat f n / f_s}\Big|^2 \;>\; 0.05\, N \sum_{n=0}^{N-1} v[n]^2
   ```

```mermaid
flowchart LR
  A["v[n]"] --> B["Causal window<br/>N samples, hop H"]
  B --> C["Lag-d snapshots<br/>M = 16"]
  C --> D["R = SᵀS<br/>eigendecomposition"]
  D --> E["Signal subspace<br/>rank 2·order"]
  E --> F["Null spectrum D(f)<br/>40–80 Hz grid"]
  F --> G["Parabolic minimum"]
  G --> H["Energy test → f̂[n], held"]
```

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f5_parametric/music.py`, class `MUSICEstimator`,
built on `SubspaceEstimator` / `ModeEstimator` (`f5_parametric/_modes.py`) and
`CausalWindowEstimator` (`monophasic/_causal_window.py`).

- **State:** a FIFO of the last $`N`$ samples, a countdown to the next solve, the held
  (frequency, valid) pair, and the constant grid and steering matrix. Nothing is carried from one
  solve to the next; the covariance is rebuilt from scratch each time.
- **Snapshot geometry:** $`M = 16`$ fixed; $`d = \max(1, \min(\lfloor f_s/1000 \rfloor, \lfloor N/(2M) \rfloor))`$.
  The snapshot aperture is $`(M-1)d = 150`$ samples = 15 ms, about 0.9 cycle at 60 Hz.
- **Windowing and latency:** rectangular, strictly causal. First solve at sample index $`N-1`$
  (51.1 ms at the defaults), then every `hop_size` = 32 samples; the value is held in between. The
  estimate describes the whole window, so on a ramp it lags by about half a window (≈ 0.054 Hz at
  −2 Hz/s, as in the demo).
- **Validity:** true only if the latest solve passed all checks (steps 3, 5, 6) and the result lies
  in 40–80 Hz. A failed solve sets the output to $`f_0`$ with `valid = False` until the next solve.
  A non-finite voltage or timestamp clears the buffer; a full new window is then required.
- **Tuning parameters:**
  - `window_size` ($`N`$): number of snapshots averaged in $`\mathbf R`$. Larger lowers variance,
    raises latency and ramp lag.
  - `model_order` (1–4): expected number of **real** sinusoids; the signal subspace has twice that
    many dimensions. The default 2 leaves room for the fundamental plus one more component
    (a harmonic, an interharmonic or, partly, a DC offset).
  - `n_freq_bins` ($`B`$): grid density of the scan. Because of the parabolic refinement it mainly
    sets cost ($`B \times M \times r`$ products per solve), not the final resolution.

> [!NOTE]
> **Default-configuration behaviour.** No anomaly at the defaults: tail RMSE 0.005 Hz (step),
> 0.018 Hz (5 % 3rd + 3 % 5th harmonic, 30 dB SNR). Verified by experiment on 1 s signals at 10 kHz:
> `model_order: 1` on the harmonic demo gives 0.030 Hz; with a 0.5 pu DC offset `model_order: 1`
> loses the tone (valid fraction 0.09, 6.6 Hz RMSE on the few accepted frames) while the default
> order 2 stays at 0.006 Hz; a 30 % interharmonic at 50 Hz gives 0.079 Hz at the defaults.

> [!TIP]
> Harmonics are never scanned (the grid stops at 80 Hz), but they still occupy signal-subspace
> dimensions. If the waveform carries several strong components, raise `model_order` so the
> fundamental is not pushed into the noise subspace.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Resolution not tied to the DFT bin width $`1/(N T_s)`$ | Eigendecomposition plus a $`B`$-point scan per hop |
| Band-limited scan cannot lock onto a harmonic | Returns only the deepest null in 40–80 Hz; a second in-band tone is not reported |
| Lowest noise-plus-harmonics error among Prony, MUSIC and ESPRIT in the coverage matrix (0.009 Hz) | `model_order` must cover the real components present; no automatic order selection |
| Guard bins and curvature test reject nulls at the band edge | No mean removal: DC consumes a subspace dimension |
| Strictly causal with an explicit validity flag | Whole-window estimate: ≈ $`N/2`$ samples of lag on ramps; 0.26 Hz RMSE on the phase-jump scenario |
| | No amplitude, phase or RoCoF output |

## 📚 References

1. **Primary (cited in the source file):** R. O. Schmidt, "Multiple emitter location and signal
   parameter estimation," IEEE Trans. Antennas and Propagation, vol. 34, no. 3, 1986.
2. P. Stoica, R. Moses, *Spectral Analysis of Signals*, Prentice Hall, 2005.
3. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency
   Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE,
   doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `256`, `512`, `1024` | Autocorrelation snapshot length. |
| `model_order` | `2` | `1`, `2`, `3`, `4` | Expected number of sinusoidal components. |
| `n_freq_bins` | `1024` | `512`, `1024`, `2048` | MUSIC pseudo-spectrum frequency resolution. |

## 📈 Simulation

![MUSIC on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/MUSIC.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 4.8 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 54.5 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 18.2 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 49.8 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 7.6 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 51.8 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 10.5 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 258.6 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 9.2 mHz | 97.4 % |
| `IBR_Nightmare` | 359.5 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("MUSIC").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method MUSIC --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-music
```

---

⬅️ [Prony](Estimator-Prony) · [All estimators](Estimators) · [ESPRIT](Estimator-ESPRIT) ➡️
