[🏠 Home](Home) › [Estimators](Estimators) › ⏱️ Time-domain and recursive methods › **ZeroCrossing**

# Zero-Crossing Detection (ZCD)

![registry id: ZeroCrossing](https://img.shields.io/badge/registry%20id-ZeroCrossing-1F3B64) ![family: TimeDomain](https://img.shields.io/badge/family-TimeDomain-245780) ![complexity: O(W)](https://img.shields.io/badge/complexity-O%28W%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 43 samples · 4.3 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-43%20samples%20%C2%B7%204.3%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `ZeroCrossingEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f3_recursive/zero_crossing.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f3_recursive/zero_crossing.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "filter_win": 5}` |

---

> [!TIP]
> **Update, December 2026.** **Held readings and lost samples.** The method holds each reading until the next crossing, so on a clean 50 Hz tone it can repeat one value for about 580 ms while still measuring, and the per-sample 99th-percentile error is in practice the maximum ([#280](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/280)). A lost sample (NaN) can create a false crossing, which the estimator reports as a new reading; the freshness collector of [#278](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/278) rejects such updates, but the estimator itself is unchanged.

## 💡 Idea

A sinusoid changes sign twice per cycle, so the time between two consecutive sign changes is half a period.
Measuring that interval and inverting it gives the frequency without any model of amplitude or phase:

```math
\hat f = \frac{1}{2\,(t_k - t_{k-1})}
```

It is the oldest and cheapest frequency measurement, and it is the natural low-complexity baseline of the
benchmark. The estimate is an *average* frequency over the last half-cycle, refreshed only when a new crossing
arrives; between crossings the output is held.

## 📐 Signal model

The voltage is assumed to be a single sinusoid whose frequency deviates slowly from nominal:

```math
x(t) = A \sin\big((\omega_0 + \Delta\omega)\,t + \varphi\big), \qquad v[n] = x(nT_s)
```

Zero crossings occur at $`(\omega_0+\Delta\omega)\,t_k + \varphi = k\pi`$, so consecutive crossings are
$`T/2 = \pi/(\omega_0+\Delta\omega)`$ apart. Nothing in the model accounts for harmonics, DC offset or noise;
all three move the crossing instants and therefore appear directly as frequency error.

**Sampling quantisation (textbook detector).** If a crossing is only located to the nearest sample, each
crossing instant has an error $`|\delta t| \le T_s/2`$. The relative frequency error follows the relative
interval error,

```math
\frac{\delta f}{f} \approx \frac{\delta t}{T}
```

so two crossings that each err by $`T_s/2`$ give up to $`T_s/T`$ on a full-period measurement. At
$`f_s = 5`$ kHz and 60 Hz this is $`1/83.3 \approx 1.2\,\%`$ (≈ 0.7 Hz); at $`f_s = 10`$ kHz it is ≈ 0.6 %.
An integer-index detector emulated on a clean 60.3 Hz tone at 10 kHz showed a maximum error of 0.31 Hz (0.51 %),
consistent with this bound. The OpenFreqBench implementation avoids this term by interpolating (see below).

**Noise.** Near a crossing the waveform has slope $`A\omega`$, so additive noise of standard deviation
$`\sigma`$ displaces the crossing by roughly $`\sigma_t \approx \sigma/(A\omega)`$ (first-order approximation).
Because the interval is only half a cycle long, a small timing jitter becomes a comparatively large frequency error.

**DC offset and even harmonics.** An offset $`d`$ shifts rising and falling crossings in opposite directions by
$`\arcsin(d/A)/\omega`$, making successive half-periods alternately long and short. The half-period estimate
then alternates between two values even though the true frequency is constant.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> MA["Moving average<br/>W samples"]
    MA --> SD["Sign-change<br/>detector"]
    SD --> LI["Linear interpolation<br/>of crossing instant"]
    LI --> HP["f = fs / (2 · interval)"]
    HP --> G{"40 < f < 80 Hz ?"}
    G -- yes --> ZOH["Update held output"]
    G -- no --> KEEP["Keep previous output"]
```

1. **Pre-filter.** $`y[n] = \frac{1}{W}\sum_{i=0}^{W-1} v[n-i]`$ with $`W`$ = `filter_win`. Until $`W`$ samples have
   arrived the output is the nominal frequency.
2. **Sign detection.** $`s[n] = +1`$ if $`y[n] \ge 0`$, else $`-1`$ (an exact zero counts as positive). A crossing
   is declared whenever $`s[n] \ne s[n-1]`$, in **either** direction.
3. **Sub-sample location.** With $`m`$ the index of the filtered sample,

```math
\delta = \frac{|y[m-1]|}{|y[m-1]| + |y[m]|}, \qquad c_k = (m-1) + \delta
```

   ($`\delta = 0.5`$ if the denominator is below $`10^{-9}`$).
4. **Half-period frequency.**

```math
\hat f_k = \frac{f_s}{2\,(c_k - c_{k-1})}
```

5. **Gate and hold.** $`\hat f_k`$ replaces the held output only if $`40 < \hat f_k < 80`$ Hz. A rejected value is
   discarded, but $`c_k`$ still becomes the baseline for the next interval.

The moving average delays every crossing by the same $`(W-1)/2`$ samples, so it does not bias the interval.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f3_recursive/zero_crossing.py`, class `ZeroCrossingEstimator`
(registry name `ZeroCrossing`, family label `TimeDomain`).

**Difference from the textbook method.** The class already interpolates the crossing linearly, so the
$`T_s/2`$ quantisation term of the signal-model section does not apply to it. On clean 57–60.3 Hz tones at
10 kHz the measured maximum error was 5·10⁻⁶ to 2.4·10⁻⁵ Hz. What distinguishes it from `IZC` is the use of
*both* crossing directions (half-period intervals) and the absence of a parabolic option.

**State variables**

| Variable | Meaning |
|---|---|
| `_buffer` | last $`W`$ raw samples (moving average) |
| `_prev_val` | previous filtered sample $`y[m-1]`$ |
| `_total_samples` | count of filtered samples $`m`$ |
| `_last_cross`, `_first_cross` | previous crossing position $`c_{k-1}`$ and whether one exists |
| `_f_est` | held frequency, initialised to 60 Hz |

Diagnostic properties (`decision`, `candidate_hz`, `crossing_sample`, `interval_samples`, `age_samples`,
`last_fresh_index`, `last_measured_crossing_sample`) expose whether the current sample produced a fresh,
rejected or held value.

**Validity rule.** Selected by the optional `validity_policy` key:

- `legacy-v1` (default): valid once one crossing has been seen, more than `structural_latency_samples()`
  filtered samples have been processed, and the held value lies in [40, 80] Hz.
- `measured-v1`: valid once at least one interval has actually been measured and accepted.
- `fresh-v1`: valid only on the sample where a new measurement is accepted.

Structural latency is reported as $`\lfloor (W-1)/2 + f_s/(4 f_0) \rfloor`$ = 43 samples at the defaults.

> [!NOTE]
> **Validity under the default policy.** One crossing is not enough to measure an interval. On a 61 Hz test tone
> the default policy raised `valid` at sample 84 while the output was still the 60 Hz initial value; the first
> measured value appeared at sample 166 (verified by experiment). `measured-v1` raised `valid` at sample 166.
> The source docstring states the same caveat: the nominal structural delay does not guarantee a measured period,
> and a held value may be arbitrarily old.

**Tuning parameter**

- `filter_win` ($`W`$, default 5): length of the moving average. A longer window averages more noise before the
  sign decision and adds $`(W-1)/2`$ samples of delay. On a 60 Hz tone at 40 dB SNR the measured RMSE was
  0.155 Hz ($`W=1`$), 0.085 Hz ($`W=5`$) and 0.038 Hz ($`W=25`$). The filter also attenuates the fundamental
  slightly and has no notch at harmonic frequencies unless $`W`$ spans a full harmonic period.

**Measured sensitivities (single trials, defaults, fs = 10 kHz).** A 2 % DC offset on a clean 60 Hz tone made
the output alternate between 59.24 and 60.78 Hz (RMSE 0.77 Hz), as predicted by the half-period asymmetry.
A 2 % second harmonic gave 0.15 Hz RMSE. In the demo figure the harmonic case (odd harmonics, 30 dB SNR)
shows 0.18 Hz RMSE, dominated by noise jitter on the half-cycle interval.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Very low cost: one moving average and a sign test per sample | Output refreshes only twice per cycle; held in between |
| No amplitude, phase or model parameters; one tuning knob | Half-period intervals are sensitive to DC offset and even harmonics (0.77 Hz RMSE at 2 % offset) |
| Linear interpolation removes the sampling-quantisation term | Noise near the crossing maps directly to frequency jitter (≈0.09 Hz RMSE at 40 dB SNR, defaults) |
| Short reported latency (about a quarter cycle plus filter delay) | Default validity flag can be raised before any interval is measured |
| Out-of-range candidates are rejected instead of propagated | A phase jump corrupts the interval that contains it (0.64 Hz RMSE in the coverage matrix phase-jump row) |

## 📚 References

1. **(Primary)** M. M. Begović, P. M. Djurić, S. Dunlap, A. G. Phadke, "Frequency tracking in power networks in the presence of harmonics," IEEE Trans. Power Delivery, vol. 8, no. 2, 1993.
2. A. G. Phadke, J. S. Thorp, *Synchronized Phasor Measurements and Their Applications*, Springer, 2008.
3. F. Milano and Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020, Ch. 1 (definitions of frequency).
4. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

The source file cites no references.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `filter_win` | `5` | `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `12`, `15`, `20`, `25`, `35`, `50`, `100`, `120`, `250` | Moving-average pre-filter window (samples). Larger → more noise rejection, higher latency and slower transient response. |

## 📈 Simulation

![ZeroCrossing on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/ZeroCrossing.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 80.8 mHz | 8.5 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 83.3 mHz | 8.5 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 182.7 mHz | 8.5 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 91.4 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.8 % |
| `G1_E2_Gaussian_Noise` | 109.7 mHz | 99.6 % |
| `G2_E6_Freq_Step_60_to_59p5` | 32.8 mHz | 99.6 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 3.5 mHz | 99.8 % |
| `G3_E12_Phase_Jump` | 640.6 mHz | 99.6 % |
| `G3_E14_Noise_Harmonics` | 0.2 mHz | 99.6 % |
| `IBR_Nightmare` | 303.5 mHz | 99.8 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("ZeroCrossing").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method ZeroCrossing --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-zerocrossing
```

---

⬅️ [TFT](Estimator-TFT) · [All estimators](Estimators) · [IZC](Estimator-IZC) ➡️
