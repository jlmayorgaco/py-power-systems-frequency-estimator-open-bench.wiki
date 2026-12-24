[🏠 Home](Home) › [Estimators](Estimators) › 🤖 Data-driven methods › **PI_GRU**

# Physics-Informed GRU

![registry id: PI_GRU](https://img.shields.io/badge/registry%20id-PI__GRU-1F3B64) ![family: Data-Driven](https://img.shields.io/badge/family-Data--Driven-245780) ![complexity: O(H²)](https://img.shields.io/badge/complexity-O%28H%C2%B2%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 100 samples · 10.0 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-100%20samples%20%C2%B7%2010.0%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `PIGRUEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f4_data_driven/pi_gru.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f4_data_driven/pi_gru.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 100, "hop_size": 1, "hidden_dim": 128, "num_layers": 2, "weights_path": "legacy_sgsma/pi_gru_pmu.pt"}` |

---

> [!WARNING]
> **This estimator does nothing unless PyTorch and an external checkpoint are both present.**
>
> - **Stub mode** (PyTorch missing, or the weights file not found): every call returns
>   $`f_0`$ = 60 Hz with `valid = False`. No network is evaluated and nothing is scored.
>   A base install is in this mode: PyTorch is not listed in `pyproject.toml`, and the checkpoint
>   `legacy_sgsma/pi_gru_pmu.pt` is **not** in the source snapshot of `main` examined for this page.
> - **Checkpoint mode:** a fixed, pre-trained network is run. The package contains no training
>   code, no loss function and no dataset; the project's own model inventory records
>   "Training seed, split, license and training procedure unknown" and "training scaling unknown".
> - **"Physics-informed" cannot be verified from this repository.** The inference path is a plain
>   Conv1d → GRU → attention → linear regressor with no physical constraint. Any physics term
>   would have been part of the unshipped training loss.
> - The published coverage matrix scores it at ≈ 0.55–0.84 Hz RMSE, including 0.55 Hz on a pure
>   60 Hz tone, where the constant `Baseline_Passthrough` scores 0. Those rows come from a run with
>   PyTorch and the checkpoint supplied separately; they cannot be reproduced from a base install.

## 💡 Idea

Treat frequency estimation as sequence regression: a recurrent network reads the most recent
voltage samples and outputs the deviation from nominal frequency. A gated recurrent unit (GRU)
summarises the window sample by sample, an attention layer weights the time steps, and a small
head maps the result to a scalar. "Physics-informed" training would add to the regression loss a
penalty for violating a known signal relation; whether and how that was done for this checkpoint
is not documented in the code.

## 📐 Signal model

No explicit signal model is used at inference. With $`\mathbf v_n`$ the last $`N`$ raw samples
(no scaling, no mean removal, cast to 32-bit floats),

```math
\mathbf v_n = \big[\, v[n-N+1],\ \dots,\ v[n] \,\big], \qquad
\hat f[n] = 60 + g_\theta(\mathbf v_n)
```

where $`g_\theta`$ is the network and $`\theta`$ the checkpoint weights. The constant 60 is
hard-coded in the network's forward pass; it does not follow the estimator's nominal frequency.
At the defaults $`N = 100`$ samples = 10 ms, i.e. 0.6 of a 60 Hz cycle.

## ⚙️ Algorithm

Network evaluated in checkpoint mode (hidden size $`H = 128`$):

1. **Convolutional front end:** `Conv1d(1 → 32, kernel 5, padding 2)`, GELU, `BatchNorm1d(32)`
   (running statistics, evaluation mode). Output: $`N`$ feature vectors of size 32.
2. **Recurrent encoder:** unidirectional GRU, 2 layers, hidden size $`H`$ (dropout 0.2 between
   layers is inactive in evaluation mode). Output: $`\mathbf h_1, \dots, \mathbf h_N`$.
3. **Attention pooling:** a score per time step, normalised over the window:

   ```math
   \alpha_t = \operatorname{softmax}_t\!\big( \mathbf w_2^{T} \tanh(\mathbf W_1 \mathbf h_t + \mathbf b_1) + b_2 \big),
   \qquad \mathbf c = \sum_{t=1}^{N} \alpha_t\, \mathbf h_t
   ```

   with $`\mathbf W_1 \in \mathbb R^{H/2 \times H}`$.
4. **Frequency head:** `Linear(H → 64)`, GELU, `Linear(64 → 1)` gives $`\Delta f`$;
   $`\hat f = 60 + \Delta f`$.

The GRU is re-run over the whole window at every inference; its hidden state is not carried from
one call to the next.

```mermaid
flowchart LR
  A["v[n]"] --> B["FIFO, last N = 100 samples"]
  B --> C{"torch importable<br/>and weights loaded?"}
  C -- no --> S["STUB: 60 Hz, valid = False"]
  C -- yes --> D["Conv1d + GELU + BatchNorm"]
  D --> E["GRU, 2 layers, H = 128"]
  E --> F["Attention pooling"]
  F --> G["Linear head → Δf"]
  G --> H["f̂ = 60 + Δf, held for hop_size"]
```

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f4_data_driven/pi_gru.py`, class `PIGRUEstimator`.
The docstring says only "Ported from legacy_sgsma/pigru_model.py"; that file is not in the snapshot.

- **State:** FIFO of the last `window_size` samples, the held estimate `_f_est`, a hop countdown,
  the flag `is_valid`, and (checkpoint mode only) the network.
- **What `reset()` does:**
  1. Tries `import torch`. On `ImportError` it warns "PyTorch not installed. PI-GRU estimator
     running in STUB mode." and leaves `is_valid = False`; no model object exists.
  2. Otherwise builds the architecture and tests `os.path.exists(weights_path)`. The default
     `legacy_sgsma/pi_gru_pmu.pt` is a **relative** path, resolved against the current working
     directory. If absent: warning "weights not found … Running in STUB mode", `is_valid = False`
     (the randomly initialised network is never evaluated).
  3. If present: `torch.load(..., weights_only=True)` on CPU, four `fc_amp.*` tensors (an amplitude
     head in the training checkpoint) are dropped, all tensors must be finite, and
     `load_state_dict(strict=True)` must succeed. Only then `is_valid = True`.
- **What `update()` does:** appends the sample; returns (`_f_est`, `valid = False`) while the buffer
  is short **or** `is_valid` is false. In stub mode `_f_est` is never changed from 60 Hz.
  In checkpoint mode one inference is run every `hop_size` samples and held in between.
- **Latency:** the first valid output is at sample index $`N-1`$ (99); `structural_latency_samples()`
  returns $`N`$ (100), one more than the window-based estimators report for the same situation.
- **Input checks:** none. A non-finite sample is stored in the buffer and reaches the network.
- **Tuning parameters:** `window_size` (context length; the network accepts any length, but the
  checkpoint was archived with 100) and `hidden_dim` ($`H`$; any value other than the checkpoint's
  128 makes the strict load fail). Neither can be tuned meaningfully without retraining, and no
  training path exists in the package.
- **Coverage-matrix run:** the matrix runner (`application/matrix.py`) overrides the configuration
  to `window_size = 100`, `hop_size = 100` (one inference per 10 ms, held), takes the checkpoint
  from `--weights`, and records "missing PI-GRU weights" or "missing optional PI-GRU runtime"
  instead of a score when either is absent. A SHA-256 for the expected checkpoint is pinned in
  `application/checkpoint_probe.py`, whose docstring states that availability "does not authorize scoring".

> [!NOTE]
> **Default-configuration behaviour (verified by experiment).** In the environment used for the demo
> figure PyTorch is not installed. Feeding 300 samples to a default instance returned the single
> pair (60.0 Hz, `valid = False`) every time, with `is_valid = False` and no model attribute. The
> demo therefore shows no estimate and its RMSE is undefined; this is the stub path working as
> written, not a numerical failure. The checkpoint path could not be exercised here (no PyTorch,
> no weights file), so the coverage-matrix figures above are quoted, not reproduced. `STATUS.md`
> on `main` still lists the estimator as "Stub — Returns f_nom, valid=False".

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Fails safe: without runtime or weights it reports `valid = False` rather than a fabricated estimate | Not usable from a base install; needs PyTorch and a checkpoint that is not in the source tree |
| Checkpoint loading is strict (`weights_only`, finite-value check, exact key/shape match) | Training data, split, seed, scaling and loss are undocumented; results are not reproducible end to end |
| Short context (10 ms) and causal, unidirectional encoder | Published scores (≈ 0.55–0.84 Hz RMSE) are worse than a constant 60 Hz on steady-state scenarios |
| | No physics constraint in the inference code; the "PI" in the name is unverified |
| | Raw, unnormalised input; output offset hard-coded to 60 Hz; no guard against non-finite samples |
| | Full GRU pass over the window at every inference (costly at `hop_size` = 1) |

## 📚 References

The source file cites no publication. The items below are background for the building blocks.

1. **Primary (background, GRU):** K. Cho et al., "Learning phrase representations using RNN
   encoder-decoder for statistical machine translation," EMNLP, 2014.
2. M. Raissi, P. Perdikaris, G. E. Karniadakis, "Physics-informed neural networks: A deep learning
   framework for solving forward and inverse problems involving nonlinear partial differential
   equations," Journal of Computational Physics, vol. 378, 2019 (the general concept the name refers to).
3. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency
   Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE,
   doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `100` | `100`, `128`, `256`, `512` | Input context window (samples). |
| `hidden_dim` | `128` | `32`, `64`, `128`, `256` | GRU hidden state dimension H. |

## 📈 Simulation

![PI_GRU on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/PI_GRU.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | — | — |
| Frequency ramp −2 Hz/s (SNR 40 dB) | — | — |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | — | — |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 752.3 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 553.3 mHz | 99.8 % |
| `G1_E2_Gaussian_Noise` | 617.3 mHz | 99.5 % |
| `G2_E6_Freq_Step_60_to_59p5` | 602.5 mHz | 99.5 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 573.9 mHz | 99.8 % |
| `G3_E12_Phase_Jump` | 604.9 mHz | 99.5 % |
| `G3_E14_Noise_Harmonics` | 842.7 mHz | 99.5 % |
| `IBR_Nightmare` | 615.5 mHz | 99.8 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("PI_GRU").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method PI_GRU --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-pi_gru
```

---

⬅️ [Koopman_RKDPMU](Estimator-Koopman_RKDPMU) · [All estimators](Estimators) · [Baseline_Passthrough](Estimator-Baseline_Passthrough) ➡️
