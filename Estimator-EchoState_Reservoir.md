[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **EchoState_Reservoir**

# Echo State Network (Reservoir)

![registry id: EchoState_Reservoir](https://img.shields.io/badge/registry%20id-EchoState__Reservoir-1F3B64) ![family: DataDriven](https://img.shields.io/badge/family-DataDriven-245780) ![complexity: O(NL + LH²)](https://img.shields.io/badge/complexity-O%28NL%20%2B%20LH%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `ReservoirEchoStateEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/reservoir_echo.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/reservoir_echo.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512, "hop_size": 128}` |

---

> [!WARNING]
> **A real but minimal echo-state construction, not a reservoir driven by the voltage waveform.** Of the eight
> data-driven regressors this is the one whose name matches its training method: a fixed random reservoir with a
> ridge-fitted linear readout *is* how an echo state network is trained. However, the reservoir here has only
> **12 units** (156 frozen random weights), it is driven by a **16-point autocorrelation vector** of the window and
> not by the samples, its state is **reset to zero for every frame**, and the readout (16 coefficients + intercept)
> is fitted on **512 noise-free synthetic sinusoids** (40–80 Hz) generated at `reset()`. There is no dataset of
> grid signals, no washout, and no adaptation to the evaluated trace. Accuracy is essentially that of the shared
> pipeline described in [MLP_Window](Estimator-MLP_Window), and is nearly identical to that of its seven siblings.

## 💡 Idea

An echo state network (ESN) is a recurrent network in which the input and recurrent weights are generated randomly
and left untouched; if the recurrent matrix is scaled so that the state forgets its initial condition (the echo
state property), the reservoir state becomes a rich nonlinear function of the input history, and only a linear
readout has to be trained, by linear regression. OpenFreqBench applies exactly this recipe to a short feature
sequence derived from each voltage window.

## 📐 Signal model

Single stationary tone $`v[n] = A\sin(2\pi f n/f_s + \phi)`$, $`f \in [40, 80]`$ Hz. The reservoir input is the
symmetric normalised autocorrelation sequence $`r_k = \cos(k\theta)`$, $`\theta = 2\pi f s/f_s`$,
$`k = 1 \dots 16`$ ($`s = 8`$ samples at the defaults), defined in [MLP_Window](Estimator-MLP_Window).

## ⚙️ Algorithm

**Reference model (Jaeger).** With input $`\mathbf{u}(n)`$, reservoir state $`\mathbf{x}(n)`$ and output
$`\mathbf{y}(n)`$:

```math
\mathbf{x}(n+1) = f\bigl(\mathbf{W}^{\text{in}}\mathbf{u}(n+1) + \mathbf{W}\mathbf{x}(n)
+ \mathbf{W}^{\text{back}}\mathbf{y}(n)\bigr), \qquad
\mathbf{y}(n+1) = \mathbf{W}^{\text{out}}\bigl[\mathbf{u}(n+1);\ \mathbf{x}(n+1)\bigr]
```

$`\mathbf{W}^{\text{in}}`$, $`\mathbf{W}`$ and $`\mathbf{W}^{\text{back}}`$ are random and fixed, $`\mathbf{W}`$ is
scaled to obtain the echo state property, an initial washout is discarded, and only $`\mathbf{W}^{\text{out}}`$ is
computed by linear regression on the collected states. Normally $`n`$ is time and the reservoir is large and sparse.

**What OpenFreqBench actually implements.**

1. Frame the last $`N`$ samples every $`H`$ samples, peak-normalise and compute $`\mathbf{r} = (r_1,\dots,r_{16})`$.
2. Reservoir of 12 tanh units, dense, no bias, no leak, no output feedback, driven along the lag index from
   $`\mathbf{x}_0 = \mathbf{0}`$:

```math
\mathbf{x}_k = \tanh\!\bigl(\mathbf{w}^{\text{in}}\,r_k + \mathbf{W}^{\top}\mathbf{x}_{k-1}\bigr), \qquad k = 1,\dots,16
```

   $`\mathbf{w}^{\text{in}} \in \mathbb{R}^{12}`$ and $`\mathbf{W} \in \mathbb{R}^{12\times12}`$ are drawn as
   $`\mathcal{N}(0, 1/\text{fan-in})`$, and $`\mathbf{W}`$ is then rescaled so that its largest singular value is 0.9:

```math
\mathbf{W} \leftarrow 0.9\,\frac{\mathbf{W}}{\lVert\mathbf{W}\rVert_2}
```

   This bounds the spectral norm, not the spectral radius, which is the sufficient (contractive) condition for the
   echo state property with tanh units.
3. Keep only the final state $`\mathbf{x}_{16}`$; there is no washout and no collection of intermediate states.
4. Readout (input-to-output connections are present through four raw lags) and guard:

```math
\hat f = \bigl[r_1,\ r_5,\ r_9,\ r_{13},\ \mathbf{x}_{16}\bigr]^{\top}\boldsymbol{\beta} + b
```

   with $`(\boldsymbol{\beta}, b)`$ from the closed-form ridge fit ($`\lambda = 10^{-5}`$) on the synthetic corpus.

Differences from the reference: the reservoir runs over 16 lag values instead of the sample stream; state is not
carried between frames, so there is no fading memory of the signal; 12 dense units instead of a large sparse
reservoir; one training state per calibration tone.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/reservoir_echo.py`, class
  `ReservoirEchoStateEstimator`. It defines only `_weights` and `_encode`; framing, features, calibration and guards
  are inherited from `RandomFeatureEstimator` in `f4_data_driven/_learning.py`.
- **Fitting.** Once per process and per `(fs, window_size, stride)` at the first `reset()` (measured ≈ 11 ms, cached
  afterwards). Corpus seed 197040, encoder seed 197041. Nothing is fitted per window or on benchmark data.
- **State.** Sample buffer of length $`N`$, solve countdown, held frequency and validity flag. The reservoir state
  is a local variable of `_encode`.
- **Warm-up / validity.** `valid=False` (output 60 Hz) until index 511 (51.1 ms); then one new value every $`H`$
  samples, held in between; estimates outside 40–80 Hz (beyond a 20 mHz tolerance) are marked invalid.
- **Tuning parameters.** `window_size` $`N`$ (averaging length, delay, lag stride) and `hop_size` $`H`$ (refresh
  interval). Reservoir size, the 0.9 scaling, the ridge constant and the seeds are not configurable.
- **Cost.** About 0.2 ms per frame in NumPy.

Measured on single frames at the defaults (our experiment): 1.45 mHz RMSE on unseen clean tones (max 11.2 mHz);
10.4 mHz standard deviation at 40 dB SNR, the same as the encoder-free linear readout (10.5 mHz); +17 ± 19 mHz
(phase-dependent) with 5 % third and 3 % fifth harmonic. Full comparison table in
[MLP_Window](Estimator-MLP_Window).

> [!NOTE]
> **Default-configuration behaviour.** Ramp error ≈ 65 mHz = window-centre plus hold delay
> ($`(N-1)/2 + (H-1)/2 = 319`$ samples, 31.9 ms) times 2 Hz/s; step tail ≈ 13 mHz = noise floor of the lag features
> at 40 dB; harmonics ≈ 41 mHz = harmonic bias plus a ≈ 30 mHz noise term at 30 dB SNR. All three come from the
> shared framing and front end (verified by experiment, see [MLP_Window](Estimator-MLP_Window)), as do the DC-offset
> sensitivity and the valid-looking response to out-of-band tones (single-frame check here: a 10 % DC offset gives
> errors of order 1 Hz).

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
| --- | --- |
| Name and training method agree: fixed reservoir, ridge readout | Reservoir sees 16 lag values per frame, not the waveform; no memory across frames |
| Deterministic, dependency-free, fastest calibration of the family | 12 units only; calibrated on noise-free tones |
| About 1.5 mHz error on clean tones in 40–80 Hz | Same noise floor as a plain linear readout of the lags |
| Strictly causal with explicit latency $`N-1`$ | Sensitive to DC offset; valid-looking output for out-of-band tones |
| Contractive reservoir: bounded, well-conditioned state | ≈ 32 ms effective delay and staircase output at the defaults |

## 📚 References

1. **(Primary.)** H. Jaeger, "The 'echo state' approach to analysing and training recurrent neural networks," GMD
   Report 148, 2001.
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

![EchoState_Reservoir on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/EchoState_Reservoir.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 12.6 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 65.0 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 41.4 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 73.6 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.6 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 15.4 mHz | 97.4 % |
| `G2_E6_Freq_Step_60_to_59p5` | 60.4 mHz | 97.4 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 12.0 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 345.4 mHz | 97.4 % |
| `G3_E14_Noise_Harmonics` | 22.2 mHz | 97.4 % |
| `IBR_Nightmare` | 464.3 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("EchoState_Reservoir").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method EchoState_Reservoir --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-echostate_reservoir
```

---

⬅️ [Transformer_Freq](Estimator-Transformer_Freq) · [All estimators](Estimators) · [Koopman_RKDPMU](Estimator-Koopman_RKDPMU) ➡️
