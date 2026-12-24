<p align="center"><img src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/banner.png" alt="OpenFreqBench Wiki" width="100%"></p>

[🏠 Home](Home) › **Scenarios & Metrics**

# Scenarios & Metrics

![scenarios](https://img.shields.io/badge/registered%20scenarios-28-6CBE45) ![sampling](https://img.shields.io/badge/sampling-10%20kHz-245780) ![reference](https://img.shields.io/badge/reference-analytic%20phase%20derivative-1F3B64)

A scenario builds a voltage waveform together with the frequency that generated it. The estimator receives time and voltage. Only the scoring step sees the reference. This page lists what is simulated and defines every number that appears on an [estimator page](Estimators).

```mermaid
flowchart LR
  S["Scenario<br/>seed → v[n], f[n]"] -- "time, voltage" --> R["Runner"] --> E["Estimator.update(v, t)"]
  S -- "reference f[n]" --> M["Metrics"]
  E -- "f̂[n], valid[n]" --> M
  M --> W["Window report<br/>RMSE · valid fraction · counts"]
```

## 🗺️ The scenario set

![Gallery of the registered scenarios](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/scenarios_gallery.png)

*Each panel is built with default settings from the `main` branch. Navy: reference frequency. Green: phase-A voltage. `G4_E18_Chamorro_Event` replays an external CSV that does not ship with the package.*

### 🟢 G1 · Steady state

| Scenario | What it contains | Duration |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | Clean 60 Hz tone, 1 pu | 5 s |
| `G1_E1_Pure_50Hz` | Clean 50 Hz tone | 5 s |
| `G1_E2_Gaussian_Noise` | 60 Hz tone plus white Gaussian noise, default σ = 0.01 pu | 2 s |
| `G1_E2_Gaussian_Noise_Sweep` | Noise amplitude grows linearly during the record | 2 s |

**Tests:** bias and noise floor. A method that fails here has a model or tuning problem, not a dynamics problem.

### 🔵 G2 · Steps and ramps

| Scenario | What it contains | Duration |
|---|---|---|
| `G2_E1_FreqStep` | Frequency step from 60 Hz to a configurable value (default 61 Hz) | 1 s |
| `G2_E2_FreqRamp` | Linear ramp starting at a configurable onset (default reaches 63 Hz) | 2 s |
| `G2_E4_Voltage_Mag_Step_1pct` | 1 % magnitude step, constant frequency | 2 s |
| `G2_E5_Voltage_Mag_Step_10pct` | 10 % magnitude step, constant frequency | 2 s |
| `G2_E6_Freq_Step_60_to_59p5` | Phase-continuous step 60 → 59.5 Hz | 2 s |
| `G2_E7_Freq_Step_60_to_55` | Phase-continuous step 60 → 55 Hz | 2 s |
| `G2_E8_Fast_Ramp_plus5Hzs` | +5 Hz/s ramp, then held | 3 s |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | −0.5 Hz/s ramp, then held | 5 s |

**Tests:** settling time, overshoot and ramp-tracking lag. Magnitude steps check that amplitude changes do not leak into the frequency estimate.

### 🟠 G3 · Modulation and interference

| Scenario | What it contains | Duration |
|---|---|---|
| `G3_E10_AM_Modulation` | Sinusoidal amplitude modulation of the 60 Hz carrier | 2 s |
| `G3_E11_FM_Modulation` | $`f(t) = f_c + \Delta f\,\sin(2\pi f_m t)`$, default ±0.5 Hz | 2 s |
| `G3_E12_Phase_Jump` | Instantaneous phase jump at a set time | 2 s |
| `G3_E13_Impulsive_Outliers` | Sparse Bernoulli arrivals with signed exponential impulses | 2 s |
| `G3_E14_Noise_Harmonics` | 3rd, 5th and 7th harmonics at THD = 5 % | 2 s |
| `G3_E15_Noise_Interharmonics` | Interharmonics at 135 Hz and 210 Hz, 5 % each | 2 s |
| `OOBIInterference` | Out-of-band interference added to the fundamental | 5 s |
| `UnbalancedSag` | Asymmetrical (type C / D) sag on three phases | 5 s |

**Tests:** structured disturbances that bias an estimator rather than add variance.

> [!NOTE]
> Single-phase methods see phase A only. A sag restricted to phases B and C is invisible to them, and the published matrix says so explicitly.

### 🔴 G4 · Composite events

| Scenario | What it contains | Duration |
|---|---|---|
| `G4_E16_Composite_Islanding` | Voltage sag and frequency ramp starting together | 3 s |
| `G4_E17_Multi_Event_Profile` | Voltage step at 0.5 s, frequency step at 1.5 s, more noise from 2.5 s | 4 s |
| `G4_E18_Chamorro_Event` | Playback of an archived three-phase simulation (external CSV, no frequency reference) | external |
| `IBR_Fault_v1` | Sag, phase jump, decaying DC offset and a frequency ramp at one event time | 2 s |
| `IBR_MultiEvent` | Phase jumps, fast ROCOF and a ring-down | 5 s |
| `IBR_Nightmare` | +60° phase jump with 5th harmonic and an interharmonic | 5 s |

**Tests:** what happens when disturbances overlap, as they do near inverter-based resources. `IBR_Fault_v1` is the default case of the paired study in the [Tutorial](Tutorial).

### 🟣 G5 · Parameter sweeps

| Scenario | What it contains |
|---|---|
| `G5_E19_Phase_Jump_Sweep` | Phase-jump magnitude as the swept parameter |
| `G5_E20_SNR_Sweep` | Noise level (SNR) as the swept parameter |

Each sweep has one declared representative setting when run inside the coverage matrix.

## 📏 Metrics

### What the reference is

For synthetic scenarios the reference is the **derivative of the fundamental phase divided by 2π**, computed analytically and excluding the impulse at a phase step. See [Theory & Math §2](Theory-and-Math#2-instantaneous-frequency-and-rocof) for why that choice matters.

### What is reported

| Quantity | Definition | Read it as |
|---|---|---|
| **Frequency error** | $`\mathrm{FE}[n] = \hat f[n] - f[n]`$ | Signed error at one instant |
| **RMSE (individual)** | Root mean square of FE over the method's **own** valid samples | Accuracy where the method chose to answer |
| **RMSE (common)** | Same, over the **intersection** of valid samples of all compared methods | The only RMSE that is comparable across methods |
| **Valid fraction** | Valid and finite outputs divided by all input samples | Coverage. A block method that answers once per window has a low value by design |
| **Observation only** | Validity recorded, no error computed | Used when a case has no reference. A missing error is not a zero |
| **Windowed RMSE** | RMSE inside declared windows after the event (for example first cycle, first 100 ms, 150–500 ms) | Separates the transient from the recovery |
| **Time above threshold** | Total time with $`|\mathrm{FE}| > 0.5`$ Hz | The paper's proxy for trip risk |

```math
\mathrm{RMSE} = \sqrt{\frac{1}{|\mathcal V|}\sum_{n\in\mathcal V}\big(\hat f[n]-f[n]\big)^2}
```

> [!IMPORTANT]
> **Individual RMSE can mislead.** Two methods scored on different sample sets are answering different questions. In the published single-trial matrix only 1 to 96 instants per synthetic case were common to all 40 methods, because some methods report once per block. That run is an execution check. It cannot name a winner.

### Latency is reported, never hidden

| Term | Meaning |
|---|---|
| **Structural latency** | Samples an estimator needs before its first valid output (window fill, warm-up). Listed on every estimator page |
| **Represented instant** | The time the estimate describes. A centred window describes its midpoint |
| **Availability** | The earliest time the estimate can exist: the last sample it used |
| **Total delay** | Delivery time minus represented instant |

An output is never slid in time to reduce its error, and startup samples are excluded through the validity flag rather than by trimming.

### How a research comparison is run

| Step | Rule |
|---|---|
| 1. Tune | Fit parameters on tuning scenarios only. Freeze them before evaluation |
| 2. Pair | Every method sees the **same** samples for each seed |
| 3. Repeat | Many seeds per condition (60 in the paper and in the `research-v1` profile) |
| 4. Window | Score on declared windows, on common support |
| 5. Report | Effect sizes and counts next to every error, exclusions recorded |

The tuned 16-method comparison is in the [project paper](Research-and-Citation). The default-configuration figures on the estimator pages are illustrations of step 0: does the method run and what does it look like.

---

Next: [Tutorial](Tutorial) ➡️
