[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **BiLSTM_Regressor**

# Bidirectional LSTM Regressor

![registry id: BiLSTM_Regressor](https://img.shields.io/badge/registry%20id-BiLSTM__Regressor-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + LH²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20LH%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `BiLSTMRegressorEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/bilstm_regressor.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/bilstm_regressor.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **This is not a trained bidirectional LSTM.** `BiLSTM_Regressor` runs two LSTM cells with **random, frozen**
> weights (1248 in total, fixed seed, no biases, never trained) over a 16-point autocorrelation vector of the voltage
> window, one in increasing and one in decreasing lag order, and fits only a **linear readout (28 coefficients +
> intercept) by ridge regression** on 512 noise-free synthetic sinusoids (40–80 Hz) generated at `reset()`. There is
> no dataset, no gradient training, no weights file and no PyTorch dependency. "Bidirectional" refers to the lag
> axis inside one already-acquired window; it does not use future samples. Accuracy is essentially that of the
> shared pipeline described in [MLP_Window](Estimator-MLP_Window).

## 💡 Idea

A bidirectional LSTM reads a sequence once forwards and once backwards and combines both hidden states, so that
each output can depend on past and future context. Applied to streaming frequency estimation this normally raises a
causality question, because the backward pass needs samples that have not arrived yet. OpenFreqBench avoids the
question by running both passes over a feature sequence computed from the current complete window.

## 📐 Signal model

Single stationary tone $`v[n] = A\sin(2\pi f n/f_s + \phi)`$, $`f \in [40, 80]`$ Hz. The network input is the
symmetric normalised autocorrelation sequence $`r_k = \cos(k\theta)`$, $`\theta = 2\pi f s/f_s`$,
$`k = 1 \dots 16`$ ($`s = 8`$ samples at the defaults), defined in [MLP_Window](Estimator-MLP_Window).

## ⚙️ Algorithm

**Reference model.** With the LSTM cell $`(\mathbf{h}_t, \mathbf{c}_t) = \mathrm{LSTM}(\mathbf{x}_t, \mathbf{h}_{t-1}, \mathbf{c}_{t-1})`$ (gate equations in [LSTM_Regressor](Estimator-LSTM_Regressor)), a bidirectional layer uses two
independent parameter sets:

```math
\overrightarrow{\mathbf{h}}_t = \overrightarrow{\mathrm{LSTM}}(\mathbf{x}_t, \overrightarrow{\mathbf{h}}_{t-1}), \qquad
\overleftarrow{\mathbf{h}}_t = \overleftarrow{\mathrm{LSTM}}(\mathbf{x}_t, \overleftarrow{\mathbf{h}}_{t+1}), \qquad
\mathbf{y}_t = \mathbf{W}_y\bigl[\overrightarrow{\mathbf{h}}_t;\ \overleftarrow{\mathbf{h}}_t\bigr] + \mathbf{b}_y
```

All weights are trained jointly by backpropagation through time.

**What OpenFreqBench actually implements.**

1. Frame the last $`N`$ samples every $`H`$ samples, peak-normalise and compute $`\mathbf{r} = (r_1,\dots,r_{16})`$.
2. Forward cell: 16 steps over $`r_1, r_2, \dots, r_{16}`$; keep the final state
   $`\overrightarrow{\mathbf{h}} \in \mathbb{R}^{12}`$.
3. Backward cell (separate random weights): 16 steps over $`r_{16}, r_{15}, \dots, r_1`$; keep the final state
   $`\overleftarrow{\mathbf{h}} \in \mathbb{R}^{12}`$.
4. Readout over 4 raw lags and both states:

```math
\hat f = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \overrightarrow{\mathbf{h}},\ \overleftarrow{\mathbf{h}}\bigr]^{\top}
\boldsymbol{\beta} + b, \qquad \boldsymbol{\beta} \in \mathbb{R}^{28}
```

   with $`(\boldsymbol{\beta}, b)`$ from the closed-form ridge fit ($`\lambda = 10^{-5}`$) on the synthetic corpus.

Both cells are the frozen, bias-free, hidden-size-12 cell of `LSTM_Regressor`. Their weights are drawn consecutively
from the same generator (encoder seed 197041), so the forward cell is numerically identical to the one in
`LSTM_Regressor` and the backward cell is a second independent draw. Differences from the reference: nothing but
the readout is fitted; only the two end states are used rather than a per-step concatenation; the sequence axis is
lag, not time.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/bilstm_regressor.py`, class
  `BiLSTMRegressorEstimator`, a subclass of `LSTMRegressorEstimator` that overrides `_weights` (two draws) and
  `_encode` (forward pass, pass over `lags[:, ::-1]`, concatenation). Everything else is inherited from
  `RandomFeatureEstimator` in `f4_data_driven/_learning.py`.
- **Causality.** The module docstring states "Bidirectional LSTM restricted to the current complete voltage frame".
  The estimate is published only when the $`N`$-th sample of the frame has arrived, so the declared structural
  latency $`N-1`$ is correct and no look-ahead exists. The backward pass is causal for the same reason.
- **Fitting.** Once per process and per `(fs, window_size, stride)` at the first `reset()` (measured ≈ 60 ms,
  cached afterwards). 29 fitted numbers; this is the only member of the family with 28 instead of 16 features.
- **State.** Sample buffer of length $`N`$, solve countdown, held frequency and validity flag. No LSTM state
  persists between frames.
- **Warm-up / validity.** `valid=False` (output 60 Hz) until index 511 (51.1 ms); then one new value every $`H`$
  samples, held in between; estimates outside 40–80 Hz are marked invalid.
- **Tuning parameters.** `window_size` $`N`$ (averaging length, delay, lag stride) and `hop_size` $`H`$ (refresh
  interval). Nothing about the network is configurable.
- **Cost.** About 1.6 ms per frame in NumPy, the highest of the family (two 16-step recurrences).

Measured on single frames at the defaults (our experiment): 1.36 mHz RMSE on unseen clean tones (max 9.7 mHz);
10.4 mHz standard deviation at 40 dB SNR; +27 ± 17 mHz (phase-dependent) with 5 % third and 3 % fifth harmonic.
The second direction therefore changes the clean-tone fit by about 0.1 mHz relative to `LSTM_Regressor` and does not
change the noise floor. Full comparison table in [MLP_Window](Estimator-MLP_Window).

> [!NOTE]
> **Default-configuration behaviour.** Ramp error ≈ 66 mHz = window-centre plus hold delay (319 samples, 31.9 ms)
> times 2 Hz/s; step tail ≈ 12 mHz = noise floor of the lag features at 40 dB. Both come from the shared framing
> and front end (verified by experiment, see [MLP_Window](Estimator-MLP_Window)), as do the DC-offset sensitivity
> and the valid-looking response to out-of-band tones (single-frame check here: a 10 % DC offset gives errors of
> order 1 Hz).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Causal despite the name: both passes stay inside the acquired window | Not a trained BiLSTM; both cells are random and untrained |
| Deterministic, dependency-free, calibrated in milliseconds | Indistinguishable in accuracy from `LSTM_Regressor`; the extra direction adds cost only |
| About 1.4 mHz error on clean tones in 40–80 Hz | Calibrated on noise-free tones only; biased by harmonics and DC offset |
| Amplitude- and phase-invariant features | ≈ 32 ms effective delay and staircase output at the defaults |

## 📚 References

1. **(Primary, reference cell.)** S. Hochreiter, J. Schmidhuber, "Long short-term memory," Neural Computation,
   vol. 9, no. 8, 1997. No reference for the bidirectional arrangement is cited in the source, and none is in the
   project's vetted list, so none is given here.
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

![BiLSTM_Regressor on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/BiLSTM_Regressor.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 12.0 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 66.1 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 48.2 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 86.8 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.3 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 15.7 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 60.4 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 12.6 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 352.9 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 35.9 mHz | 97.4 % |
| `IBR_Nightmare` | 484.4 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("BiLSTM_Regressor").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method BiLSTM_Regressor --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-bilstm_regressor
```

---

⬅️ [LSTM_Regressor](Estimator-LSTM_Regressor) · [All estimators](Estimators) · [GRU_Regressor](Estimator-GRU_Regressor) ➡️
