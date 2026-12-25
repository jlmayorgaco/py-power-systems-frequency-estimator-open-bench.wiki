[🏠 Home](Home) › [Estimators](Estimators) › 🔁 Phase- and frequency-locked loops › **ANF**

# Adaptive Notch Filter

![registry id: ANF](https://img.shields.io/badge/registry%20id-ANF-1F3B64) ![family: PLL](https://img.shields.io/badge/family-PLL-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 500 samples · 50.0 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-500%20samples%20%C2%B7%2050.0%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `ANFEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f0_pll/anf.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f0_pll/anf.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "mu": 0.05, "r": 0.98}` |

---

> [!NOTE]
> `ANF` is registered in the PLL family, but it is not a phase-locked loop: there is no oscillator and no
> phase detector. It is a constrained second-order IIR notch in direct form II whose notch frequency is
> adapted by a simplified ("pseudo") gradient. The class docstring attributes it to a lattice filter; the
> code is the direct-form constrained notch, not a lattice. The effect of the pole radius `r` on speed and
> noise is the opposite of what its tuning description says (see "Default-configuration behaviour").

> [!TIP]
> **Update, December 2026.** The source text was corrected to match the code ([#296](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/296)): at fixed μ, a pole radius `r` closer to 1 gives a narrower notch but a faster and noisier response. Raising `r` from 0.90 to 0.995 cut the 95 % step time from 3.10 s to 0.008 s and raised the noisy-tone RMSE from 0.0016 Hz to 0.110 Hz. No executed code changed.

## 💡 Idea

A notch filter removes one frequency and passes everything else. If the notch sits exactly on the
fundamental of the voltage, the filter output contains only harmonics and noise and its power is minimal.
The adaptive notch filter (ANF) turns this into an estimator: it moves the notch frequency in the direction
that reduces the output power, and reports the notch frequency as the frequency estimate. A single
real-valued channel is sufficient; no quadrature signal, window or angle is involved.

## 📐 Signal model

```math
v[n] = A\sin(\theta_0 n + \phi) + \eta[n], \qquad \theta_0 = \frac{2\pi f}{f_s}
```

Notch with zeros on the unit circle at $`\pm\hat\theta`$ and poles on the same radii at distance
$`r < 1`$ from the origin, $`\hat\theta = \hat\omega / f_s`$:

```math
H(z) = \frac{1 - 2\cos\hat\theta\, z^{-1} + z^{-2}}{1 - 2r\cos\hat\theta\, z^{-1} + r^2 z^{-2}}
```

The 3 dB width of the notch is approximately $`(1-r)\,f_s/\pi`$ Hz. Minimising the output power
$`\mathrm{E}\{y^2\}`$ over $`\hat\theta`$ by stochastic gradient descent gives the adaptation law.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> AR["all-pole section<br/>1 / (1 − 2r·c·z⁻¹ + r²z⁻²)"]
    AR -- "w[n]" --> FIR["zeros<br/>1 − 2c·z⁻¹ + z⁻²"]
    FIR -- "y[n]" --> MUL(("×"))
    AR -- "w[n−1]" --> G["× 2 sin θ̂"]
    G --> MUL
    MUL --> INT["Σ (−μ)<br/>clip 40–80 Hz"]
    INT -- "ω̂ → c = cos(ω̂/fs)" --> AR
    INT -- "c" --> FIR
    INT --> OUT["f̂ = ω̂ / 2π"]
```

Per sample, with $`c = \cos(\hat\omega[n-1]/f_s)`$ and $`s = \sin(\hat\omega[n-1]/f_s)`$:

1. **Notch filter (direct form II):**

```math
\begin{aligned}
w[n] &= v[n] + 2rc\,w[n-1] - r^2\,w[n-2] \\
y[n] &= w[n] - 2c\,w[n-1] + w[n-2]
\end{aligned}
```

2. **Pseudo-gradient.** Only the explicit dependence of $`y`$ on $`\hat\theta`$ through the numerator
   coefficient is differentiated; the dependence of $`w`$ on $`\hat\theta`$ is ignored:

```math
\frac{\partial y[n]}{\partial\hat\theta} \approx 2\sin\hat\theta\; w[n-1]
```

3. **Frequency update** (in rad/s) and output:

```math
\hat\omega[n] = \mathrm{clip}\bigl(\hat\omega[n-1] - \mu\; y[n]\; 2s\; w[n-1],\ 2\pi\cdot 40,\ 2\pi\cdot 80\bigr),
\qquad \hat f[n] = \frac{\hat\omega[n]}{2\pi}
```

4. **Amplitude (side output).** The fundamental is reconstructed as $`x[n] = v[n] - y[n]`$ and its power is
   tracked by $`E[n] = E[n-1] + \alpha_E\,(x^2[n] - E[n-1])`$ with $`\alpha_E = f_0/(3 f_s)`$;
   $`\hat A = \sqrt{2E}`$. This does not feed back into the frequency loop.

**Averaged dynamics.** Near tuning the internal signal has amplitude
$`|w| \approx A / \bigl(2(1-r)\sin\hat\theta\bigr)`$ (about 660 for $`A = 1`$, $`r = 0.98`$ at 10 kHz), and the
mean update is proportional to the frequency error. To first order the estimate behaves as a first-order
lag with

```math
\tau \;\approx\; \frac{2\,(1-r)^2}{\mu\,A^2}\ \text{seconds}
```

valid while $`\tau`$ is longer than the notch's own memory, $`T_s/(1-r)`$. The step is not normalised:
the speed depends on $`A^2`$ and strongly on $`r`$.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f0_pll/anf.py`, class `ANFEstimator`.
- **State:** delay elements $`w[n-1], w[n-2]`$ (start at 0), $`\hat\omega`$ (starts at $`\omega_0`$), energy
  $`E`$ (starts at 0.5), sample counter.
- **Validity:** `valid` is true after more than `int(3·fs/60)` samples (500 samples, 50 ms at 10 kHz) and
  while the estimate is within 40–80 Hz (always true because of the clip).
- **Other outputs:** `amplitude_pu` is $`\hat A`$. `phase_rad` is `(timestamp · ω̂) mod 2π`, which is not a
  tracked phase.
- **Tuning parameters:**
  - `mu` — adaptation step. Convergence rate is proportional to $`\mu A^2/(1-r)^2`$; so is the sensitivity of
    $`\hat f`$ to noise and harmonics.
  - `r` — pole radius. Sets the notch width $`\approx (1-r) f_s/\pi`$ (measured 68 Hz for 0.98 and 16 Hz for
    0.995 at 10 kHz; the source docstring quotes twice these values) and, through $`|w|`$, the loop gain.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, noise-free signals unless stated, 10 kHz).
>
> - *Step and ramp.* After a 60 → 59.5 Hz step the 63 % response time is 17.6 ms (formula: 16 ms) and the
>   final error is zero. A −2 Hz/s ramp is followed with a constant lag of 0.035 Hz, as expected from
>   $`\tau \cdot R`$.
> - *Amplitude dependence.* 63 % time of 67 ms at 0.5 pu and 7 ms at 2 pu (with overshoot).
> - *Pole radius.* With `mu` fixed, 63 % times are 133 ms, 17.6 ms and 8.4 ms for `r` = 0.95, 0.98 and
>   0.99, and the RMS error at 40 dB SNR is 0.002, 0.009 and 0.072 Hz for `r` = 0.95, 0.98 and 0.995.
>   Raising `r` therefore makes this implementation **faster and noisier**, the opposite of the parameter
>   description in the tuning specification ("lower steady-state RMSE at cost of slower transient
>   recovery"). The reason is the $`1/(1-r)^2`$ factor in the unnormalised loop gain.
> - *Harmonics (0.14 Hz RMSE in the demo).* The notch passes harmonics to $`y`$ unattenuated; their product
>   with the large fundamental in $`w`$ modulates $`\hat\omega`$. With a 5 % third harmonic alone the
>   estimate shows 0.13 Hz peak at 120 Hz, 0.065 Hz peak at 240 Hz and a mean offset of +0.07 Hz. The
>   offset means the harmonic also biases the equilibrium, not only adds ripple. With `r = 0.995` the same
>   signal gives 0.64 Hz peak at 120 Hz and +0.32 Hz offset.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Two delay elements and a handful of multiplications per sample; no window, no quadrature generator. | Unnormalised step: speed and noise gain scale with $`A^2`$ and $`1/(1-r)^2`$. |
| Unbiased on a single tone: zero final error after a step, error below $`10^{-11}`$ Hz on a clean 60 Hz tone. | Harmonics cause ripple and a mean offset (+0.07 Hz with 5 % third harmonic at the defaults). |
| Fast at the defaults (≈ 17 ms time constant at 1 pu). | Behaves as a first-order lag: constant lag on ramps (0.035 Hz at −2 Hz/s). |
| Estimate bounded by the clip; amplitude available as a side output. | `r` acts opposite to its documented description when `mu` is held fixed. |
| | No output filter; `phase_rad` is not a phase estimate; coefficients require a cosine and a sine per sample. |

## 📚 References

1. **(Primary, as cited in the source docstring)** A. Nehorai (1985), "A minimal parameter adaptive notch filter with constrained poles and zeros," IEEE Trans. ASSP, 33(4), 983-996. The implemented transfer function is of this constrained pole-zero type.
2. As cited in the source docstring: P. A. Regalia (1991), "An improved lattice-based adaptive IIR notch filter," IEEE Transactions on Signal Processing, 39(9), 2124-2128, DOI: 10.1109/78.134383. (Named in the class docstring; the code is not a lattice realisation.)
3. M. Mojiri, M. Karimi-Ghartemani, A. Bakhshai, "Estimation of power system frequency using an adaptive notch filter," IEEE Trans. Instrumentation and Measurement, vol. 56, no. 6, 2007. (Power-system use of an ANF; a different, continuous-time structure.)
4. As cited in the source docstring (bibliographic details not confirmed): M. Mojiri, M. Karimi-Ghartemani, A. Bakhshai (2007), "Processing of harmonics and interharmonics using an adaptive notch filter," IEEE Trans. Power Delivery, 22(2), 1009-1018.
5. P. Stoica, R. Moses, *Spectral Analysis of Signals*, Prentice Hall, 2005.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `mu` | `0.05` | range `[1e-05, 0.1, 10]` | Pseudogradient step size. Governs convergence speed vs. noise sensitivity. Increase for faster lock; decrease to reduce frequency jitter. |
| `r` | `0.98` | `0.9`, `0.95`, `0.98`, `0.99`, `0.995` | Notch pole radius. r closer to 1 gives narrower notch (lower steady-state RMSE) at cost of slower transient recovery. Choose r ≥ 0.98 for metrological use. |

## 📈 Simulation

![ANF on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/ANF.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 9.3 mHz | 50.0 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 35.6 mHz | 50.0 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 140.0 mHz | 50.0 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 66.0 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 2.7 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 13.7 mHz | 97.5 % |
| `G2_E6_Freq_Step_60_to_59p5` | 38.6 mHz | 97.5 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 7.3 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 335.1 mHz | 97.5 % |
| `G3_E14_Noise_Harmonics` | 91.5 mHz | 97.5 % |
| `IBR_Nightmare` | 397.3 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("ANF").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method ANF --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-anf
```

---

⬅️ [EPLL](Estimator-EPLL) · [All estimators](Estimators) · [LKF](Estimator-LKF) ➡️
