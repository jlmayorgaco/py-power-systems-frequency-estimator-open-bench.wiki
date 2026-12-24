<p align="center"><img src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/banner.png" alt="OpenFreqBench Wiki" width="100%"></p>

[🏠 Home](Home) › **Theory & Math**

# Theory & Math: what is "the frequency" of a power system?

![reference](https://img.shields.io/badge/main%20reference-Milano%20%26%20Ortega%202020-1F3B64) ![level](https://img.shields.io/badge/level-graduate-227357) ![reading time](https://img.shields.io/badge/reading%20time-15%20min-6B7280)

Every estimator in this wiki answers the same question: *given voltage samples, what is the frequency right now?* Before comparing answers, the question itself needs care. This page fixes the definitions and notation used on every [estimator page](Estimators).

The conceptual backbone follows **F. Milano and Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control* (Wiley-IEEE Press, 2020)**, cited below as *Milano & Ortega*. Chapter pointers are given at the end of each section.

**Contents:** [1. A stationary sinusoid](#1-a-stationary-sinusoid) · [2. Instantaneous frequency](#2-instantaneous-frequency-and-rocof) · [3. Why frequency moves](#3-why-frequency-moves-the-swing-equation) · [4. Frequency differs from bus to bus](#4-frequency-differs-from-bus-to-bus-the-frequency-divider) · [5. From samples to an estimate](#5-from-samples-to-an-estimate) · [6. What limits any estimator](#6-what-limits-any-estimator) · [7. How error is measured](#7-how-error-is-measured) · [References](#-references)

---

## 1. A stationary sinusoid

In steady state the voltage at a bus is

```math
v(t) = A\cos(\omega_0 t + \varphi_0), \qquad \omega_0 = 2\pi f_0 ,
```

and "frequency" is unambiguous: the number of cycles per second, $`f_0`$, equal to 50 or 60 Hz. The equivalent **phasor** is the complex constant $`\bar V = \tfrac{A}{\sqrt 2}e^{j\varphi_0}`$, and the three-phase system can be written in a rotating $`dq`$ frame where all quantities are constant.

This picture is exact only when amplitude and phase are constant. Every interesting case for a benchmark breaks that assumption.

> 📖 *Milano & Ortega*, Ch. 1 "Frequency in Power Systems": conventional definitions, alternating current, reference frequency, transforms.

## 2. Instantaneous frequency and ROCOF

Let amplitude and phase vary in time:

```math
v(t) = A(t)\cos\big(\varphi(t)\big) + \sum_{h\ge 2} A_h(t)\cos\big(h\,\varphi(t) + \phi_h\big) + w(t)
```

where the sum holds harmonics and $`w(t)`$ is noise. The **instantaneous frequency** of the fundamental and its **rate of change (ROCOF)** are defined from the phase:

```math
f(t) = \frac{1}{2\pi}\frac{d\varphi(t)}{dt}, \qquad \mathrm{ROCOF}(t) = \frac{df(t)}{dt} = \frac{1}{2\pi}\frac{d^2\varphi(t)}{dt^2}.
```

Three consequences shape the whole benchmark:

1. **The split into $`A(t)`$ and $`\varphi(t)`$ is not unique.** A single real signal can be written with many amplitude/phase pairs. Each estimator family makes its own choice (analytic signal, quadrature generator, state model, sinusoidal fit), so methods can disagree during a transient without any of them being "wrong".
2. **A phase jump has no finite frequency.** If $`\varphi`$ steps by $`\Delta\varphi`$, its derivative is an impulse. Any real estimator turns that impulse into a finite spike whose height depends on its own memory length: a mean over a window $`T_w`$ reports an extra $`\Delta\varphi / (2\pi T_w)`$.
3. **Frequency is a property of an interval, never of a single sample.** Deciding how long to look is the core design choice of every method.

![The same event seen through three definitions](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/theory_definitions.png)

*A 20° phase jump at 200 ms followed by a −2 Hz/s ramp. The dashed line is the derivative of the fundamental phase with the jump excluded. The two solid lines are causal averages of the true phase over one and six cycles: with no noise and perfect phase knowledge, they still differ by several hertz for a while.*

> [!NOTE]
> OpenFreqBench scores against the dashed curve: *the regular derivative of the fundamental phase divided by 2π, excluding the impulse at a phase step*. The reference is analytic for synthetic scenarios and is never shown to the estimator.

> 📖 *Milano & Ortega*, Ch. 1 and Ch. 10 "Frequency in Power Systems" (definitions and final remarks).

## 3. Why frequency moves: the swing equation

Frequency is the electrical image of rotor speed. For a synchronous machine with inertia constant $`H`$ (seconds), per-unit speed $`\omega`$, mechanical power $`p_m`$ and electrical power $`p_e`$:

```math
2H\,\frac{d\omega}{dt} = p_m - p_e - D(\omega - 1).
```

Summing over machines gives the **centre-of-inertia (COI) frequency**

```math
\omega_{\mathrm{COI}} = \frac{\sum_i H_i\,\omega_i}{\sum_i H_i}, \qquad
\left.\frac{df}{dt}\right|_{t=0^+} \approx -\frac{f_0\,\Delta P}{2\,H_{\mathrm{sys}}\,S_{\mathrm{sys}}}
```

for a sudden loss of generation $`\Delta P`$. The second expression is why this benchmark exists: **inverter-based resources (IBRs) add power without adding inertia**, so $`H_{\mathrm{sys}}`$ falls, ROCOF grows, and protection and control have less time to act. An estimator that needs 100 ms to settle was acceptable in a 5 s-inertia grid; it may not be in a low-inertia one.

| System inertia $`H_{\mathrm{sys}}`$ | ROCOF after losing 5 % of generation (60 Hz) |
|---|---|
| 6 s | −0.25 Hz/s |
| 3 s | −0.50 Hz/s |
| 1.5 s | −1.00 Hz/s |

> 📖 *Milano & Ortega*, Ch. 2 "Power System Model" and Ch. 4 "Frequency Control".

## 4. Frequency differs from bus to bus: the frequency divider

During a transient, machines swing against each other and **each bus has its own frequency**. Milano and Ortega's *frequency divider formula* expresses the bus frequency deviations $`\Delta\boldsymbol\omega_B`$ as a weighted combination of the generator rotor-speed deviations $`\Delta\boldsymbol\omega_G`$, with weights fixed by the network susceptances:

```math
\Delta\boldsymbol\omega_B = -\big(\mathbf B_{BB} + \mathbf B_{B0}\big)^{-1}\,\mathbf B_{BG}\;\Delta\boldsymbol\omega_G .
```

$`\mathbf B_{BB}`$ is the network susceptance matrix, $`\mathbf B_{BG}`$ couples buses to the machines' internal nodes, and $`\mathbf B_{B0}`$ holds the machines' internal reactances at their terminal buses. It behaves like a voltage divider: a bus electrically close to a machine follows that machine's speed.

Two lessons for a measurement benchmark:

- A local estimate is a **local quantity**. Comparing a PMU at one bus with the COI frequency mixes estimator error with genuine spatial variation.
- A model-based reference (the divider) and a signal-based estimate (PLL, DFT, Kalman…) are different objects. OpenFreqBench tests the second kind, on a waveform whose phase is known by construction.

> 📖 *Milano & Ortega*, Ch. 5 "Frequency Divider Formula" and Ch. 6 "Frequency Makers and Frequency Takers"; F. Milano, Á. Ortega, "Frequency divider," *IEEE Trans. Power Systems*, vol. 32, no. 2, 2017.

## 5. From samples to an estimate

A device sees samples $`v[n] = v(nT_s)`$ with $`T_s = 1/f_s`$ and must output $`\hat f[n]`$ using only $`v[0..n]`$. The workhorse in converters and in dynamic simulations is the **phase-locked loop**: a phase detector, a loop filter (usually PI) and an oscillator.

```mermaid
flowchart LR
  V["v[n]"] --> PD["Phase detector<br/>e ≈ φ − φ̂"]
  PD --> LF["Loop filter<br/>kp + ki/s"]
  LF --> W["ω̂ = ω₀ + Δω̂"]
  W --> INT["Integrator 1/s"]
  INT --> TH["φ̂"]
  TH --> PD
  W --> OUT["f̂ = ω̂ / 2π"]
```

Linearised around lock, the loop is a second-order low-pass from true to estimated phase:

```math
\frac{\hat\varphi(s)}{\varphi(s)} = \frac{k_p s + k_i}{s^2 + k_p s + k_i}, \qquad \omega_n = \sqrt{k_i}, \quad \zeta = \frac{k_p}{2\sqrt{k_i}} .
```

Faster loops ($`\omega_n\uparrow`$) track ramps better and pass more noise and harmonics. The other families move the same trade-off to a different knob:

| Family | What it assumes | The knob that trades speed for noise | Pages |
|---|---|---|---|
| 🔁 Loops | A locked oscillator can follow the grid | Loop bandwidth $`\omega_n`$ | [SRF-PLL](Estimator-SRF_PLL), [SOGI-PLL](Estimator-SOGI_PLL), [EPLL](Estimator-EPLL) … |
| 🎯 Kalman | A state model plus Gaussian noise | Ratio of process to measurement noise $`Q/R`$ | [EKF](Estimator-EKF_Freq), [UKF](Estimator-UKF) … |
| 📊 Window / spectral | The signal is stationary inside a window | Window length $`N`$ and shape | [IpDFT](Estimator-IpDFT), [TFT](Estimator-TFT) … |
| ⏱️ Time domain / recursive | Crossings or a sinusoidal fit carry the period | Averaging length, forgetting factor $`\lambda`$ | [Zero crossing](Estimator-ZeroCrossing), [RLS](Estimator-RLS) … |
| 🧮 Parametric | A few complex exponentials span the data | Model order and window | [Prony](Estimator-Prony), [ESPRIT](Estimator-ESPRIT) … |
| 🌊 Time-frequency | An analytic signal or energy operator is meaningful | Filter length, smoothing | [Hilbert](Estimator-Hilbert_IF), [TKEO](Estimator-TKEO_DESA2) |
| 🤖 Data-driven | Training data cover the operating range | Window, model capacity | [MLP](Estimator-MLP_Window), [Koopman](Estimator-Koopman_RKDPMU) … |

> 📖 *Milano & Ortega*, Ch. 3 "Dynamic State Estimation" (estimation of bus frequencies) and Ch. 8.

## 6. What limits any estimator

**Noise.** For a single tone of amplitude $`A`$ in white Gaussian noise of variance $`\sigma^2`$, observed over $`N`$ samples, no unbiased estimator can beat the Cramér–Rao bound (Rife & Boorstyn, 1974):

```math
\operatorname{var}(\hat f) \;\ge\; \frac{6\,f_s^2}{(2\pi)^2\,\mathrm{SNR}\;N\,(N^2-1)}, \qquad \mathrm{SNR} = \frac{A^2}{2\sigma^2}.
```

The standard deviation falls as $`N^{-3/2}`$: doubling the window cuts the noise floor by about 2.8.

![Cramér–Rao bound versus window length](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/theory_crlb.png)

| Window at $`f_s`$ = 10 kHz | Bound on std of $`\hat f`$ at 40 dB SNR |
|---|---|
| 1 cycle (16.7 ms, $`N`$ = 167) | ≈ 18 mHz |
| 6 cycles (100 ms, $`N`$ = 1000) | ≈ 1.2 mHz |

**Dynamics.** A window of length $`T_w`$ that averages a ramp of slope $`R`$ lags by half its length, giving a bias of about $`R\,T_w/2`$. With $`R`$ = −2 Hz/s and a 100 ms window that is 100 mHz, far above the noise floor in the table.

**The trade-off.** Total error is roughly noise ($`\propto T_w^{-3/2}`$) plus lag ($`\propto T_w`$). Short windows are fast and noisy, long windows are quiet and late. Every tuning parameter on every estimator page is a way of choosing a point on this curve, and that is the *latency–robustness trade-off* the project's paper measures.

**Interference.** Harmonics, interharmonics, DC offset and amplitude steps are not noise: they are structured and can bias an estimator indefinitely. Robustness to them depends on the method's signal model, which is why the [scenario set](Scenarios-and-Metrics) includes them separately.

## 7. How error is measured

With reference $`f[n]`$ and estimate $`\hat f[n]`$, scored only where the estimator marks its output valid:

```math
\mathrm{FE}[n] = \hat f[n] - f[n], \qquad
\mathrm{RMSE} = \sqrt{\frac{1}{|\mathcal V|}\sum_{n\in\mathcal V} \mathrm{FE}[n]^2}, \qquad
\mathrm{RFE}[n] = \widehat{\mathrm{ROCOF}}[n] - \mathrm{ROCOF}[n].
```

For phasor-producing methods, IEEE/IEC 60255-118-1 also defines the **total vector error**

```math
\mathrm{TVE} = \sqrt{\frac{(\hat X_r - X_r)^2 + (\hat X_i - X_i)^2}{X_r^2 + X_i^2}} .
```

Two rules keep comparisons fair, and both are enforced by the benchmark rather than left to the reader:

- **Causality.** An output at sample $`n`$ may use only samples up to $`n`$. A windowed method that describes the window centre must be reported with its **structural latency**, never shifted in time to look better.
- **Same support.** Methods become valid at different times and some report only once per block. Scores are compared on a declared window, and the number of scored samples is reported next to every error.

Details and the scenario list are on [Scenarios & Metrics](Scenarios-and-Metrics).

---

## 📚 References

1. F. Milano, Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020. **Main reference for this page.**
2. F. Milano, Á. Ortega, "Frequency divider," *IEEE Trans. Power Systems*, vol. 32, no. 2, 2017.
3. F. Milano, F. Dörfler, G. Hug, D. J. Hill, G. Verbič, "Foundations and challenges of low-inertia systems," *Power Systems Computation Conference (PSCC)*, 2018.
4. P. Kundur, *Power System Stability and Control*, McGraw-Hill, 1994.
5. D. C. Rife, R. R. Boorstyn, "Single-tone parameter estimation from discrete-time observations," *IEEE Trans. Information Theory*, vol. 20, no. 5, 1974.
6. B. Boashash, "Estimating and interpreting the instantaneous frequency of a signal," *Proceedings of the IEEE*, vol. 80, no. 4, 1992.
7. A. G. Phadke, J. S. Thorp, *Synchronized Phasor Measurements and Their Applications*, Springer, 2008.
8. IEEE/IEC 60255-118-1:2018, "Measuring relays and protection equipment — Part 118-1: Synchrophasor for power systems — Measurements."
9. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," *SGSMA 2026*, IEEE. [doi:10.1109/SGSMA65955.2026.11618772](https://doi.org/10.1109/SGSMA65955.2026.11618772)

---

Next: [Estimator catalog](Estimators) ➡️
