[🏠 Home](Home) › [Estimators](Estimators) › 🧪 Controls › **Baseline_Passthrough**

# Baseline Passthrough (control)

![registry id: Baseline_Passthrough](https://img.shields.io/badge/registry%20id-Baseline__Passthrough-1F3B64) ![family: Baseline](https://img.shields.io/badge/family-Baseline-6B7280) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 0 samples · 0.0 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-0%20samples%20%C2%B7%200.0%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `BaselinePassthrough` |
| **Source** | [`src/openfreqbench/estimators/common/baseline_passthrough.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/common/baseline_passthrough.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "f_nom": 60.0}` |

---

> [!WARNING]
> This is a **control, not an estimator**. It never looks at the voltage. Its scores are reference
> levels for reading the other methods' results, not a result in themselves.

## 💡 Idea

Answer "the frequency is nominal" for every sample. Any method that claims to measure frequency has
to do better than this constant wherever the frequency actually moves.

## 📐 Signal model

None. The output does not depend on $`v[n]`$:

```math
\hat f[n] = f_0 \quad \text{for all } n
```

## ⚙️ Algorithm

`update(voltage, timestamp)` ignores both arguments and returns the configured nominal frequency
with `valid = True`. There is no buffer, no warm-up and no internal state besides the constant.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/common/baseline_passthrough.py`, class `BaselinePassthrough`.

- **State:** one number, `f_nom` (default 60.0; the matrix runner sets it to the scenario nominal).
- **Validity and latency:** valid from the first sample; `structural_latency_samples()` is 0.
- **Other outputs:** RoCoF, phase and amplitude keep their defaults (not a number).
- **Tuning parameters:** none (the tuning specification is empty).

What it is for in a benchmark:

1. **Error reference on dynamic scenarios.** Its RMSE is the size of the frequency excursion
   itself: 0.43 Hz on the 60 → 59.5 Hz step and 1.06 Hz on the slow ramp in the coverage matrix.
   An estimator at or above these levels is not tracking.
2. **Check on the scenario set and the metric.** Whenever the reference frequency stays at
   nominal (pure tone, noise, harmonics, phase jump, `IBR_Nightmare`) the control scores exactly
   0 Hz, which no real estimator can beat. Its median RMSE over the 27 scored scenarios is 0.
   Rankings by RMSE on such scenarios therefore reward doing nothing; they measure disturbance
   rejection, not tracking, and must be read together with the dynamic scenarios.
3. **Pipeline check.** Valid fraction 1.0, latency 0 and a known constant output make it easy to
   see whether the runner, masks and metrics behave as expected, and its run time approximates the
   harness overhead per sample.

> [!NOTE]
> In the demo figure the tail RMSE is 0.5 Hz on the step (the step size), 0.92 Hz on the
> −2 Hz/s ramp and 0 on the harmonic steady state. All three follow from the constant output.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Deterministic, zero cost, zero latency | Carries no information about the signal |
| Gives a fixed reference level for every scenario and metric | "Wins" every scenario with a constant nominal reference; is not a ranking entry |
| Exposes scenarios and metrics that do not test tracking | Always reports `valid = True`, even for a dead or non-finite input |

## 📚 References

1. **Primary (benchmark context):** J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez,
   "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness
   Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772.

---

## 🎛️ Tuning parameters

This entry declares no tunable parameters.

## 📈 Simulation

![Baseline_Passthrough on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/Baseline_Passthrough.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 500.0 mHz | 0.0 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 916.4 mHz | 0.0 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 0.0 mHz | 0.0 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 0.0 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 100.0 % |
| `G1_E2_Gaussian_Noise` | 0.0 mHz | 100.0 % |
| `G2_E6_Freq_Step_60_to_59p5` | 433.0 mHz | 100.0 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 1.06 Hz | 100.0 % |
| `G3_E12_Phase_Jump` | 0.0 mHz | 100.0 % |
| `G3_E14_Noise_Harmonics` | 0.0 mHz | 100.0 % |
| `IBR_Nightmare` | 0.0 mHz | 100.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("Baseline_Passthrough").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method Baseline_Passthrough --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-baseline_passthrough
```

---

⬅️ [PI_GRU](Estimator-PI_GRU) · [All estimators](Estimators) · [SRF_PLL](Estimator-SRF_PLL) ➡️
