[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **GRU_Regressor**

# GRU Regressor

![registry id: GRU_Regressor](https://img.shields.io/badge/registry%20id-GRU__Regressor-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + LH²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20LH%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `GRURegressorEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/gru_regressor.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/gru_regressor.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **This is not a trained GRU.** `GRU_Regressor` runs a GRU cell whose 468 weights are **random and frozen** (fixed
> seed, no biases, never trained) over a 16-point autocorrelation vector of the voltage window, and fits only a
> **linear readout (16 coefficients + intercept) by ridge regression** on 512 noise-free synthetic sinusoids
> (40–80 Hz) generated at `reset()`. There is no dataset, no backpropagation, no weights file and no PyTorch
> dependency. The recurrence runs over the *lag index* inside one window; no hidden state is carried between
> outputs. Accuracy is essentially that of the shared pipeline described in [MLP_Window](Estimator-MLP_Window).

## 💡 Idea

The gated recurrent unit (GRU) is a recurrent cell with two gates (reset and update) and no separate memory cell,
giving behaviour similar to an LSTM with fewer parameters. In OpenFreqBench the GRU serves only as a fixed nonlinear
expansion of a short feature sequence; learning is confined to a linear output layer.

## 📐 Signal model

Single stationary tone $`v[n] = A\sin(2\pi f n/f_s + \phi)`$, $`f \in [40, 80]`$ Hz. The cell input is the symmetric
normalised autocorrelation sequence $`r_k = \cos(k\theta)`$, $`\theta = 2\pi f s/f_s`$, $`k = 1 \dots 16`$
($`s = 8`$ samples at the defaults), defined in [MLP_Window](Estimator-MLP_Window).

## ⚙️ Algorithm

**Reference model (Cho et al.).** For input $`\mathbf{x}_t`$:

```math
\begin{aligned}
\mathbf{r}_t &= \sigma(\mathbf{W}_r\mathbf{x}_t + \mathbf{U}_r\mathbf{h}_{t-1}), \qquad
\mathbf{z}_t = \sigma(\mathbf{W}_z\mathbf{x}_t + \mathbf{U}_z\mathbf{h}_{t-1}),\\
\tilde{\mathbf{h}}_t &= \tanh\!\bigl(\mathbf{W}_n\mathbf{x}_t + \mathbf{U}_n(\mathbf{r}_t \odot \mathbf{h}_{t-1})\bigr),\\
\mathbf{h}_t &= \mathbf{z}_t \odot \mathbf{h}_{t-1} + (1 - \mathbf{z}_t) \odot \tilde{\mathbf{h}}_t
\end{aligned}
```

In a trained regressor $`t`$ is time, the state persists along the signal, and all weights are learned from
labelled waveforms.

**What OpenFreqBench actually implements.**

1. Frame the last $`N`$ samples every $`H`$ samples, peak-normalise and compute $`\mathbf{r} = (r_1,\dots,r_{16})`$
   (shared front end; the symbol $`r_k`$ below is the lag feature, not the reset gate).
2. Run the cell for 16 steps with scalar input $`x_k = r_k`$, hidden size 12, $`\mathbf{h}_0 = \mathbf{0}`$, no
   biases, weights drawn once as $`\mathcal{N}(0, 1/\text{fan-in})`$: input weights $`1 \times 36`$, recurrent
   weights $`12 \times 36`$ (columns ordered reset, update, candidate). The candidate uses the variant in which the
   reset gate multiplies the *projected* state:

```math
\tilde{\mathbf{h}}_k = \tanh\!\bigl(\mathbf{w}_n x_k + \mathbf{r}_k \odot (\mathbf{U}_n\mathbf{h}_{k-1})\bigr)
```

3. Keep only the final state $`\mathbf{h}_{16} \in \mathbb{R}^{12}`$.
4. Readout and guard, identical to the rest of the family:

```math
\hat f = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \mathbf{h}_{16}\bigr]^{\top}\boldsymbol{\beta} + b
```

   with $`(\boldsymbol{\beta}, b)`$ from the closed-form ridge fit ($`\lambda = 10^{-5}`$) on the synthetic corpus.

Differences from the reference: frozen random weights; no biases; reset gate applied after the recurrent projection;
sequence axis is lag, not time; state reset for every frame; four raw lags bypass the cell into the readout.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/gru_regressor.py`, class
  `GRURegressorEstimator`. It defines only `_weights` and `_encode`; framing, features, calibration and guards are
  inherited from `RandomFeatureEstimator` in `f4_data_driven/_learning.py`.
- **Fitting.** Once per process and per `(fs, window_size, stride)` at the first `reset()` (measured ≈ 26 ms, cached
  afterwards). Corpus seed 197040, encoder seed 197041. Nothing is fitted per window or on benchmark data.
- **State.** Sample buffer of length $`N`$, solve countdown, held frequency and validity flag. The GRU state is a
  local variable of `_encode`.
- **Warm-up / validity.** `valid=False` (output 60 Hz) until index 511 (51.1 ms); then one new value every $`H`$
  samples, held in between; estimates outside 40–80 Hz (beyond a 20 mHz tolerance) are marked invalid.
- **Tuning parameters.** `window_size` $`N`$ (averaging length, delay, lag stride) and `hop_size` $`H`$ (refresh
  interval). Hidden size and seeds are not configurable.
- **Relation to `PI_GRU`.** That estimator lives in the same folder but has its own implementation and page; it does
  not derive from this class.
- **Cost.** About 0.7 ms per frame in NumPy.

Measured on single frames at the defaults (our experiment): 0.86 mHz RMSE on unseen clean tones (max 4.6 mHz), the
best clean-tone fit of the family; 9.6 mHz standard deviation at 40 dB SNR (encoder-free linear readout: 10.5 mHz);
+20 ± 24 mHz (phase-dependent) with 5 % third and 3 % fifth harmonic. These differences are a consequence of one
particular random draw, not of training, and should not be read as a property of GRUs. Full comparison table in
[MLP_Window](Estimator-MLP_Window).

> [!NOTE]
> **Default-configuration behaviour.** Verified by experiment on this estimator: a noise-free −2 Hz/s ramp gives a
> mean error of 64.4 mHz, matching the window-centre plus hold delay $`(N-1)/2 + (H-1)/2 = 319`$ samples (31.9 ms,
> 63.8 mHz). The ≈ 12 mHz step tail is the 40 dB noise floor of the lag features. A DC offset of 1 % / 5 % / 10 % on
> a clean 60 Hz tone gives 130 mHz / 0.67 Hz / 1.46 Hz RMSE with `valid=True`, and a pure 180 Hz tone is reported as
> about 74 Hz with `valid=True` (defects of the shared front end, see [MLP_Window](Estimator-MLP_Window)).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Deterministic, dependency-free, calibrated in milliseconds | Not a trained GRU: gates are random and untrained |
| Below 1 mHz RMSE on clean tones in 40–80 Hz | No temporal memory across frames |
| Strictly causal with explicit latency $`N-1`$ | Noise floor set by the lag features, not by the cell |
| Amplitude- and phase-invariant features | Sensitive to DC offset; valid-looking output for out-of-band tones |
| | ≈ 32 ms effective delay and staircase output at the defaults |

## 📚 References

1. **(Primary, reference architecture.)** K. Cho et al., "Learning phrase representations using RNN encoder-decoder
   for statistical machine translation," EMNLP, 2014.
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

![GRU_Regressor on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/GRU_Regressor.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 12.2 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 65.9 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 41.8 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 61.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.3 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 14.1 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 60.3 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 13.0 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 337.8 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 17.0 mHz | 97.4 % |
| `IBR_Nightmare` | 435.1 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("GRU_Regressor").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method GRU_Regressor --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-gru_regressor
```

---

⬅️ [BiLSTM_Regressor](Estimator-BiLSTM_Regressor) · [All estimators](Estimators) · [TCN_Freq](Estimator-TCN_Freq) ➡️
