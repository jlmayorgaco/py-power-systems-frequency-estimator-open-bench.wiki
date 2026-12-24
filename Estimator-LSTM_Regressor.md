[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **LSTM_Regressor**

# LSTM Regressor

![registry id: LSTM_Regressor](https://img.shields.io/badge/registry%20id-LSTM__Regressor-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + LH²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20LH%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `LSTMRegressorEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/lstm_regressor.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/lstm_regressor.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **This is not a trained LSTM.** `LSTM_Regressor` runs an LSTM cell whose 624 weights are **random and frozen**
> (fixed seed, no biases, never trained) over a 16-point autocorrelation vector of the voltage window, and fits only
> a **linear readout (16 coefficients + intercept) by ridge regression** on 512 noise-free synthetic sinusoids
> (40–80 Hz) generated at `reset()`. There is no dataset, no backpropagation through time, no weights file and no
> PyTorch dependency. The recurrence runs over the *lag index* inside one window, not over time: no hidden state is
> carried from one output to the next. Accuracy is essentially that of the shared pipeline described in
> [MLP_Window](Estimator-MLP_Window).

## 💡 Idea

A long short-term memory (LSTM) network processes a sequence with a gated memory cell that can retain information
over many steps, which makes it a common choice for regressing a slowly varying quantity such as frequency from a
sample stream. In OpenFreqBench the LSTM is used only as a fixed nonlinear expansion of a short feature sequence;
the learning is confined to a linear output layer.

## 📐 Signal model

As for the whole family, the estimator is calibrated for a single stationary tone
$`v[n] = A\sin(2\pi f n/f_s + \phi)`$ with $`f \in [40, 80]`$ Hz. The LSTM input is not the voltage but the
symmetric normalised autocorrelation sequence $`r_k = \cos(k\theta)`$, $`\theta = 2\pi f s/f_s`$, $`k = 1 \dots 16`$
(lag stride $`s = 8`$ samples at the defaults). Its definition and exactness for a sinusoid are given in
[MLP_Window](Estimator-MLP_Window).

## ⚙️ Algorithm

**Reference model (Hochreiter & Schmidhuber, with forget gate).** For input $`\mathbf{x}_t`$:

```math
\begin{aligned}
\mathbf{i}_t &= \sigma(\mathbf{W}_i\mathbf{x}_t + \mathbf{U}_i\mathbf{h}_{t-1} + \mathbf{b}_i), &
\mathbf{f}_t &= \sigma(\mathbf{W}_f\mathbf{x}_t + \mathbf{U}_f\mathbf{h}_{t-1} + \mathbf{b}_f),\\
\mathbf{o}_t &= \sigma(\mathbf{W}_o\mathbf{x}_t + \mathbf{U}_o\mathbf{h}_{t-1} + \mathbf{b}_o), &
\mathbf{g}_t &= \tanh(\mathbf{W}_g\mathbf{x}_t + \mathbf{U}_g\mathbf{h}_{t-1} + \mathbf{b}_g),\\
\mathbf{c}_t &= \mathbf{f}_t \odot \mathbf{c}_{t-1} + \mathbf{i}_t \odot \mathbf{g}_t, &
\mathbf{h}_t &= \mathbf{o}_t \odot \tanh(\mathbf{c}_t)
\end{aligned}
```

In a trained regressor $`t`$ is time, the state persists along the signal, and all weights are learned by
backpropagation through time on labelled waveforms.

**What OpenFreqBench actually implements.**

1. Frame the last $`N`$ samples every $`H`$ samples, peak-normalise, and compute $`\mathbf{r} = (r_1,\dots,r_{16})`$
   (shared front end).
2. Run the cell above for 16 steps with scalar input $`x_k = r_k`$, hidden size 12, all biases zero,
   $`\mathbf{h}_0 = \mathbf{c}_0 = \mathbf{0}`$, and weights drawn once as $`\mathcal{N}(0, 1/\text{fan-in})`$:
   input weights $`1 \times 48`$, recurrent weights $`12 \times 48`$ (columns ordered input, forget, output,
   candidate). The sigmoid is evaluated as $`\tfrac12 + \tfrac12\tanh(x/2)`$.
3. Keep only the final hidden state $`\mathbf{z} = \mathbf{h}_{16} \in \mathbb{R}^{12}`$.
4. Readout and guard, identical to the rest of the family:

```math
\hat f = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \mathbf{h}_{16}\bigr]^{\top}\boldsymbol{\beta} + b
```

   with $`(\boldsymbol{\beta}, b)`$ from the closed-form ridge fit ($`\lambda = 10^{-5}`$) on the synthetic corpus.

Differences from the reference: frozen random weights; no biases (hence no forget-gate bias); sequence axis is lag,
not time; state reset for every frame; a single layer; four raw lags bypass the cell into the readout.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/lstm_regressor.py`, class
  `LSTMRegressorEstimator`. It defines only `_weights` and `_encode`; framing, features, calibration and guards are
  inherited from `RandomFeatureEstimator` in `f4_data_driven/_learning.py`.
- **Fitting.** Once per process and per `(fs, window_size, stride)`, at the first `reset()` (measured ≈ 60 ms,
  cached afterwards). Corpus seed 197040, encoder seed 197041. Nothing is fitted per window or on benchmark data.
- **State.** Sample buffer of length $`N`$, solve countdown, held frequency and validity flag. The LSTM state
  $`(\mathbf{h}, \mathbf{c})`$ is a local variable of `_encode` and does not survive the frame.
- **Warm-up / validity.** `valid=False` (output 60 Hz) until $`N`$ samples are buffered (index 511, 51.1 ms);
  afterwards a new value every $`H`$ samples, held in between. Estimates outside 40–80 Hz (beyond a 20 mHz
  tolerance) are marked invalid.
- **Tuning parameters.** `window_size` $`N`$ sets averaging length, delay and lag stride; `hop_size` $`H`$ sets the
  refresh interval. Hidden size, depth and seeds are not configurable (unknown keys raise `ValueError`).
- **Cost.** About 0.5 ms per frame in NumPy (16 cell steps), i.e. one solve per 12.8 ms of signal at the defaults.

Measured on single frames at the defaults (our experiment): 1.49 mHz RMSE on unseen clean tones (max 10.8 mHz);
10.4 mHz standard deviation at 40 dB SNR, the same as the encoder-free linear readout (10.5 mHz); +20 ± 16 mHz
(phase-dependent) with 5 % third and 3 % fifth harmonic. The comparison table for all eight models is in
[MLP_Window](Estimator-MLP_Window).

> [!NOTE]
> **Default-configuration behaviour.** The ≈ 66 mHz ramp error is the window-centre plus hold delay
> ($`(N-1)/2 + (H-1)/2 = 319`$ samples = 31.9 ms, i.e. 63.8 mHz at −2 Hz/s; verified on a noise-free ramp for
> other members of the family, which share the framing code). The ≈ 12 mHz step tail is the 40 dB noise floor of
> the lag features. Neither is related to the LSTM. The DC-offset sensitivity and the valid-looking response to
> out-of-band tones documented in [MLP_Window](Estimator-MLP_Window) apply here as well (single-frame check:
> a 10 % DC offset gives errors of order 1 Hz).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Deterministic, dependency-free, calibrated in milliseconds | Not a trained LSTM: gates are random and untrained |
| About 1.5 mHz error on clean tones in 40–80 Hz | No temporal memory across frames; the recurrence adds no tracking ability |
| Strictly causal with explicit latency $`N-1`$ | Same noise floor as a plain linear readout of the lags |
| Amplitude- and phase-invariant features | Calibrated on noise-free tones only; biased by harmonics and DC offset |
| | ≈ 32 ms effective delay and staircase output at the defaults |

## 📚 References

1. **(Primary, reference architecture.)** S. Hochreiter, J. Schmidhuber, "Long short-term memory," Neural
   Computation, vol. 9, no. 8, 1997.
2. H. Jaeger, "The 'echo state' approach to analysing and training recurrent neural networks," GMD Report 148, 2001
   (fixed random recurrent network with a regression-fitted linear readout, which is what is implemented).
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

![LSTM_Regressor on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/LSTM_Regressor.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 12.1 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 65.9 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 42.9 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 81.8 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.3 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 15.6 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 60.4 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 12.7 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 350.1 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 30.7 mHz | 97.4 % |
| `IBR_Nightmare` | 476.7 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("LSTM_Regressor").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method LSTM_Regressor --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-lstm_regressor
```

---

⬅️ [MLP_Window](Estimator-MLP_Window) · [All estimators](Estimators) · [BiLSTM_Regressor](Estimator-BiLSTM_Regressor) ➡️
