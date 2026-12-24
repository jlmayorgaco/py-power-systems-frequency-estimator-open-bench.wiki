[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **TCN_Freq**

# Temporal Convolutional Network

![registry id: TCN_Freq](https://img.shields.io/badge/registry%20id-TCN__Freq-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + LH²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20LH%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `TCNFrequencyEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/tcn_frequency.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/tcn_frequency.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **This is not a trained temporal convolutional network.** `TCN_Freq` applies four dilated residual convolution
> levels whose 1740 weights are **random and frozen** (fixed seed, no biases, never trained) to a 16-point
> autocorrelation vector of the voltage window, and fits only a **linear readout (16 coefficients + intercept) by
> ridge regression** on 512 noise-free synthetic sinusoids (40–80 Hz) generated at `reset()`. There is no dataset,
> no gradient training, no weights file and no PyTorch dependency. The convolutions run along the *lag index* of
> one window, not along the sample stream. Accuracy is essentially that of the shared pipeline described in
> [MLP_Window](Estimator-MLP_Window).

## 💡 Idea

A temporal convolutional network (TCN) models sequences with stacked one-dimensional convolutions that are causal
(an output depends only on current and earlier inputs) and dilated (the tap spacing doubles at each level), so the
receptive field grows exponentially with depth; residual connections keep deep stacks trainable. In OpenFreqBench
this structure is used only as a fixed nonlinear expansion of a short feature sequence, followed by a fitted linear
output layer.

## 📐 Signal model

Single stationary tone $`v[n] = A\sin(2\pi f n/f_s + \phi)`$, $`f \in [40, 80]`$ Hz. The network input is the
symmetric normalised autocorrelation sequence $`r_k = \cos(k\theta)`$, $`\theta = 2\pi f s/f_s`$,
$`k = 1 \dots 16`$ ($`s = 8`$ samples at the defaults), defined in [MLP_Window](Estimator-MLP_Window).

## ⚙️ Algorithm

**Reference model (Bai, Kolter & Koltun).** A dilated causal convolution with kernel size $`K`$ and dilation $`d`$,
and the residual block built on it:

```math
(\mathbf{x} *_d \mathbf{w})[t] = \sum_{i=0}^{K-1} \mathbf{w}_i\,\mathbf{x}[t - d\,i], \qquad
\mathbf{o} = \mathrm{Activation}\bigl(\mathbf{x} + \mathcal{F}(\mathbf{x})\bigr)
```

where $`\mathcal{F}`$ contains two such convolutions with weight normalisation, ReLU and dropout, dilations follow
$`d = 2^{\ell}`$, and all weights are trained by backpropagation on labelled sequences along the time axis.

**What OpenFreqBench actually implements.**

1. Frame the last $`N`$ samples every $`H`$ samples, peak-normalise and compute $`\mathbf{r} = (r_1,\dots,r_{16})`$.
2. Lift each scalar lag to 12 channels: $`\mathbf{u}^{(0)}_k = r_k\,\mathbf{w}_{\text{in}}`$,
   $`\mathbf{w}_{\text{in}} \in \mathbb{R}^{12}`$.
3. Four residual levels $`\ell = 0,\dots,3`$ with dilation $`d = 2^{\ell} = 1, 2, 4, 8`$, three taps and left zero
   padding ($`\mathbf{u}_j = \mathbf{0}`$ for $`j < 1`$):

```math
\mathbf{u}^{(\ell+1)}_k = \mathbf{u}^{(\ell)}_k + \tanh\!\Bigl(
\mathbf{K}^{(\ell)}_0\mathbf{u}^{(\ell)}_k + \mathbf{K}^{(\ell)}_1\mathbf{u}^{(\ell)}_{k-d}
+ \mathbf{K}^{(\ell)}_2\mathbf{u}^{(\ell)}_{k-2d}\Bigr)
```

4. Take the last position, $`\mathbf{z} = \mathbf{u}^{(4)}_{16} \in \mathbb{R}^{12}`$. Its receptive field is
   $`1 + 2(1+2+4+8) = 31`$ positions, so it covers all 16 lags.
5. Readout and guard, identical to the rest of the family:

```math
\hat f = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \mathbf{z}\bigr]^{\top}\boldsymbol{\beta} + b
```

   with $`(\boldsymbol{\beta}, b)`$ from the closed-form ridge fit ($`\lambda = 10^{-5}`$) on the synthetic corpus.

Differences from the reference: frozen random weights drawn as $`\mathcal{N}(0, 1/\text{fan-in})`$; one convolution
per level instead of two; tanh inside the residual branch and no activation after the sum; no weight normalisation,
dropout or biases; "causal" refers to the lag axis; four raw lags bypass the network into the readout.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/tcn_frequency.py`, class
  `TCNFrequencyEstimator` (`DEPTH = 4`). It defines only `_weights` and `_encode` and reuses `causal_conv` from
  `temporal_cnn.py`; framing, features, calibration and guards are inherited from `RandomFeatureEstimator` in
  `f4_data_driven/_learning.py`.
- **Fitting.** Once per process and per `(fs, window_size, stride)` at the first `reset()` (measured ≈ 28 ms, cached
  afterwards). Corpus seed 197040, encoder seed 197041. Nothing is fitted per window or on benchmark data.
- **State.** Sample buffer of length $`N`$, solve countdown, held frequency and validity flag. The network keeps no
  state between frames. Time causality comes from the framing: an output uses only the $`N`$ samples already
  received (structural latency $`N-1`$).
- **Warm-up / validity.** `valid=False` (output 60 Hz) until index 511 (51.1 ms); then one new value every $`H`$
  samples, held in between; estimates outside 40–80 Hz (beyond a 20 mHz tolerance) are marked invalid.
- **Tuning parameters.** `window_size` $`N`$ (averaging length, delay, lag stride) and `hop_size` $`H`$ (refresh
  interval). Channels, depth, kernel size and seeds are not configurable.
- **Cost.** About 0.26 ms per frame in NumPy.

Measured on single frames at the defaults (our experiment): 2.10 mHz RMSE on unseen clean tones (max 13.1 mHz);
8.3 mHz standard deviation at 40 dB SNR with a −3.6 mHz bias at 59.5 Hz (encoder-free linear readout: 10.5 mHz);
−5 ± 2 mHz with 5 % third and 3 % fifth harmonic, the smallest harmonic error of the family, which is why its demo
harmonics RMSE (26 mHz) is about half that of its siblings. This is a consequence of one particular random draw
with a smaller readout norm, not of training, and should not be read as a property of TCNs. Full comparison table
in [MLP_Window](Estimator-MLP_Window).

> [!NOTE]
> **Default-configuration behaviour.** Verified by experiment on this estimator: a noise-free −2 Hz/s ramp gives a
> mean error of 59.9 mHz, close to the window-centre plus hold delay $`(N-1)/2 + (H-1)/2 = 319`$ samples (31.9 ms,
> 63.8 mHz). The ≈ 11 mHz step tail is the 40 dB noise floor of the lag features. A DC offset of 1 % / 5 % / 10 % on
> a clean 60 Hz tone gives 109 mHz / 0.55 Hz / 1.14 Hz RMSE with `valid=True`, and a pure 180 Hz tone is reported as
> about 70 Hz with `valid=True` (defects of the shared front end, see [MLP_Window](Estimator-MLP_Window)).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Deterministic, dependency-free, calibrated in milliseconds | Not a trained TCN: all convolution kernels are random |
| Lowest noise and harmonic error of the family at the defaults (by chance of the draw) | Convolves over 16 lag values, not over the waveform; the dilation structure brings no long temporal context |
| Strictly causal with explicit latency $`N-1`$ | Sensitive to DC offset; valid-looking output for out-of-band tones |
| Amplitude- and phase-invariant features | Calibrated on noise-free tones only |
| | ≈ 32 ms effective delay and staircase output at the defaults |

## 📚 References

1. **(Primary, reference architecture.)** S. Bai, J. Z. Kolter, V. Koltun, "An empirical evaluation of generic
   convolutional and recurrent networks for sequence modeling," arXiv:1803.01271, 2018.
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

![TCN_Freq on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/TCN_Freq.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 10.5 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 60.1 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 25.5 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 64.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.8 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 11.7 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 59.4 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 10.1 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 304.6 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 18.5 mHz | 97.4 % |
| `IBR_Nightmare` | 391.8 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("TCN_Freq").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method TCN_Freq --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-tcn_freq
```

---

⬅️ [GRU_Regressor](Estimator-GRU_Regressor) · [All estimators](Estimators) · [TemporalCNN](Estimator-TemporalCNN) ➡️
