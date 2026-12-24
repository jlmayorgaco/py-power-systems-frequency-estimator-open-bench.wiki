[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **TemporalCNN**

# Temporal CNN

![registry id: TemporalCNN](https://img.shields.io/badge/registry%20id-TemporalCNN-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + LH²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20LH%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `TemporalCNNEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/temporal_cnn.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/temporal_cnn.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **This is not a trained convolutional network.** `TemporalCNN` applies two three-tap convolution layers whose 468
> weights are **random and frozen** (fixed seed, no biases, never trained) to a 16-point autocorrelation vector of
> the voltage window, averages the result, and fits only a **linear readout (16 coefficients + intercept) by ridge
> regression** on 512 noise-free synthetic sinusoids (40–80 Hz) generated at `reset()`. There is no dataset, no
> gradient training, no weights file and no PyTorch dependency. The convolutions run along the *lag index* of one
> window, not along the sample stream. Accuracy is essentially that of the shared pipeline described in
> [MLP_Window](Estimator-MLP_Window).

## 💡 Idea

A one-dimensional convolutional network slides small learned kernels along a sequence, applies a nonlinearity, and
pools the resulting feature maps into a fixed-size vector that a dense layer maps to the target. Compared with the
TCN, a plain temporal CNN has no dilation and no residual connections. In OpenFreqBench the convolutional stack is
used only as a fixed nonlinear expansion of a short feature sequence, followed by a fitted linear output layer.

## 📐 Signal model

Single stationary tone $`v[n] = A\sin(2\pi f n/f_s + \phi)`$, $`f \in [40, 80]`$ Hz. The network input is the
symmetric normalised autocorrelation sequence $`r_k = \cos(k\theta)`$, $`\theta = 2\pi f s/f_s`$,
$`k = 1 \dots 16`$ ($`s = 8`$ samples at the defaults), defined in [MLP_Window](Estimator-MLP_Window).

## ⚙️ Algorithm

**Reference model.** A convolutional layer with kernel size $`K`$, followed after $`L`$ layers by global pooling
and a dense output:

```math
\mathbf{a}^{(\ell)}[t] = \sigma\!\Bigl(\sum_{i=0}^{K-1} \mathbf{W}^{(\ell)}_i\,\mathbf{a}^{(\ell-1)}[t-i]
+ \mathbf{b}^{(\ell)}\Bigr), \qquad
\hat f = \mathbf{w}_o^{\top}\,\frac{1}{T}\sum_{t=1}^{T}\mathbf{a}^{(L)}[t] + b_o
```

with $`\mathbf{a}^{(0)}`$ the input samples and every kernel, bias and output weight trained by backpropagation on
labelled waveforms.

**What OpenFreqBench actually implements.**

1. Frame the last $`N`$ samples every $`H`$ samples, peak-normalise and compute $`\mathbf{r} = (r_1,\dots,r_{16})`$.
2. Two convolution layers along the lag index $`k`$, three taps each, left zero padding, tanh, no bias:

```math
\mathbf{a}^{(1)}_k = \tanh\!\bigl(\mathbf{k}_0 r_k + \mathbf{k}_1 r_{k-1} + \mathbf{k}_2 r_{k-2}\bigr), \qquad
\mathbf{a}^{(2)}_k = \tanh\!\bigl(\mathbf{K}_0\mathbf{a}^{(1)}_k + \mathbf{K}_1\mathbf{a}^{(1)}_{k-1}
+ \mathbf{K}_2\mathbf{a}^{(1)}_{k-2}\bigr)
```

   with $`\mathbf{k}_i \in \mathbb{R}^{12}`$ (1 → 12 channels), $`\mathbf{K}_i \in \mathbb{R}^{12\times12}`$, and
   terms with index below 1 set to zero.
3. Global mean pooling over the 16 lag positions:

```math
\mathbf{z} = \frac{1}{16}\sum_{k=1}^{16}\mathbf{a}^{(2)}_k \in \mathbb{R}^{12}
```

4. Readout and guard, identical to the rest of the family:

```math
\hat f = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \mathbf{z}\bigr]^{\top}\boldsymbol{\beta} + b
```

   with $`(\boldsymbol{\beta}, b)`$ from the closed-form ridge fit ($`\lambda = 10^{-5}`$) on the synthetic corpus.

Differences from the reference: kernels are frozen random draws $`\mathcal{N}(0, 1/\text{fan-in})`$; the input is the
lag sequence instead of the waveform; no biases, no strides, no intermediate pooling; four raw lags bypass the
network into the readout. Relative to [TCN_Freq](Estimator-TCN_Freq): no dilation (receptive field of 5 lags per
position), no residual path, and mean pooling instead of taking the last position.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/temporal_cnn.py`, class `TemporalCNNEstimator`
  (`DEPTH = 2`). The file also defines the helper `causal_conv(sequence, kernel, dilation)` used by `TCN_Freq`.
  Framing, features, calibration and guards are inherited from `RandomFeatureEstimator` in
  `f4_data_driven/_learning.py`.
- **Fitting.** Once per process and per `(fs, window_size, stride)` at the first `reset()` (measured ≈ 27 ms, cached
  afterwards). Corpus seed 197040, encoder seed 197041. Nothing is fitted per window or on benchmark data.
- **State.** Sample buffer of length $`N`$, solve countdown, held frequency and validity flag. The network keeps no
  state between frames.
- **Warm-up / validity.** `valid=False` (output 60 Hz) until index 511 (51.1 ms); then one new value every $`H`$
  samples, held in between; estimates outside 40–80 Hz (beyond a 20 mHz tolerance) are marked invalid.
- **Tuning parameters.** `window_size` $`N`$ (averaging length, delay, lag stride) and `hop_size` $`H`$ (refresh
  interval). Channels, depth, kernel size and seeds are not configurable.
- **Cost.** About 0.3 ms per frame in NumPy.

Measured on single frames at the defaults (our experiment): 1.72 mHz RMSE on unseen clean tones (max 7.5 mHz);
11.3 mHz standard deviation at 40 dB SNR, slightly above the encoder-free linear readout (10.5 mHz); +30 ± 18 mHz
(phase-dependent) with 5 % third and 3 % fifth harmonic. Full comparison table in
[MLP_Window](Estimator-MLP_Window).

> [!NOTE]
> **Default-configuration behaviour.** Ramp error ≈ 65 mHz = window-centre plus hold delay
> ($`(N-1)/2 + (H-1)/2 = 319`$ samples, 31.9 ms) times 2 Hz/s; step tail ≈ 13 mHz = noise floor of the lag features
> at 40 dB; harmonics ≈ 53 mHz = harmonic bias plus a ≈ 33 mHz noise term at 30 dB SNR. All three come from the
> shared framing and front end (verified by experiment, see [MLP_Window](Estimator-MLP_Window)), as do the DC-offset
> sensitivity and the valid-looking response to out-of-band tones (single-frame check here: a 10 % DC offset gives
> errors of order 1 Hz).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Deterministic, dependency-free, calibrated in milliseconds | Not a trained CNN: kernels are random and never updated |
| About 2 mHz error on clean tones in 40–80 Hz | Convolves over 16 lag values, not over the waveform |
| Strictly causal with explicit latency $`N-1`$ | No better than a linear readout of the lags under noise |
| Amplitude- and phase-invariant features | Calibrated on noise-free tones only; biased by harmonics and DC offset |
| | ≈ 32 ms effective delay and staircase output at the defaults |

## 📚 References

1. **(Primary, closest vetted source for convolutional sequence models; it is not specific to this two-layer
   network, and the source file cites no reference.)** S. Bai, J. Z. Kolter, V. Koltun, "An empirical evaluation of
   generic convolutional and recurrent networks for sequence modeling," arXiv:1803.01271, 2018.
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

![TemporalCNN on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/TemporalCNN.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 12.6 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 64.9 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 53.1 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 93.2 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 1.3 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 17.0 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 60.4 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 11.5 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 361.4 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 46.6 mHz | 97.4 % |
| `IBR_Nightmare` | 504.8 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("TemporalCNN").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method TemporalCNN --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-temporalcnn
```

---

⬅️ [TCN_Freq](Estimator-TCN_Freq) · [All estimators](Estimators) · [Transformer_Freq](Estimator-Transformer_Freq) ➡️
