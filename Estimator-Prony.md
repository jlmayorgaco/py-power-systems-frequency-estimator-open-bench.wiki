[🏠 Home](Home) › [Estimators](Estimators) › 🧮 Parametric (subspace) methods › **Prony**

# Prony Analysis

![registry id: Prony](https://img.shields.io/badge/registry%20id-Prony-1F3B64) ![family: Parametric](https://img.shields.io/badge/family-Parametric-227357) ![complexity: O(N·M² + M³)](https://img.shields.io/badge/complexity-O%28N%C2%B7M%C2%B2%20%2B%20M%C2%B3%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `PronyEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f5_parametric/prony.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f5_parametric/prony.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 32, "model_order": 4}` |

---

> [!WARNING]
> This is a **reduced Prony variant**, not the full textbook method. It solves only the linear-prediction
> step (on lag-spaced samples, with a truncated-SVD least squares) and reads the pole angles. Damping
> factors, amplitudes and phases are never computed; the fundamental is chosen by a correlation test on
> the raw window. With `model_order: 2` the estimator has no spare poles and fails under harmonics or a
> DC offset (see the note in the implementation section).

## 💡 Idea

Prony's method models a short record as a sum of complex exponentials. Such a sum obeys a linear
recurrence, so the recurrence coefficients can be found by least squares and the exponentials are the
roots of the associated polynomial. For frequency estimation only the angle of the root that belongs
to the power-frequency component is needed: no spectral grid, hence no bin-resolution limit.

## 📐 Signal model

Textbook form, with $`p`$ complex modes (a real sinusoid uses two, a conjugate pair):

```math
v[n] \approx \sum_{k=1}^{p} A_k\, e^{(\sigma_k + j\omega_k)\, n T_s}
```

A noise-free signal of this form satisfies the order-$`p`$ linear prediction

```math
v[n] = \sum_{i=1}^{p} a_i\, v[n-i], \qquad
z^{p} - a_1 z^{p-1} - \dots - a_p = \prod_{k=1}^{p}\left(z - z_k\right), \quad z_k = e^{(\sigma_k + j\omega_k) T_s}
```

The implementation uses the same recurrence on samples spaced $`d`$ sampling periods apart
($`d = 20`$ at the defaults), so that consecutive regressors are well separated in phase:

```math
v[n] = \sum_{i=1}^{p} a_i\, v[n - i d], \qquad z_k = e^{(\sigma_k + j\omega_k)\, d\, T_s}
```

## ⚙️ Algorithm

For every completed frame of $`N`$ samples (scaled by its peak absolute value):

1. **Lag-spaced snapshots.** Build one row per possible start index $`m`$:

   ```math
   \mathbf{s}_m = \big[\, v[m],\; v[m+d],\; \dots,\; v[m+pd] \,\big], \qquad m = 0,\dots,N-pd-1
   ```

   With $`N=512`$, $`p=4`$, $`d=20`$ this is a $`432 \times 5`$ matrix.
2. **Linear prediction.** The newest column is regressed on the $`p`$ older ones (newest first):

   ```math
   \min_{\mathbf a}\ \sum_m \Big( v[m+pd] - \sum_{i=1}^{p} a_i\, v[m+(p-i)d] \Big)^2
   ```

   solved by SVD least squares with singular values below $`10^{-2}`$ of the largest discarded.
   If the numerical rank is below 2 the frame is rejected.
3. **Poles.** $`z_k`$ are the roots of $`z^{p} - a_1 z^{p-1} - \dots - a_p`$.
4. **Frequencies.** Only the pole angle is used:

   ```math
   f_k = \frac{f_s}{2\pi d}\, \arg z_k , \qquad |f_k| < \frac{f_s}{2d} = 250\ \text{Hz at the defaults}
   ```

5. **Fundamental selection.** Among the candidates inside the valid band (40–80 Hz), keep the one
   with the largest full-rate correlation energy, provided it exceeds a floor:

   ```math
   P(f) = \Big|\sum_{n=0}^{N-1} v[n]\, e^{\,j 2\pi f n / f_s}\Big|^2 \;>\; 0.05\, N \sum_{n=0}^{N-1} v[n]^2
   ```

   For a clean sinusoid the left side is about $`0.5\,N\sum v^2`$, so the floor asks for roughly one
   tenth of that. If no candidate passes, the frame has no estimate.

```mermaid
flowchart LR
  A["v[n]"] --> B["Causal window<br/>N samples, hop H"]
  B --> C["Lag-d snapshots"]
  C --> D["Truncated-SVD<br/>linear prediction"]
  D --> E["Polynomial roots"]
  E --> F["Pole angles → Hz"]
  F --> G["Band 40–80 Hz +<br/>energy test on raw frame"]
  G --> H["f̂[n], held until next solve"]
```

Differences from the textbook method: the lag $`d`$; the rank truncation (which keeps one slowly
varying tone from being split into several near-coincident poles); no second (Vandermonde) least
squares for amplitudes; $`\sigma_k`$ and pole radius are ignored, so a strongly damped spurious pole
is rejected only by the band and energy tests.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f5_parametric/prony.py`, class `PronyEstimator`,
built on `ModeEstimator` (`f5_parametric/_modes.py`) and `CausalWindowEstimator`
(`monophasic/_causal_window.py`).

- **State:** a FIFO of the last $`N`$ samples, a countdown to the next solve, and the held pair
  (frequency, valid). There is no state carried between solves other than the samples themselves.
- **Lag:** $`d = \max\!\big(1, \min(\lfloor f_s/500 \rfloor,\ \lfloor N/(2p) \rfloor)\big)`$.
- **Windowing and latency:** rectangular, strictly causal. The first solve happens when the
  $`N`$-th sample arrives (index $`N-1`$; 51.1 ms at the defaults) and then every `hop_size`
  samples (32 → 3.2 ms). Between solves the last result is held. The estimate describes the whole
  window, so on a ramp it lags by about half a window: for −2 Hz/s the demo error of ≈ 0.054 Hz
  equals $`2 \times (25.6 + 1.6)`$ ms.
- **Validity:** `valid` is true only if the most recent solve produced an in-band frequency that
  passed the energy test. A failed solve resets the output to $`f_0`$ with `valid = False` until the
  next solve. A flat or all-zero frame is rejected. A non-finite voltage or timestamp clears the
  buffer, and a full new window is required.
- **Tuning parameters:**
  - `window_size` ($`N`$, 32–65 536): more samples per fit lowers noise variance, raises latency
    and the averaging lag on ramps.
  - `model_order` ($`p`$, 2–10): number of complex poles. Two are used by the fundamental; every
    additional real component (harmonic, interharmonic, DC needs one) should have poles available.
  - `hop_size` (not in the tuning grid): solve interval; affects only the output update rate and cost.

> [!NOTE]
> **Default-configuration behaviour.** The defaults ($`p=4`$) behave well on the demo signals
> (tail RMSE 0.006 Hz step, 0.026 Hz harmonics). Verified by experiment on the harmonic demo signal
> (5 % 3rd, 3 % 5th, 30 dB SNR): `model_order: 2` gives 0.70 Hz RMSE, order 4 gives 0.026 Hz, order 8
> gives 0.023 Hz. With order 2, a DC offset of 0.1 pu gives 0.66 Hz RMSE. With the default order, a
> second in-band tone (30 % at 50 Hz) gives 1.2 Hz RMSE: the selector returns one of two legitimate
> in-band poles. On a clean tone the two unused poles land near 192 Hz with radius ≈ 0.72 and are
> discarded by the band test.

> [!TIP]
> Harmonics above $`f_s/(2d)`$ alias in the lag-spaced recurrence (the 5th harmonic, 300 Hz, appears
> at 200 Hz with $`d = 20`$). They still consume poles, but cannot be mistaken for the fundamental
> because the energy test is evaluated at the full sampling rate.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| No frequency grid; resolution is not tied to $`1/(N T_s)`$ | One $`O(N p^2)`$ SVD plus a root search per hop |
| Exact on a noise-free tone (coverage matrix: ≈ 3·10⁻¹⁴ Hz on pure 60 Hz) | Needs `model_order` ≥ 2 × (number of real components); order 2 fails under distortion or DC offset |
| Spare poles absorb harmonics with the default order | No mean removal; no amplitude, phase, damping or RoCoF output |
| Energy test rejects aliased or spurious poles | Two tones inside 40–80 Hz are not disambiguated beyond "largest energy" |
| Strictly causal; explicit validity flag | Whole-window estimate: ≈ $`N/2`$ samples of lag on ramps; phase jumps corrupt every frame that contains them (0.29 Hz RMSE on the phase-jump scenario) |

## 📚 References

1. **Primary (as cited in the source file):** S. L. Marple, *Digital Spectral Analysis*,
   Prentice-Hall, 1987.
2. J. F. Hauer, C. J. Demeure, L. L. Scharf, "Initial results in Prony analysis of power system
   response signals," IEEE Trans. Power Systems, vol. 5, no. 1, 1990.
3. P. Stoica, R. Moses, *Spectral Analysis of Signals*, Prentice Hall, 2005.
4. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency
   Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE,
   doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `256`, `512`, `1024` | Analysis window length. |
| `model_order` | `4` | `2`, `4`, `6`, `8`, `10` | Number of complex exponential modes. |

## 📈 Simulation

![Prony on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/Prony.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 6.4 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 54.0 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 26.0 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 50.0 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 8.8 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 50.0 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 10.4 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 290.9 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 23.5 mHz | 97.4 % |
| `IBR_Nightmare` | 344.1 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("Prony").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method Prony --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-prony
```

---

⬅️ [WLS](Estimator-WLS) · [All estimators](Estimators) · [MUSIC](Estimator-MUSIC) ➡️
