[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **MLP_Window**

# Windowed MLP Regressor

![registry id: MLP_Window](https://img.shields.io/badge/registry%20id-MLP__Window-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + LH + H²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20LH%20%2B%20H%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `MLPWindowRegressorEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/mlp_window.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/mlp_window.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **This is not a trained neural network.** `MLP_Window` is a *random-feature ridge regressor*:
> a 16-point normalised autocorrelation of the voltage window is passed through a two-layer tanh network whose
> weights are **random and frozen** (fixed seed, never trained), and only a **linear readout of 16 coefficients plus
> an intercept** is fitted, in closed form, by ridge regression. The fit uses 512 **noise-free synthetic sinusoids**
> (40–80 Hz, random phase) generated in memory when `reset()` is first called. There is no dataset, no gradient
> descent, no epochs, no weights file and no PyTorch/TensorFlow dependency (`backend="numpy"`). The model never sees
> noise, harmonics, steps or ramps during fitting, and it never adapts to the trace being evaluated.
> The eight "deep-learning" estimators of this family (MLP, LSTM, BiLSTM, GRU, TCN, TemporalCNN, Transformer,
> EchoState) share this pipeline and differ only in the frozen random encoder; their accuracy is nearly identical
> because it is set by the shared autocorrelation front end, not by the architecture.

## 💡 Idea

A multilayer perceptron (MLP) regressor maps a window of samples to a frequency through a stack of affine layers
and nonlinearities, all learned from labelled examples. OpenFreqBench replaces training by a cheaper construction:
the autocorrelation of the window (a cosine of the frequency for a sinusoid), a frozen random nonlinear expansion
of it, and a least-squares linear readout. This page documents the pipeline shared by the whole family.

## 📐 Signal model

The calibration data, and therefore the model the estimator is implicitly built for, is a single stationary tone:

```math
v[n] = A\,\sin\!\left(2\pi \frac{f}{f_s}\,n + \phi\right), \qquad f \in [40, 80]\ \text{Hz}
```

For a window $`x`$ of this signal with centre segment $`c[i] = x[M+i]`$ (margin $`M`$, lag stride $`s`$, both
defined below), the symmetric normalised autocorrelation at lag $`ks`$ samples is exactly

```math
r_k = \frac{\sum_i c[i]\,\bigl(x[M + i + ks] + x[M + i - ks]\bigr)}{2\sum_i c[i]^2} = \cos(k\theta), \qquad \theta = \frac{2\pi f s}{f_s}
```

independently of $`A`$ and $`\phi`$, because $`x[i+m] + x[i-m] = 2\cos(\omega m T_s)\,x[i]`$ for a sinusoid
(checked on the calibration corpus: maximum deviation $`1.6\times10^{-15}`$). Noise, harmonics, DC offset and
frequency variation inside the window are **not** part of the model.

## ⚙️ Algorithm

**Reference model (textbook MLP).** With input window $`\mathbf{x} \in \mathbb{R}^N`$:

```math
\mathbf{h}_1 = \sigma(\mathbf{W}_1\mathbf{x} + \mathbf{b}_1), \qquad
\mathbf{h}_2 = \sigma(\mathbf{W}_2\mathbf{h}_1 + \mathbf{b}_2), \qquad
\hat f = \mathbf{w}_o^{\top}\mathbf{h}_2 + b_o
```

where every $`\mathbf{W}_\ell, \mathbf{b}_\ell, \mathbf{w}_o, b_o`$ is obtained by minimising a regression loss over
a training set with stochastic gradient descent.

**What OpenFreqBench actually implements** (shared by the whole family):

```mermaid
flowchart LR
    V["v[n]"] --> B["Buffer N samples<br/>solve every H samples"]
    B --> P["Peak normalise"]
    P --> C["16 symmetric<br/>autocorrelation lags r_k"]
    C --> E["Frozen random encoder<br/>(class-specific)"]
    C -->|"r_1, r_5, r_9, r_13"| R["Linear readout<br/>(ridge-fitted)"]
    E --> R
    R --> G["Range guard 40–80 Hz"]
    G --> H["Hold until next frame"]
    H --> F["f̂[n], valid"]
```

1. **Framing.** The last $`N`$ samples are solved every $`H`$ samples; the frame is divided by its peak magnitude.
2. **Lag features.** With stride $`s = \min(\lfloor N/64 \rfloor, \max(1, \mathrm{round}(f_s/1250)))`$ and margin
   $`M = 16 s`$, the centre segment $`c[i] = x[M+i]`$, $`i = 0 \dots N-2M-1`$, is correlated with the frame shifted
   by $`\pm ks`$, giving $`\mathbf{r} = (r_1, \dots, r_{16})`$ as defined above. At the defaults $`s = 8`$ (lag grid
   of 1250 Hz), $`M = 128`$ and the centre holds 256 samples.
3. **Frozen encoder (the "MLP").** No biases, weights drawn once as $`\mathcal{N}(0, 1/\text{fan-in})`$:

```math
\mathbf{z} = \tanh\!\bigl(\mathbf{W}_2^{\top}\tanh(\mathbf{W}_1^{\top}\mathbf{r})\bigr), \qquad
\mathbf{W}_1 \in \mathbb{R}^{16\times12},\ \mathbf{W}_2 \in \mathbb{R}^{12\times12}
```

4. **Readout.** Four raw lags are concatenated with the 12 encoder outputs and mapped linearly:

```math
\boldsymbol{\varphi} = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \mathbf{z}\bigr] \in \mathbb{R}^{16}, \qquad
\hat f = \boldsymbol{\varphi}^{\top}\boldsymbol{\beta} + b
```

5. **Calibration (the only fitting).** 512 unit-amplitude sinusoids of length $`N`$ are generated at the configured
   $`f_s`$ with $`f \sim \mathcal{U}(40, 80)`$ Hz and $`\phi \sim \mathcal{U}(0, 2\pi)`$ (seed 197040). With
   $`\boldsymbol{\Phi}_c`$ the mean-centred feature matrix and $`\lambda = 10^{-5}`$:

```math
\boldsymbol{\beta} = \bigl(\boldsymbol{\Phi}_c^{\top}\boldsymbol{\Phi}_c + \lambda \mathbf{I}\bigr)^{-1}
\boldsymbol{\Phi}_c^{\top}(\mathbf{f} - \bar f), \qquad b = \bar f - \boldsymbol{\mu}^{\top}\boldsymbol{\beta}
```

6. **Guard and hold.** An estimate within 20 mHz outside $`[40, 80]`$ Hz is clipped to the limit; anything further
   out is rejected. The accepted value is held (zero-order hold) until the next frame.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/mlp_window.py`, class
  `MLPWindowRegressorEstimator` (it defines only `_weights` and `_encode`). The pipeline is in
  `f4_data_driven/_learning.py` (`RandomFeatureEstimator`, whose module docstring reads "Causal random-feature
  regressors with a synthetic, model-specific ridge fit"), frame timing in `monophasic/_causal_window.py`, and the
  metadata interface in `estimators/common/ml_base.py` / `ml_types.py`.
- **When fitting happens.** `reset()` → `_configure()` → `_calibrate(fs, window_size, stride)`. The result is
  memoised per class and per `(fs, window_size, stride)` with `functools.lru_cache`, so it runs once per process and
  configuration (measured: 11 ms for this class; a repeated `reset()` returns the cached object). Nothing is fitted
  per window and nothing is written to disk. The fit is deterministic (corpus seed 197040, encoder seed 197041).
- **Parameter counts.** 336 frozen random weights; 17 fitted numbers (16 readout coefficients and the intercept).
- **State.** Sample buffer (`deque`, length $`N`$), countdown to the next solve, held frequency and validity flag.
  The encoder itself is stateless: every frame is processed from scratch.
- **Warm-up / validity.** Output is `valid=False` and equal to 60 Hz until $`N`$ samples have arrived (first valid
  index $`N-1`$, 51.1 ms at the defaults). A frame is invalid if it is flat, or if the estimate falls outside
  40–80 Hz; an invalid frame outputs 60 Hz with `valid=False`. A non-finite sample or timestamp clears the buffer.
- **Tuning parameters.** `window_size` $`N`$ (256–2048): longer windows average more noise but delay the response
  and change the lag stride (256 → $`s = 4`$ at 10 kHz). `hop_size` $`H`$ (1 to $`N`$): output refresh interval; it
  affects the hold delay and CPU cost only. Encoder width (12), depth, seeds, ridge and the 40–80 Hz corpus are
  constants; any other configuration key raises `ValueError`. $`f_s`$ must lie in 500–20 000 Hz.
- `training_spec()` states this openly: `optimizer="ridge"`, `max_epochs=1`, `fitted: "readout and intercept"`.

**Measured behaviour of the family** (default configuration, single frames, mHz; our experiment, not project data).
"Clean" is RMSE over 2000 unseen noise-free tones; "noise" is the standard deviation at 59.5 Hz with 40 dB SNR;
"harmonics" is mean ± phase-dependent spread of the error at 60 Hz with 5 % third and 3 % fifth harmonic, no noise.

| Model | Features | Clean RMSE | Noise std (40 dB) | Harmonics bias |
| --- | --- | --- | --- | --- |
| **MLP_Window** | 4 + 12 | 1.62 | 10.5 | −36 ± 15 |
| LSTM_Regressor | 4 + 12 | 1.49 | 10.4 | +20 ± 16 |
| BiLSTM_Regressor | 4 + 24 | 1.36 | 10.4 | +27 ± 17 |
| GRU_Regressor | 4 + 12 | 0.86 | 9.6 | +20 ± 24 |
| TCN_Freq | 4 + 12 | 2.10 | 8.3 | −5 ± 2 |
| TemporalCNN | 4 + 12 | 1.72 | 11.3 | +30 ± 18 |
| Transformer_Freq | 4 + 12 | 2.16 | 11.1 | +38 ± 20 |
| EchoState_Reservoir | 4 + 12 | 1.45 | 10.4 | +17 ± 19 |
| *Ablation: 4 raw lags, no encoder* | 4 | 12.7 | 11.3 | +21 |
| *Ablation: 16 raw lags, no encoder* | 16 | 4.24 | 10.5 | +44 |
| *Closed form* $`\hat f = f_s \arccos(r_1)/(2\pi s)`$ | — | 0 (exact) | 72 (bias +60) | +1092 |

The encoder only reduces the interpolation error of the linear readout on clean tones (12.7 → 1–2 mHz). Under noise
all variants, including the encoder-free linear readout, sit at about 10 mHz: the noise floor is a property of the
lag features and the window length.

> [!NOTE]
> **Default-configuration behaviour.** The demo errors are explained by the framing, not by learning (verified by
> experiment). (a) *Ramp, ≈ 65 mHz:* the estimate refers to the window centre and is then held, an average delay of
> $`(N-1)/2 + (H-1)/2 = 319`$ samples = 31.9 ms; at −2 Hz/s this predicts 63.8 mHz, and a noise-free ramp gives
> 64.3 mHz. (b) *Step tail, ≈ 12 mHz:* equals the 40 dB noise floor in the table. (c) *Harmonics, ≈ 52 mHz:* harmonic
> bias of the untrained-for distortion plus a 30 mHz noise term at 30 dB SNR.

> [!WARNING]
> **Defects found by experiment.** (1) There is no mean removal: a DC offset of 1 % of the amplitude on a clean 60 Hz
> tone gives 137 mHz RMSE, 5 % gives 0.71 Hz and 10 % gives 1.56 Hz, all flagged `valid=True`. (2) The range guard
> checks the *output*, not the input: a pure 180 Hz tone is reported as about 58 Hz with `valid=True`, whereas a
> 30 Hz tone is correctly rejected.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Deterministic and reproducible: fixed seeds, closed-form fit, no external weights | Not a trained MLP; the name overstates the method |
| No ML framework needed; calibration takes milliseconds | Calibrated on noise-free single tones only; no noise, harmonic or dynamic examples |
| Amplitude- and phase-invariant front end; about 2 mHz error on clean tones in 40–80 Hz | Sensitive to DC offset; out-of-band tones can give valid-looking outputs |
| Strictly causal, with explicit latency $`N-1`$ samples | Block output with hold: ≈ 32 ms effective delay at defaults, staircase response |

## 📚 References

1. **(Primary, closest vetted source for the training principle: fixed random hidden layer, regression-fitted linear
   readout.)** H. Jaeger, "The 'echo state' approach to analysing and training recurrent neural networks," GMD
   Report 148, 2001. The source file cites no reference for the method.
2. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for
   Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE,
   doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `256`, `512`, `1024` | — |
| `hop_size` | `128` | `64`, `128`, `256` | — |

## 📈 Simulation

![MLP_Window on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/MLP_Window.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 12.6 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 66.2 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 52.1 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 80.8 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.2 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 15.7 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 60.5 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 12.9 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 343.4 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 24.8 mHz | 97.4 % |
| `IBR_Nightmare` | 462.7 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("MLP_Window").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method MLP_Window --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-mlp_window
```

---

⬅️ [TKEO_DESA2](Estimator-TKEO_DESA2) · [All estimators](Estimators) · [LSTM_Regressor](Estimator-LSTM_Regressor) ➡️
