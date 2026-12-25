[🏠 Home](Home) › [Estimators](Estimators) › 🔁 Phase- and frequency-locked loops › **DDSRF_PLL**

# Decoupled Double Synchronous Reference Frame PLL

![registry id: DDSRF_PLL](https://img.shields.io/badge/registry%20id-DDSRF__PLL-1F3B64) ![family: PLL](https://img.shields.io/badge/family-PLL-245780) ![complexity: O(1)](https://img.shields.io/badge/complexity-O%281%29-6B7280) ![output: causal](https://img.shields.io/badge/output-causal-227357) ![structural latency: 500 samples · 50.0 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-500%20samples%20%C2%B7%2050.0%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `DDSRFPLLEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f0_pll/ddsrf_pll.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f0_pll/ddsrf_pll.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "kp": 125.0, "ki": 3906.25, "k_sogi": 1.414}` |

---

> [!WARNING]
> `DDSRF_PLL` is a **single-phase adaptation** of a three-phase method. There is no measured negative
> sequence: the $`\alpha\beta`$ pair is synthesised from one channel by a SOGI, and the "negative sequence"
> the decoupling cell removes is the artefact of that SOGI's imperfect quadrature. The decoupling is
> one-directional and uses a moving average, not the cross-coupled network of the original paper. It does
> not reject harmonics: on the harmonic demo signal it is worse than `SRF_PLL` (see the note below).

> [!TIP]
> **Update, December 2026.** The source text was corrected to match the code ([#296](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/296)): the decoupling network removes the 2ω ripple caused by the imperfect quadrature pair, and it is not a harmonic filter. With 5 % third and 3 % fifth harmonic the default loop gave 0.305 Hz RMSE against 0.232 Hz for SRF_PLL; on a clean tone it gave 0.000 Hz against 0.140 Hz. No executed code changed.
>
> **Channel access.** The registered method reads phase a only; no registered estimator reads three measured channels ([#308](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/308), [#226](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/226)). On a sag that affects only phases b and c it therefore sees no sag.

## 💡 Idea

Under unbalanced three-phase voltages, the vector seen by a synchronous-reference-frame PLL is the sum of a
positive-sequence component rotating at $`+\omega`$ and a negative-sequence component rotating at
$`-\omega`$. In the positive frame the latter appears as a $`2\omega`$ oscillation that disturbs the phase
detector. The decoupled double synchronous reference frame (DDSRF) PLL uses two frames, rotating at
$`+\hat\theta`$ and $`-\hat\theta`$. Each sequence is constant in its own frame, so it can be measured
there with a low-pass filter and subtracted, after rotation by $`2\hat\theta`$, from the other frame. The PI
loop then acts on a q-axis signal free of the $`2\omega`$ term.

## 📐 Signal model

Textbook (three-phase), in complex form $`\mathbf v = v_\alpha + j v_\beta`$:

```math
\mathbf v = V^{+} e^{\,j\varphi} + V^{-} e^{-j\varphi},
\qquad
\mathbf v\, e^{-j\hat\theta} = V^{+} e^{\,j(\varphi-\hat\theta)} + V^{-} e^{-j(\varphi+\hat\theta)}
```

Implemented (single-phase): only $`v(t) = A\sin\varphi(t)`$ is measured. A SOGI tuned at $`\hat\omega`$
supplies the pair,

```math
\frac{V_\alpha(s)}{V(s)} = \frac{k\hat\omega s}{s^2 + k\hat\omega s + \hat\omega^2},
\qquad
\frac{V_\beta(s)}{V(s)} = \frac{k\hat\omega^2}{s^2 + k\hat\omega s + \hat\omega^2}
```

An ideal, tuned SOGI gives $`v_\alpha = A\sin\varphi`$, $`v_\beta = -A\cos\varphi`$: a circular trajectory, i.e.
a pure positive sequence with $`V^{-} = 0`$. Any gain or phase error between the two outputs (discretisation,
detuning during transients) turns the circle into an ellipse, which is equivalent to adding a
negative-sequence component at the fundamental. That is the only negative sequence present here.

## ⚙️ Algorithm

```mermaid
flowchart LR
    V["v[n]"] --> SOGI["SOGI-QSG<br/>(forward Euler)"]
    SOGI -- "v_α, v_β" --> PP["Park (+θ̂)<br/>q⁺"]
    SOGI -- "v_α, v_β" --> PN["Park (−θ̂)<br/>d⁻, q⁻"]
    PN --> MA["one-cycle<br/>moving average"]
    MA -- "d̄⁻, q̄⁻" --> DEC["rotate by 2θ̂"]
    PP --> SUB(("−"))
    DEC --> SUB
    SUB -- "q̃⁺" --> PI["PI<br/>Kp, Ki + clamp"]
    PI --> SUM(("+"))
    W0["ω₀"] --> SUM
    SUM -- "ω̂" --> VCO["∫ (mod 2π)"]
    VCO -- "θ̂" --> PP
    VCO -- "θ̂" --> PN
    VCO -- "θ̂" --> DEC
    SUM -- "ω̂" --> SOGI
    SUM --> OUT["f̂ = ω̂ / 2π"]
```

Per sample, with $`\hat\omega`$ and $`\hat\theta`$ from the previous step:

1. **SOGI (forward Euler)** — identical to `SRF_PLL`:

```math
\begin{aligned}
e[n] &= v[n] - v_\alpha[n-1] \\
v_\alpha[n] &= v_\alpha[n-1] + T_s\,\hat\omega\,\bigl(k\,e[n] - v_\beta[n-1]\bigr) \\
v_\beta[n] &= v_\beta[n-1] + T_s\,\hat\omega\, v_\alpha[n-1]
\end{aligned}
```

2. **Two Park projections** (the positive-frame d-axis is not computed):

```math
\begin{aligned}
q^{+} &= -v_\alpha\sin\hat\theta + v_\beta\cos\hat\theta \\
d^{-} &= \phantom{-}v_\alpha\cos\hat\theta - v_\beta\sin\hat\theta, \qquad
q^{-} = v_\alpha\sin\hat\theta + v_\beta\cos\hat\theta
\end{aligned}
```

3. **Moving average** of $`d^{-}`$ and $`q^{-}`$ over $`W = \mathrm{round}(f_s/f_0)`$ samples (running sum),
   giving $`\bar d^{-}, \bar q^{-}`$. The positive sequence appears in this frame at $`2\omega`$ and is averaged
   out; what remains is the negative-sequence phasor.

4. **Decoupling of the q-axis:**

```math
\tilde q^{+} = q^{+} - \bigl(-\bar d^{-}\sin 2\hat\theta + \bar q^{-}\cos 2\hat\theta\bigr)
```

5. **PI, clamps, oscillator:**

```math
\begin{aligned}
u_i[n] &= \mathrm{clip}\bigl(u_i[n-1] + K_i T_s\,\tilde q^{+},\ \pm 2\pi\cdot 20\bigr) \\
\hat\omega[n] &= \mathrm{clip}\bigl(\omega_0 + K_p\,\tilde q^{+} + u_i[n],\ 2\pi\cdot 40,\ 2\pi\cdot 80\bigr) \\
\hat\theta[n] &= \bigl(\hat\theta[n-1] + T_s\,\hat\omega[n]\bigr) \bmod 2\pi, \qquad \hat f[n] = \hat\omega[n]/2\pi
\end{aligned}
```

**Differences from the textbook form.** The original network decouples both frames from each other and
low-pass filters the decoupled signals. Here only the positive q-axis is decoupled, the negative frame is
cleaned by a fixed-length moving average instead, and the window is tied to the nominal frequency
(167 samples at 10 kHz, not an exact 60 Hz period). The sign of the $`\bar q^{-}`$ term in the source
docstring differs from the code; the code (equation above) is the correct rotation.

The loop linearises as in `SRF_PLL`: $`\omega_n = \sqrt{K_i A}`$, $`\zeta = \tfrac{K_p}{2}\sqrt{A/K_i}`$; the defaults
give $`\omega_n = 62.5`$ rad/s (≈ 10 Hz) and $`\zeta = 1`$ at $`A = 1`$ pu.

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f0_pll/ddsrf_pll.py`, class `DDSRFPLLEstimator`.
- **State:** $`v_\alpha, v_\beta`$, $`\hat\theta`$, PI integrator $`u_i`$, $`\hat\omega`$, two $`W`$-sample buffers
  with running sums for $`d^{-}, q^{-}`$ (zero-filled at reset), sample counter.
- **Validity:** `valid` is true after more than `int(2·fs/60) + W` samples (500 samples, 50 ms at 10 kHz) and
  while the estimate is within 40–80 Hz (always true because of the clip, so a saturated estimate is still
  flagged valid).
- **Other outputs:** `phase_rad` is $`\hat\theta`$; `amplitude_pu` is $`\sqrt{v_\alpha^2 + v_\beta^2}`$.
- **Tuning parameters:** `kp` (proportional gain; also the gain from any ripple in $`\tilde q^{+}`$ to
  $`\hat f`$, $`K_p/2\pi`$ Hz per pu), `ki` (integral gain; sets $`\omega_n`$), `k_sogi` (SOGI damping:
  quadrature-generator speed vs. pass-band width).

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, noise-free signals, 10 kHz).
>
> - *Clean tone.* The decoupling cell removes the 120 Hz ripple that `SRF_PLL` shows with the same front
>   end: residual below $`10^{-6}`$ Hz RMS at 55, 58, 60 and 62 Hz and after a 60 → 59.5 Hz step, against
>   ≈ 0.14 Hz RMS for `SRF_PLL`. A −2 Hz/s ramp is followed with about 2 mHz lag.
> - *Harmonics (0.31 Hz RMSE in the demo).* With 5 % third and 3 % fifth harmonic and no noise the output
>   contains 0.33 Hz peak at 120 Hz and 0.27 Hz peak at 240 Hz (0.30 Hz RMS). The SOGI band-pass attenuates
>   a third harmonic only to about 47 % in $`v_\alpha`$ and 16 % in $`v_\beta`$. In the positive frame these
>   components rotate at $`2\omega`$ and $`4\omega`$, they average to zero in the negative frame, so the
>   decoupling cell does not see them, and they reach $`\hat f`$ through $`K_p`$ with no further filtering. The
>   expected 120 Hz term, $`K_p \cdot 0.05 \cdot (0.47+0.16)/2 \,/\, 2\pi \approx 0.31`$ Hz peak, matches the
>   measurement. `SRF_PLL` scores slightly better on this signal (0.23 Hz RMS) only because its own Euler
>   ripple partly cancels the harmonic term at 120 Hz. The docstring's claim of a 20–40 % RMSE reduction
>   under distortion is not supported by this test.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Removes the $`2\omega`$ ripple caused by the non-ideal SOGI quadrature; ripple-free on clean tones, also off-nominal. | No harmonic rejection beyond the SOGI band-pass; harmonic ripple is passed by $`K_p`$ (0.30 Hz RMS in the demo case). |
| Type-2 loop: zero mean error at constant frequency, millihertz lag on a −2 Hz/s ramp. | Not a three-phase DDSRF: single channel, one-way decoupling, moving-average filter. |
| Constant cost per sample (running sums). | Long warm-up (50 ms at 10 kHz); two one-cycle buffers of memory. |
| Anti-windup and output clamps. | Loop gain scales with amplitude; phase jumps produce large transients (0.60 Hz RMSE on the phase-jump coverage row). |
| Provides phase and amplitude estimates. | Raw PI output, no output filter; saturated outputs remain flagged `valid`. |

## 📚 References

1. **(Primary)** P. Rodríguez, J. Pou, J. Bergas, J. I. Candela, R. P. Burgos, D. Boroyevich, "Decoupled double synchronous reference frame PLL for power converters control," IEEE Trans. Power Electronics, vol. 22, no. 2, 2007.
2. M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "A new single-phase PLL structure based on second order generalized integrator," IEEE PESC, 2006. (SOGI quadrature generator.)
3. R. Teodorescu, M. Liserre, P. Rodríguez, *Grid Converters for Photovoltaic and Wind Power Systems*, Wiley-IEEE Press, 2011.
4. S. Golestan, J. M. Guerrero, J. C. Vasquez, "Three-phase PLLs: A review of recent advances," IEEE Trans. Power Electronics, vol. 32, no. 3, 2017.
5. F. Milano, Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020, Ch. 3.

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `kp` | `125.0` | `31.4`, `62.8`, `125`, `250`, `500` | PI proportional gain. ωn ≈ Kp·A/2. |
| `ki` | `3906.25` | `250`, `1000`, `3906`, `15625` | PI integral gain. Critical damping: Ki = Kp²/4. |
| `k_sogi` | `1.414` | `0.5`, `0.707`, `1`, `1.414`, `2` | SOGI damping factor k (√2 → critically damped). |

## 📈 Simulation

![DDSRF_PLL on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/DDSRF_PLL.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 28.2 mHz | 50.0 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 29.9 mHz | 50.0 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 312.3 mHz | 50.0 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 90.5 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 46.1 mHz | 99.0 % |
| `G1_E2_Gaussian_Noise` | 83.9 mHz | 97.5 % |
| `G2_E6_Freq_Step_60_to_59p5` | 79.9 mHz | 97.5 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 46.1 mHz | 99.0 % |
| `G3_E12_Phase_Jump` | 595.3 mHz | 97.5 % |
| `G3_E14_Noise_Harmonics` | 232.1 mHz | 97.5 % |
| `IBR_Nightmare` | 903.6 mHz | 99.0 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("DDSRF_PLL").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method DDSRF_PLL --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-ddsrf_pll
```

---

⬅️ [DSOGI_FLL](Estimator-DSOGI_FLL) · [All estimators](Estimators) · [EPLL](Estimator-EPLL) ➡️
