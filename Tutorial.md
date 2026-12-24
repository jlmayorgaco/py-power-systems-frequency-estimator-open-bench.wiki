<p align="center"><img src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/banner.png" alt="OpenFreqBench Wiki" width="100%"></p>

[🏠 Home](Home) › **Tutorial**

# Tutorial: from install to your own estimator

![python](https://img.shields.io/badge/Python-3.10%E2%80%933.13-245780) ![os](https://img.shields.io/badge/OS-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-6B7280) ![time](https://img.shields.io/badge/time-about%2030%20min-227357) ![hardware](https://img.shields.io/badge/hardware-CPU%20only-6CBE45)

| Step | You will | Time |
|---|---|---|
| [1](#1-install) | Install the package | 5 min |
| [2](#2-run-your-first-paired-study) | Run and verify a paired study from the command line | 5 min |
| [3](#3-drive-estimators-from-python) | Feed the same waveform to several estimators in Python and plot them | 10 min |
| [4](#4-write-your-own-estimator) | Write an estimator class and compare it | 10 min |
| [5](#5-benchmark-it-properly) | Run the paired benchmark and the coverage matrix | as long as you like |

```mermaid
flowchart LR
  A["1 · Install"] --> B["2 · ofb study run"] --> C["3 · Python API"] --> D["4 · Your estimator"] --> E["5 · ofb benchmark"]
```

---

## 1. Install

Use a fresh virtual environment.

**From source** (needed for the Python examples in steps 3 and 4):

```sh
git clone https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench.git openfreqbench
cd openfreqbench
python -m venv .venv
```

Activate it, then install:

| Shell | Activate |
|---|---|
| macOS / Linux | `source .venv/bin/activate` |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |

```sh
python -m pip install -e ".[dev]"
ofb version
```

**From a release wheel** (enough for step 2): download the wheel from the [releases page](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/releases), verify it as described in the README, and run `python -m pip install ./openfreqbench-<version>-py3-none-any.whl`.

> [!TIP]
> If the `ofb` command is not found on Windows, use `python -m openfreqbench` in its place. Every command below works with either form.

## 2. Run your first paired study

```sh
ofb study run --engine python --runs 2 --workers 1 -o artifacts/first
ofb study verify artifacts/first
```

Open `artifacts/first/report/index.html` in a browser.

**What just happened.** The default recipe ([`examples/paired_ibr.yaml`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/examples/paired_ibr.yaml)) builds a 60 Hz signal at 10 kHz. At 0.5 s the voltage sags to 0.75 pu and the frequency starts a −2 Hz/s ramp. Two estimators, `ZeroCrossing` and `EKF_Freq`, receive **exactly the same samples** for each seed. Only the evaluator sees the reference frequency. You get 12 scores: 2 trials × 2 methods × 3 time windows.

Now change the analysis without rerunning anything:

```sh
ofb study report artifacts/first --window-ms 50 -o artifacts/first-50ms
```

The predictions are reused, so any difference between the two reports comes from the evaluation window alone. This separation of *prediction* from *scoring* is the central idea of the tool.

> [!NOTE]
> Use a new output directory for every run. The tool refuses to overwrite earlier evidence.

## 3. Drive estimators from Python

Every registered estimator has the same streaming interface: `reset()` once, then `update(voltage, timestamp)` per sample, which returns a frequency in hertz and a validity flag.

```python
import numpy as np
from openfreqbench.runners.paired import registered_method
from openfreqbench.scenarios.registry import ScenarioRegistry

# One scenario, built once: every method below sees these exact samples.
state = ScenarioRegistry.build("IBR_Fault_v1").build().state
t, v, f_true = state.t, state.v[:, 0], state.f_true


def run(est):
    est.reset()
    out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
    return np.array([o.frequency_hz if o.valid else np.nan for o in out])


results = {name: run(registered_method(name).create(state.fs_hz, state.f_nom_hz))
           for name in ("ZeroCrossing", "SOGI_PLL")}

window = (t >= 0.65) & (t < 1.0)      # 150–500 ms after the event at 0.5 s
for name, f_hat in results.items():
    ok = window & np.isfinite(f_hat)
    rmse = np.sqrt(np.mean((f_hat[ok] - f_true[ok]) ** 2))
    print(f"{name:14s} {rmse * 1e3:6.1f} mHz on {ok.sum()} samples")
```

Three habits worth copying from this snippet:

| Habit | Why |
|---|---|
| Build the scenario once and reuse the arrays | Pairing: differences between methods are not differences between noise draws |
| Mask with `o.valid` | Warm-up samples are excluded by the estimator's own flag, not by trimming |
| Print the number of scored samples | An RMSE without its support cannot be compared |

Swap in any name from the [estimator catalog](Estimators) and any scenario from [Scenarios & Metrics](Scenarios-and-Metrics).

## 4. Write your own estimator

An estimator is a class with a `SPEC`, a `reset()` and an `update()`. It must be **pure signal processing**: no timing, no logging, no file access, no look-ahead. The framework measures everything from outside.

```python
from typing import Any
from openfreqbench.estimators.common.base import BaseEstimator
from openfreqbench.estimators.common.types import (
    EstimatorOutput, EstimatorSpec, TuningParam, TuningSpec,
)


class PeriodMeter(BaseEstimator):
    """Frequency from the time between positive-going zero crossings, averaged over `cycles`."""

    SPEC = EstimatorSpec(
        name="PeriodMeter", family="TimeDomain", family_path="examples",
        complexity="O(1)", latency_type="causal",
        nominal_freq_hz=60.0, min_valid_freq_hz=40.0, max_valid_freq_hz=80.0,
    )

    @classmethod
    def default_config(cls) -> dict[str, Any]:
        return {"fs": 10_000.0, "cycles": 3}

    @classmethod
    def tuning_spec(cls) -> TuningSpec:
        return TuningSpec(
            params=[TuningParam(name="cycles", default=3, type="int", values=[1, 2, 3, 6],
                                description="Cycles averaged. More cycles: less noise, more delay.")],
            objective="RMSE_HZ",
        )

    def reset(self) -> None:                       # restore ALL state: called before every trial
        self._cycles = int(self._config["cycles"])
        self._prev_v, self._prev_t = 0.0, 0.0
        self._crossings: list[float] = []
        self._f = 60.0

    def structural_latency_samples(self) -> int:   # samples needed before the first valid output
        return int(self._cycles * self._config["fs"] / 60.0)

    def update(self, voltage: float, timestamp: float = 0.0) -> EstimatorOutput:
        if self._prev_v < 0.0 <= voltage:                      # positive-going crossing
            frac = -self._prev_v / (voltage - self._prev_v)   # linear interpolation
            self._crossings.append(self._prev_t + frac * (timestamp - self._prev_t))
            self._crossings = self._crossings[-(self._cycles + 1):]
            if len(self._crossings) == self._cycles + 1:
                self._f = self._cycles / (self._crossings[-1] - self._crossings[0])
        self._prev_v, self._prev_t = voltage, timestamp
        valid = len(self._crossings) == self._cycles + 1
        return EstimatorOutput(frequency_hz=self._f, valid=valid)
```

Add it to the comparison of step 3:

```python
results["PeriodMeter (yours)"] = run(PeriodMeter(config={"fs": state.fs_hz}))
```

Output of this exact code on the `main` branch, default settings, one trial:

| Method | RMSE, 150–500 ms after the event | Scored samples |
|---|---|---|
| `ZeroCrossing` | 96.5 mHz | 3500 |
| `SOGI_PLL` | 37.8 mHz | 3500 |
| `PeriodMeter` (yours) | 68.0 mHz | 3500 |

![Three estimators on the same IBR fault](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/tutorial_compare.png)

*Top: the voltage every method receives. Bottom: the estimates against the hidden reference. The green band is the scoring window. All three spike at the phase jump, which is expected: see [Theory & Math §2](Theory-and-Math#2-instantaneous-frequency-and-rocof).*

> [!WARNING]
> One trial on one scenario says nothing about which method is better. It only shows that your class runs and behaves sensibly. Step 5 is the comparison.

### The contract, as a checklist

| ✅ Do | ❌ Do not |
|---|---|
| Restore every piece of state in `reset()` | Keep state in module globals or class attributes |
| Use only samples up to the current one | Buffer future samples or shift the output in time |
| Return `valid=False` until the method has enough data | Return a nominal guess marked as valid |
| Declare the real `structural_latency_samples()` | Report zero latency for a windowed method |
| Read parameters from `self._config` | Time, log or write files inside `update()` |

## 5. Benchmark it properly

For a stand-alone method file, the tool generates a template and runs it against two built-in controls on five synthetic conditions, 60 paired trials each:

```sh
ofb new-method method.py                       # creates an editable example
ofb benchmark method.py --trials 2 -o preview  # quick interface check
ofb benchmark method.py --workers 4 -o results # the full paired run
ofb verify-benchmark results
```

Open `results/index.html` for voltage and tracking plots, coverage, paired effects and vector figures.

To check coverage across the registry, plan and run a slice of the matrix:

```sh
ofb matrix plan --method ZeroCrossing --method SOGI_PLL --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124
ofb matrix run  --method ZeroCrossing --method SOGI_PLL --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o step
ofb matrix verify step
```

> [!IMPORTANT]
> Before you report a comparison: freeze parameters before evaluation, use fresh seeds, score on the common valid support, and report counts next to every error. The reasoning is on [Scenarios & Metrics](Scenarios-and-Metrics#how-a-research-comparison-is-run).

## 🧰 Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ofb` is not recognised | Scripts folder not on `PATH` (common on Windows) | Use `python -m openfreqbench …` |
| `ModuleNotFoundError` on a CLI command | Environment installed without the project's dependencies | Reinstall with `python -m pip install -e ".[dev]"` in a fresh venv |
| "PyTorch not installed … STUB mode" | `PI_GRU` needs PyTorch and trained weights | Optional. See the [PI-GRU page](Estimator-PI_GRU) |
| Output directory already exists | The tool does not overwrite results | Choose a new `-o` directory |
| Almost no valid samples for one method | It reports once per block | Expected for block methods such as [Goertzel](Estimator-Goertzel). Compare on common support |
| An estimator is far off even on a clean tone | Untuned default configuration | Read the "Default-configuration behaviour" note on its page |

## 📖 Where to go next

- The [reference documentation site](https://jlmayorgaco.github.io/py-power-systems-frequency-estimator-open-bench/) covers every command, the result schema and the reproduction checklist.
- [Estimators](Estimators): how each method works.
- [Literature Review](Literature-Review): where each method comes from.

---

⬅️ [Scenarios & Metrics](Scenarios-and-Metrics) · [Research & Citation](Research-and-Citation) ➡️
