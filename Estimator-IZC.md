[🏠 Home](Home) › [Estimators](Estimators) › ⏱️ Time-domain and recursive methods › **IZC**

# Interpolated Zero Crossing

![registry id: IZC](https://img.shields.io/badge/registry%20id-IZC-1F3B64) ![family: Recursive](https://img.shields.io/badge/family-Recursive-245780) ![complexity: O(W)](https://img.shields.io/badge/complexity-O%28W%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 168 samples · 16.8 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-168%20samples%20%C2%B7%2016.8%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `InterpolatedZeroCrossingEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f3_recursive/interp_zero_crossing.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f3_recursive/interp_zero_crossing.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "interpolation": "linear", "filter_win": 5}` |

---

> [!NOTE]
> `IZC` and `ZeroCrossing` both interpolate the crossing instant. The practical differences are that `IZC`
> measures **full periods** between positive-going crossings (instead of half periods between any two crossings)
> and offers an optional parabolic interpolation. In the checks run for this page the parabolic mode did not
> improve on the linear mode (see Implementation).

## 💡 Idea

A zero-crossing detector that only knows *between which two samples* the sign changed carries a timing error of
up to half a sample per crossing. Interpolating the waveform between those two samples locates the crossing to a
small fraction of $`T_s`$, which removes the sampling-quantisation term from the frequency error. Measuring from
one positive-going crossing to the next then gives one full period:

```math
\hat f = \frac{f_s}{c_k - c_{k-1}}
```

where $`c_k`$ is the fractional sample index of the $`k`$-th positive-going crossing.

## 📐 Signal model

```math
x(t) = A \sin\big((\omega_0 + \Delta\omega)\,t + \varphi\big), \qquad v[n] = x(nT_s)
```

**Why interpolation removes the quantisation term.** Without interpolation each crossing is known to
$`|\delta t| \le T_s/2`$, and $`\delta f / f \approx \delta t / T`$ gives up to $`T_s/T`$ for two crossings
(≈ 1.2 % at $`f_s = 5`$ kHz, ≈ 0.6 % at 10 kHz for a 60 Hz signal). Around a crossing the sinusoid is nearly a
straight line: with $`\theta`$ the phase distance from the crossing,
$`\sin\theta = \theta - \theta^3/6 + \dots`$, and over one sample $`|\theta| \le \omega T_s`$ (0.038 rad at 10 kHz).
The straight line through the two bracketing samples therefore crosses zero within a small fraction of a sample of
the true instant, and the residual is a curvature term that shrinks with $`(\omega T_s)^2`$ instead of a fixed
$`T_s/2`$. On clean tones at 10 kHz the measured error dropped from 0.31 Hz (integer-index detector, emulated) to
about 10⁻⁵ Hz (this estimator).

**Why full periods.** A DC offset or an even harmonic shifts rising and falling crossings in opposite
directions, but shifts all rising crossings by the same amount. Rising-to-rising intervals are therefore
unaffected by a constant offset, at the price of one update per cycle instead of two.

Interpolation does not help against noise: a noise sample of standard deviation $`\sigma`$ still moves the
crossing by about $`\sigma/(A\omega)`$ (first-order approximation).

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> MA["Moving average<br/>W samples"]
    MA --> PD["Positive-going<br/>sign change"]
    PD --> INT["Linear or parabolic<br/>root"]
    INT --> PER["f = fs / interval"]
    PER --> G{"40 < f < 80 Hz ?"}
    G -- yes --> ZOH["Update held output"]
    G -- no --> KEEP["Keep previous output"]
```

1. **Pre-filter.** $`y[n]`$ is the mean of the samples currently in a length-$`W`$ buffer (`filter_win`). Unlike
   `ZeroCrossing`, the filter output is used from the first sample, while the buffer is still filling.
2. **Detection.** $`s[n] = +1`$ if $`y[n] \ge 0`$, else $`-1`$. A crossing is declared when $`s[n] > s[n-1]`$,
   i.e. only for negative-to-positive transitions.
3. **Linear root (default).**

```math
\delta = \frac{|y[n-1]|}{|y[n-1]| + |y[n]|}, \qquad c_k = (n-1) + \delta
```

   ($`\delta = 0.5`$ if the denominator is below $`10^{-12}`$).
4. **Parabolic root (optional).** A parabola $`p(\tau) = a\tau^2 + b\tau + c`$ is fitted through
   $`(0, y[n-2])`$, $`(1, y[n-1])`$, $`(2, y[n])`$:

```math
c = y[n-2], \quad b = \tfrac{1}{2}\big(-3y[n-2] + 4y[n-1] - y[n]\big), \quad a = \tfrac{1}{2}\big(y[n-2] - 2y[n-1] + y[n]\big)
```

   The root in $`[1, 2]`$ closest to 1.5 is taken. If $`|a| < 10^{-12}`$, the discriminant is negative, or no root
   lies in $`[1, 2]`$, the linear root is used instead.
5. **Period and gate.** $`\hat f_k = f_s/(c_k - c_{k-1})`$ replaces the held output only if
   $`40 < \hat f_k < 80`$ Hz; $`c_k`$ always becomes the new baseline.

## 🧩 Implementation in OpenFreqBench

Source: `src/openfreqbench/estimators/monophasic/f3_recursive/interp_zero_crossing.py`, class
`InterpolatedZeroCrossingEstimator` (registry name `IZC`, family label `Recursive`; the method is a time-domain
period measurement, not a recursive filter).

**State variables**

| Variable | Meaning |
|---|---|
| `_ma_buf` | last $`W`$ raw samples |
| `_v_hist` | last three filtered samples (for the parabola) |
| `_prev_sign` | sign of the previous filtered sample (0 before the first sample) |
| `_total` | number of samples processed |
| `_last_cross`, `_has_cross` | previous crossing position and whether one exists |
| `_f_est` | held frequency, initialised to 60 Hz |

**Validity rule.** `valid` is true when one crossing has been seen, `_total` exceeds
`structural_latency_samples()` = $`\lfloor (W-1)/2 + f_s/f_0 \rfloor`$ (168 samples at the defaults), and the held
value is within [40, 80] Hz. As with `ZeroCrossing`, one crossing does not yet define an interval: on a 61 Hz test
tone `valid` was raised at sample 168 with the output still at the 60 Hz initial value, and the first measured
value appeared at sample 330 (verified by experiment).

**Tuning parameters**

- `filter_win` ($`W`$, default 5): moving-average length. Longer windows reduce noise jitter at the cost of
  $`(W-1)/2`$ samples of delay. Measured RMSE on a 60 Hz tone at 40 dB SNR: 0.078 Hz ($`W=1`$), 0.044 Hz
  ($`W=5`$), 0.017 Hz ($`W=25`$), about half the values of `ZeroCrossing` because the interval is twice as long.
- `interpolation` (`linear` or `parabolic`, default `linear`): order of the root-finding polynomial.

> [!NOTE]
> **Parabolic mode, as implemented.** The parabola is one-sided: it uses the two samples *before* the sign
> change and one after, so the crossing lies in the last sub-interval of the fit. The source describes the mode as
> reducing the interpolation error order; on clean 57, 59.5 and 60.3 Hz tones at 10 kHz the measured maximum error
> was 1.0–2.6·10⁻⁵ Hz for `parabolic` against 0.5–1.3·10⁻⁵ Hz for `linear` (verified by experiment). Both are far
> below the noise-induced error, so the choice has no practical effect at this sampling rate.
>
> The parabolic branch returns the root measured from sample $`n-2`$ but it is added to $`n-1`$, so crossing
> positions are shifted by exactly one sample. The shift is identical for every crossing (the linear fallback
> inside this branch carries the same offset) and cancels in the interval, so the frequency is not affected.

**Measured sensitivities (single trials, defaults, fs = 10 kHz).** A 2 % DC offset and a 2 % second harmonic
each left the error at about 2·10⁻⁵ Hz, where `ZeroCrossing` showed 0.77 Hz and 0.15 Hz. In the demo figure the
residuals (0.04 Hz on the step and ramp tails, 0.11 Hz with harmonics at 30 dB SNR) are noise jitter plus, for the
ramp, the one-cycle averaging delay.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Interpolation removes the $`T_s/2`$ sampling-quantisation error | One update per cycle; the value is a one-cycle average and is held in between |
| Full-period intervals are insensitive to DC offset and even harmonics | Reported latency is one full cycle plus filter delay (168 samples), four times that of `ZeroCrossing` |
| About half the noise jitter of the half-period variant for the same filter | Noise near the crossing still maps directly into frequency error |
| Very low cost; two tuning parameters | Validity flag can be raised before any period has been measured |
| Out-of-range candidates are rejected instead of propagated | Parabolic option showed no measurable benefit; a phase jump corrupts the period containing it |

## 📚 References

1. **(Primary)** M. M. Begović, P. M. Djurić, S. Dunlap, A. G. Phadke, "Frequency tracking in power networks in the presence of harmonics," IEEE Trans. Power Delivery, vol. 8, no. 2, 1993.
2. A. G. Phadke, J. S. Thorp, *Synchronized Phasor Measurements and Their Applications*, Springer, 2008.
3. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772 (benchmark context).

The source docstring lists five further items (Eckmann et al. 1986; Jacobsen & Lyons 2003; Testa et al. 2007;
Romano & Paolone 2014; Smith 2007). They concern time-series analysis, the sliding DFT, interharmonics and
interpolated DFT rather than zero-crossing interpolation, and are not relied on here.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `filter_win` | `5` | `1`, `3`, `5`, `7`, `11`, `15`, `25` | Moving-average pre-filter window (samples). Larger → noise rejection, higher latency. |
| `interpolation` | `linear` | `linear`, `parabolic` | Sub-sample interpolation order at zero crossing. 'parabolic' reduces O(Ts²) bias to O(Ts⁴) for smooth signals. |

## 📈 Simulation

![IZC on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/IZC.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 37.4 mHz | 16.8 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 44.1 mHz | 16.8 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 110.0 mHz | 16.8 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 78.0 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 0.0 mHz | 99.7 % |
| `G1_E2_Gaussian_Noise` | 52.0 mHz | 99.2 % |
| `G2_E6_Freq_Step_60_to_59p5` | 46.3 mHz | 99.2 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 6.9 mHz | 99.7 % |
| `G3_E12_Phase_Jump` | 421.9 mHz | 99.2 % |
| `G3_E14_Noise_Harmonics` | 0.1 mHz | 99.2 % |
| `IBR_Nightmare` | 676.7 mHz | 99.7 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("IZC").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method IZC --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-izc
```

---

⬅️ [ZeroCrossing](Estimator-ZeroCrossing) · [All estimators](Estimators) · [RDFT](Estimator-RDFT) ➡️
