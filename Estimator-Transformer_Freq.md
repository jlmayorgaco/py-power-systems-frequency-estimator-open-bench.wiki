[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **Transformer_Freq**

# Transformer Regressor

![registry id: Transformer_Freq](https://img.shields.io/badge/registry%20id-Transformer__Freq-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + L²H + LH²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20L%C2%B2H%20%2B%20LH%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `TransformerRegressorEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/transformer_regressor.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/transformer_regressor.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **This is not a trained Transformer.** `Transformer_Freq` applies a single encoder layer whose 1356 weights
> (embedding, positional table, attention and feed-forward projections) are **random and frozen** (fixed seed, no
> biases, never trained) to a 16-point autocorrelation vector of the voltage window, mean-pools the tokens, and fits
> only a **linear readout (16 coefficients + intercept) by ridge regression** on 512 noise-free synthetic sinusoids
> (40–80 Hz) generated at `reset()`. There is no dataset, no gradient training, no weights file and no PyTorch
> dependency. Attention operates over the 16 *lag positions* of one window, not over the sample stream or over past
> frames. Accuracy is essentially that of the shared pipeline described in [MLP_Window](Estimator-MLP_Window).

## 💡 Idea

A Transformer encoder replaces recurrence by self-attention: every position of a sequence forms a weighted
combination of all other positions, with weights computed from learned query/key projections, followed by a
position-wise feed-forward network. In OpenFreqBench one such layer with random weights is used as a fixed
nonlinear expansion of a short feature sequence, followed by a fitted linear output layer.

## 📐 Signal model

Single stationary tone $`v[n] = A\sin(2\pi f n/f_s + \phi)`$, $`f \in [40, 80]`$ Hz. The network input is the
symmetric normalised autocorrelation sequence $`r_k = \cos(k\theta)`$, $`\theta = 2\pi f s/f_s`$,
$`k = 1 \dots 16`$ ($`s = 8`$ samples at the defaults), defined in [MLP_Window](Estimator-MLP_Window).

## ⚙️ Algorithm

**Reference model (Vaswani et al.).** Scaled dot-product attention and one encoder layer:

```math
\mathrm{Attention}(\mathbf{Q}, \mathbf{K}, \mathbf{V}) =
\mathrm{softmax}\!\left(\frac{\mathbf{Q}\mathbf{K}^{\top}}{\sqrt{d_k}}\right)\mathbf{V}
```

```math
\mathbf{X}' = \mathrm{LayerNorm}\bigl(\mathbf{X} + \mathrm{MultiHead}(\mathbf{X})\bigr), \qquad
\mathbf{X}'' = \mathrm{LayerNorm}\bigl(\mathbf{X}' + \mathrm{FFN}(\mathbf{X}')\bigr)
```

with sinusoidal positional encodings added to the input embeddings, a ReLU feed-forward network, a stack of several
such layers, and all parameters trained by gradient descent.

**What OpenFreqBench actually implements** (model width $`d = 12`$, 2 heads of dimension $`d_k = 6`$, one layer).

1. Frame the last $`N`$ samples every $`H`$ samples, peak-normalise and compute $`\mathbf{r} = (r_1,\dots,r_{16})`$.
2. Tokens: $`\mathbf{x}_k = r_k\,\mathbf{w}_{\text{in}} + \mathbf{p}_k`$, where $`\mathbf{w}_{\text{in}} \in \mathbb{R}^{12}`$ and the positional table $`\mathbf{P} \in \mathbb{R}^{16\times12}`$ is a random matrix, not a
   sinusoidal encoding.
3. One joint projection $`12 \to 36`$ produces queries, keys and values, split into 2 heads; attention weights are
   the softmax of $`\mathbf{Q}\mathbf{K}^{\top}/\sqrt{6}`$ over all 16 positions (no mask). Head outputs are
   concatenated and projected by $`\mathbf{W}_o \in \mathbb{R}^{12\times12}`$.
4. Post-norm residual blocks, with a tanh feed-forward network of width 24:

```math
\mathbf{X}' = \mathrm{LN}\bigl(\mathbf{X} + \mathrm{MHA}(\mathbf{X})\mathbf{W}_o\bigr), \qquad
\mathbf{X}'' = \mathrm{LN}\bigl(\mathbf{X}' + \tanh(\mathbf{X}'\mathbf{W}_e)\mathbf{W}_c\bigr)
```

   $`\mathrm{LN}`$ normalises each token to zero mean and unit variance ($`\epsilon = 10^{-5}`$) and has no
   learnable gain or bias.
5. Mean pooling over the 16 tokens gives $`\mathbf{z} \in \mathbb{R}^{12}`$, and the family readout follows:

```math
\hat f = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \mathbf{z}\bigr]^{\top}\boldsymbol{\beta} + b
```

   with $`(\boldsymbol{\beta}, b)`$ from the closed-form ridge fit ($`\lambda = 10^{-5}`$) on the synthetic corpus.

Differences from the reference: every weight is a frozen random draw $`\mathcal{N}(0, 1/\text{fan-in})`$; one layer;
random instead of sinusoidal positions; tanh instead of ReLU; parameter-free layer normalisation; no biases or
dropout; tokens are lag values; four raw lags bypass the encoder into the readout.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/transformer_regressor.py`, class
  `TransformerRegressorEstimator`, with a local `_layer_norm` helper. It defines only `_weights` and `_encode`;
  framing, features, calibration and guards are inherited from `RandomFeatureEstimator` in
  `f4_data_driven/_learning.py`.
- **Fitting.** Once per process and per `(fs, window_size, stride)` at the first `reset()` (measured ≈ 64 ms, cached
  afterwards). Corpus seed 197040, encoder seed 197041. Nothing is fitted per window or on benchmark data.
- **State.** Sample buffer of length $`N`$, solve countdown, held frequency and validity flag. No attention context
  is kept between frames.
- **Warm-up / validity.** `valid=False` (output 60 Hz) until index 511 (51.1 ms); then one new value every $`H`$
  samples, held in between; estimates outside 40–80 Hz (beyond a 20 mHz tolerance) are marked invalid.
- **Tuning parameters.** `window_size` $`N`$ (averaging length, delay, lag stride) and `hop_size` $`H`$ (refresh
  interval). Width, heads, depth and seeds are not configurable. The sequence length is always 16 tokens, so the
  quadratic attention cost is constant and does not grow with $`N`$.
- **Cost.** About 0.3 ms per frame in NumPy.

Measured on single frames at the defaults (our experiment): 2.16 mHz RMSE on unseen clean tones (max 5.7 mHz), the
largest clean-tone residual of the family and consistent with its 2.7 mHz RMSE on the pure 60 Hz scenario of the
coverage matrix; 11.1 mHz standard deviation at 40 dB SNR (encoder-free linear readout: 10.5 mHz); +38 ± 20 mHz
(phase-dependent) with 5 % third and 3 % fifth harmonic, the largest harmonic bias of the family. Full comparison
table in [MLP_Window](Estimator-MLP_Window).

> [!NOTE]
> **Default-configuration behaviour.** Ramp error ≈ 65 mHz = window-centre plus hold delay
> ($`(N-1)/2 + (H-1)/2 = 319`$ samples, 31.9 ms) times 2 Hz/s; step tail ≈ 13 mHz = noise floor of the lag features
> at 40 dB; harmonics ≈ 59 mHz = harmonic bias plus a ≈ 32 mHz noise term at 30 dB SNR. All three come from the
> shared framing and front end (verified by experiment, see [MLP_Window](Estimator-MLP_Window)), as do the DC-offset
> sensitivity and the valid-looking response to out-of-band tones (single-frame check here: a 10 % DC offset gives
> errors of order 1 Hz).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Deterministic, dependency-free, calibrated in milliseconds | Not a trained Transformer: attention weights come from random projections |
| About 2 mHz error on clean tones in 40–80 Hz | Attends over 16 lag values of one window; no context across time |
| Strictly causal with explicit latency $`N-1`$ | Slightly worse than a plain linear readout of the lags under noise and harmonics |
| Amplitude- and phase-invariant features | Calibrated on noise-free tones only; sensitive to DC offset |
| | ≈ 32 ms effective delay and staircase output at the defaults |

## 📚 References

1. **(Primary, reference architecture.)** A. Vaswani et al., "Attention is all you need," NeurIPS, 2017.
2. H. Jaeger, "The 'echo state' approach to analysing and training recurrent neural networks," GMD Report 148, 2001
   (fixed random network with a regression-fitted linear readout, which is the training principle implemented).
3. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for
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

![Transformer_Freq on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/Transformer_Freq.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 12.6 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 65.2 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 58.6 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 92.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 2.7 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 17.3 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 60.9 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 12.3 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 357.1 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 48.3 mHz | 97.4 % |
| `IBR_Nightmare` | 492.8 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("Transformer_Freq").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method Transformer_Freq --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-transformer_freq
```

---

⬅️ [TemporalCNN](Estimator-TemporalCNN) · [All estimators](Estimators) · [EchoState_Reservoir](Estimator-EchoState_Reservoir) ➡️
