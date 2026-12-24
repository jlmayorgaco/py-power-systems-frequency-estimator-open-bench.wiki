<p align="center"><img src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/banner.png" alt="OpenFreqBench Wiki" width="100%"></p>

[🏠 Home](Home) › **Literature Review**

# Literature Review: frequency estimation in power systems

![scope](https://img.shields.io/badge/scope-1958%E2%80%932026-1F3B64) ![families](https://img.shields.io/badge/method%20families-7-245780) ![status](https://img.shields.io/badge/status-living%20document-6CBE45)

This page maps the literature behind the 40 methods in the registry: which problem each family was invented for, which paper introduced it, and what remains unsettled. It is a **narrative review organised by method family**, written to support the estimator pages. It is not yet a systematic review: the search protocol in [§7](#7-towards-a-systematic-review) is the plan for turning it into one.

**Contents:** [1. Questions](#1-research-questions) · [2. Sixty years in one timeline](#2-sixty-years-in-one-timeline) · [3. The families](#3-the-families) · [4. Standards](#4-standards-and-what-they-do-not-cover) · [5. Benchmarks and reviews](#5-earlier-comparisons-and-reviews) · [6. Open problems](#6-open-problems) · [7. Protocol](#7-towards-a-systematic-review) · [8. Bibliography](#8-bibliography)

---

## 1. Research questions

| | Question | Where the wiki answers it |
|---|---|---|
| **RQ1** | Which signal model does each estimator family assume, and when does that model break? | [Theory & Math](Theory-and-Math), each [estimator page](Estimators) |
| **RQ2** | How do families trade latency against robustness to noise, harmonics and phase jumps? | [§3](#3-the-families), [Scenarios & Metrics](Scenarios-and-Metrics) |
| **RQ3** | Are published comparisons reproducible and fair (same input, causal, tuned on separate data)? | [§5](#5-earlier-comparisons-and-reviews) |
| **RQ4** | What changes when the grid is dominated by inverter-based resources? | [§6](#6-open-problems) |
| **RQ5** | Do data-driven estimators add something that model-based ones cannot? | [§3.7](#37--data-driven-methods), [§6](#6-open-problems) |

## 2. Sixty years in one timeline

```mermaid
timeline
    title Landmarks behind the methods in the registry
    1958–1960 : Goertzel single-bin DFT : Kalman filter
    1979–1986 : Interpolated FFT (Jain) : Recursive DFT phasor and frequency (Phadke, Thorp, Adamiak) : Kalman for phasors and frequency (Girgis, Hwang) : Least error squares (Sachdev, Giray) : MUSIC (Schmidt)
    1989–1993 : ESPRIT (Roy, Kailath) : Teager–Kaiser energy operator : Prony for power systems (Hauer) : Zero crossing with harmonics (Begović) : DESA (Maragos)
    1997–2004 : SRF-PLL (Kaura, Blasko) : Extended complex Kalman (Dash) : EPLL (Karimi-Ghartemani) : Unscented filter (Julier, Uhlmann)
    2006–2011 : SOGI-PLL (Ciobotaru) : SOGI-FLL and DSOGI (Rodríguez) : DDSRF-PLL : Adaptive notch filter (Mojiri) : Cubature Kalman (Arasaratnam, Haykin) : Taylor–Fourier (de la O Serna) : IEEE C37.118.1
    2014–2020 : Enhanced IpDFT (Romano, Paolone) : PLL reviews (Golestan) : Frequency divider (Milano, Ortega) : IEC/IEEE 60255-118-1 : Milano and Ortega book
    2026 : OpenFreqBench paper at SGSMA
```

Two shifts are visible. Until the 1990s the driver was **relaying and metering** on a grid of synchronous machines: slow dynamics, harmonics as the main nuisance. From the late 1990s the driver became **converter synchronisation**, and with it loops that must lock within a cycle. Since about 2015 the question has widened to the **system level**: with less inertia, frequency itself moves faster and differs more from bus to bus.

## 3. The families

```mermaid
flowchart TB
  ROOT["Frequency estimators"] --> TD["Time domain"]
  ROOT --> FD["Frequency domain"]
  ROOT --> MB["Model based"]
  ROOT --> DD["Data driven"]
  TD --> ZC["Zero crossing<br/>interpolated ZC"]
  TD --> TK["Energy operators<br/>Hilbert, TKEO"]
  FD --> DFT["DFT family<br/>FFT peak, IpDFT, Goertzel, RDFT"]
  FD --> TF["Dynamic phasor<br/>Taylor–Fourier"]
  FD --> SUB["Subspace<br/>Prony, MUSIC, ESPRIT"]
  MB --> LOOP["Loops<br/>PLL, FLL, ANF"]
  MB --> KF["Kalman<br/>LKF, EKF, UKF, CKF"]
  MB --> LS["Least squares<br/>WLS, RLS, VFF-RLS"]
  DD --> NN["Regressors on a window"]
  DD --> KO["Koopman / DMD"]
```

### 3.1 ⏱️ Time-domain methods

**Idea.** Measure the period directly from zero crossings.
**Origin.** The oldest technique, standard in electromechanical and early digital relays. Begović, Djurić, Dunlap and Phadke (1993) analysed its behaviour with harmonics and proposed refinements that still frame the discussion.
**Strength.** Trivial cost, no model, no tuning beyond averaging.
**Weakness.** Information is taken only twice per cycle, so latency is at least half a cycle and the estimate is sensitive to anything that moves the crossing: noise, harmonics, DC offset.
**In the registry:** [Zero crossing](Estimator-ZeroCrossing), [Interpolated ZC](Estimator-IZC).

### 3.2 📊 DFT-based and window methods

**Idea.** Over a window, the phase of the fundamental DFT bin rotates at a rate proportional to the frequency deviation; or the peak location is refined by interpolating neighbouring bins.
**Origin.** Phadke, Thorp and Adamiak (1983) derived phasor, frequency and ROCOF from a recursive DFT, which founded synchrophasor measurement. Jain, Collins and Davis (1979) and Grandke (1983) introduced interpolation for windowed signals. Harris (1978) is the reference on window choice. Romano and Paolone (2014) compensated the image-component leakage that limits short-window IpDFT.
**Strength.** Excellent harmonic rejection when the window spans whole cycles; well understood statistics.
**Weakness.** Assumes stationarity inside the window. Off-nominal frequency causes leakage, and dynamics inside the window bias the result.
**Extension.** The dynamic phasor replaces the constant phasor by a Taylor polynomial inside the window (de la O Serna, 2007; Platas-Garza and de la O Serna, 2010), giving frequency and ROCOF as derivatives of the fitted phase.
**In the registry:** [FFT peak](Estimator-FFTPeak), [IpDFT](Estimator-IpDFT), [Goertzel](Estimator-Goertzel), [Recursive DFT](Estimator-RDFT), [Dynamic phasor](Estimator-DynamicPhasor), [TFT](Estimator-TFT).

### 3.3 🔁 Phase- and frequency-locked loops

**Idea.** A feedback loop drives an internal oscillator until its phase matches the grid's. Frequency is a state of the loop.
**Origin.** Kaura and Blasko (1997) and Chung (2000) established the synchronous-reference-frame PLL for grid converters. For single-phase signals a quadrature signal has to be created: Ciobotaru, Teodorescu and Blaabjerg (2006) used the second-order generalized integrator (SOGI). Rodríguez and co-authors turned the SOGI into a frequency-locked loop and extended it to unbalanced grids (DSOGI, 2006), to double synchronous frames with decoupling (DDSRF, 2007) and to multiple harmonics (MSOGI, 2011). Karimi-Ghartemani and Iravani (2004) proposed the enhanced PLL, which also tracks amplitude. Mojiri, Karimi-Ghartemani and Bakhshai (2007) framed the problem as an adaptive notch filter.
**Strength.** Constant cost per sample, continuous output, natural fit for converter control.
**Weakness.** One bandwidth controls both speed and noise rejection. Phase jumps produce a large transient in the frequency state. Stability is a property of the tuning.
**Reviews.** Golestan, Guerrero and Vasquez (2017) cover three-phase and single-phase PLLs in two companion papers. Teodorescu, Liserre and Rodríguez (2011) is the textbook.
**System view.** Milano and Ortega (2020, Ch. 3) discuss the PLL as the practical estimator of bus frequency and the delay and noise it introduces into control loops.
**In the registry:** [SRF-PLL](Estimator-SRF_PLL), [SOGI-PLL](Estimator-SOGI_PLL), [SOGI-FLL](Estimator-SOGI_FLL), [DSOGI-FLL](Estimator-DSOGI_FLL), [DDSRF-PLL](Estimator-DDSRF_PLL), [EPLL](Estimator-EPLL), [ANF](Estimator-ANF).

### 3.4 🎯 Kalman filters

**Idea.** Write the sinusoid as a state-space model, with frequency as a state, and let the filter balance model against measurement.
**Origin.** Kalman (1960). Girgis and Hwang (1984) applied linear and nonlinear Kalman filtering to phasors and frequency deviation and discussed its limits. Dash, Pradhan and Panda (1999) used an extended complex Kalman filter for distorted signals; Routray, Pradhan and Rao (2002) proposed a variant aimed at the same problem. For stronger nonlinearity, the unscented (Julier and Uhlmann, 2004) and cubature (Arasaratnam and Haykin, 2009) filters replace linearisation by deterministic sampling. Adaptive schemes estimate the noise covariances online (Mehra, 1970; Mohamed and Schwarz, 1999).
**Strength.** Optimal for the assumed model and Gaussian noise; gives a covariance with the estimate; ROCOF can be a state.
**Weakness.** Performance is set by $`Q`$ and $`R`$, which are rarely known. Model mismatch (harmonics, phase jumps) is not noise and can bias or destabilise the filter.
**In the registry:** [LKF](Estimator-LKF), [EKF](Estimator-EKF_Freq), [UKF](Estimator-UKF), [CKF](Estimator-CKF), [Adaptive EKF](Estimator-Adaptive_EKF), [RAEKF](Estimator-RAEKF).

### 3.5 📉 Least-squares and recursive methods

**Idea.** Fit a sinusoidal (or linearised) model to recent samples by least squares, in a block or recursively with a forgetting factor.
**Origin.** Sachdev and Giray (1985) for the least-error-squares frequency relay. Terzija, Djurić and Kovačević (1994) used a Newton-type nonlinear fit. Recursive least squares is covered in Haykin's *Adaptive Filter Theory*; variable forgetting factors go back to Fortescue, Kershenbaum and Ydstie (1981), with a robust variant by Paleologu, Benesty and Ciochină (2008).
**Strength.** Transparent model, cheap recursion, forgetting factor gives a direct speed knob.
**Weakness.** A fixed forgetting factor is a fixed compromise; variable schemes add parameters of their own.
**In the registry:** [WLS](Estimator-WLS), [RLS](Estimator-RLS), [VFF-RLS](Estimator-RLS_VFF).

### 3.6 🧮 Parametric and time-frequency methods

**Idea (parametric).** Model the window as a sum of complex exponentials and read frequencies from the roots or the signal subspace.
**Origin.** Prony's method was brought to power-system ringdown analysis by Hauer, Demeure and Scharf (1990). MUSIC (Schmidt, 1986) and ESPRIT (Roy and Kailath, 1989) come from array processing. Stoica and Moses (2005) is the standard text.
**Strength.** Resolution beyond the DFT limit on short windows; can separate close interharmonics.
**Weakness.** Model order must be chosen; cost grows with the cube of the subspace size; sensitive to coloured noise.

**Idea (time-frequency).** Define instantaneous frequency directly from the analytic signal (Boashash, 1992) or from the Teager–Kaiser energy operator (Kaiser, 1990; Maragos, Kaiser and Quatieri, 1993).
**Strength.** Almost no memory, so almost no delay.
**Weakness.** Differentiation amplifies noise; a single-component signal is assumed.
**In the registry:** [Prony](Estimator-Prony), [MUSIC](Estimator-MUSIC), [ESPRIT](Estimator-ESPRIT), [Hilbert](Estimator-Hilbert_IF), [TKEO DESA-2](Estimator-TKEO_DESA2).

### 3.7 🤖 Data-driven methods

**Idea.** Learn the map from a window of samples to frequency, or identify a linear operator that advances the signal (Koopman / dynamic mode decomposition; Schmid, 2010).
**Background.** The architectures come from general sequence modelling: LSTM (Hochreiter and Schmidhuber, 1997), GRU (Cho et al., 2014), temporal convolutional networks (Bai, Kolter and Koltun, 2018), the transformer (Vaswani et al., 2017), echo state networks (Jaeger, 2001), and physics-informed training (Raissi, Perdikaris and Karniadakis, 2019).
**Strength.** No explicit signal model, so in principle robust to disturbances that are hard to model.
**Weakness.** Results depend on the training distribution, which is rarely published with enough detail to reproduce; generalisation outside it is untested; latency equals the input window.

> [!WARNING]
> The data-driven entries in the registry are **baselines with limited provenance**, and their pages say exactly what each one computes. Read them before citing any number: see [MLP window](Estimator-MLP_Window) for the shared pipeline, [Koopman](Estimator-Koopman_RKDPMU) and [PI-GRU](Estimator-PI_GRU).

### Summary: what each family buys

| Family | Typical latency | Noise | Harmonics | Phase jump | Cost per sample | Main knob |
|---|---|---|---|---|---|---|
| ⏱️ Zero crossing | ≥ ½ cycle | 🔴 weak | 🔴 weak | 🟡 one bad period | very low | cycles averaged |
| 📊 DFT / window | window length | 🟢 strong | 🟢 strong on whole cycles | 🟡 smeared over the window | low to medium | window length, shape |
| 🔁 Loops | set by bandwidth | 🟡 | 🟡 depends on prefilter | 🔴 large transient | very low | loop bandwidth |
| 🎯 Kalman | set by $`Q/R`$ | 🟢 if model holds | 🔴 unless modelled | 🔴 model mismatch | low | $`Q`$, $`R`$ |
| 📉 Least squares | window or $`1/(1-\lambda)`$ | 🟢 | 🟡 | 🟡 | low to medium | $`\lambda`$, window |
| 🧮 Parametric | window length | 🟡 | 🟢 if order is right | 🟡 | high | model order |
| 🌊 Time-frequency | a few samples plus smoothing | 🔴 weak | 🔴 weak | 🟡 short spike | very low | smoothing length |
| 🤖 Data-driven | input window | depends on training | depends on training | depends on training | medium to high | training set |

*Qualitative, from the cited literature. It is a reading guide, not a result of this benchmark.*

## 4. Standards and what they do not cover

| Document | What it specifies |
|---|---|
| IEEE C37.118.1-2011 and amendment C37.118.1a-2014 | Synchrophasor, frequency and ROCOF measurement requirements for P (protection) and M (measurement) classes |
| IEC/IEEE 60255-118-1:2018 | The joint successor: test signals (steady state, modulation, ramp, step), error definitions (TVE, FE, RFE), response time and delay limits |

The standards define **compliance tests for a device**, with one disturbance at a time. They leave open three things this project cares about: disturbances that overlap, as in converter-dominated grids; a common, public implementation of the estimators being compared; and the statistics of a comparison (how many trials, how to pair them, how to tune).

## 5. Earlier comparisons and reviews

Comparisons of frequency estimators are common in the literature, usually inside a paper that proposes a new method. Typical limitations, which motivate the design rules on [Scenarios & Metrics](Scenarios-and-Metrics):

| Limitation | Consequence |
|---|---|
| The new method is tuned by its authors, the baselines are not | Results favour the proposal |
| Each method is tested on a different signal or noise draw | Differences mix method and luck |
| Window-centred estimates are compared with causal ones without stating the delay | Latency is hidden as accuracy |
| Single run, no uncertainty | No way to tell a real difference from noise |
| Code and signals are not published | The comparison cannot be repeated |

Golestan, Guerrero and Vasquez (2017) review PLLs in depth; Phadke and Thorp (2008) cover the DFT lineage. The project's own contribution is a paired, tuned comparison of 16 estimators across 34 scenarios with public code (Mayorga Taborda, Africano Rodriguez and Jimenez, 2026). See [Research & Citation](Research-and-Citation).

## 6. Open problems

1. **What is the reference during a fast transient?** With phase jumps and sub-cycle dynamics, "true frequency" depends on the definition ([Theory & Math §2](Theory-and-Math#2-instantaneous-frequency-and-rocof)). Milano and Ortega (2020, Ch. 1 and 10) argue that the definition itself deserves attention.
2. **Latency versus robustness as a joint objective.** Lowest RMSE and shortest time above a protection threshold can point to different methods, as the project's paper reports.
3. **Local versus system frequency.** The frequency divider (Milano and Ortega, 2017) gives a model-based bus frequency. How signal-based estimates relate to it under converter-dominated conditions is open.
4. **ROCOF.** Differentiating a frequency estimate amplifies noise. Standards treat ROCOF error separately and it remains the hardest quantity to measure fast.
5. **Fair evaluation of learned estimators.** Training provenance, separation of tuning and test scenarios, and behaviour outside the training range are rarely reported.
6. **Hybrid schemes.** Switching or blending a fast and a robust estimator is common in practice and thinly covered in comparative studies.

## 7. Towards a systematic review

The plan for upgrading this page, following the usual steps of a systematic literature review:

| Step | Plan | Status |
|---|---|---|
| 1. Questions | RQ1–RQ5 above | ✅ defined |
| 2. Sources | Scopus, IEEE Xplore, Web of Science | ⬜ pending |
| 3. Search string | `("frequency estimation" OR "frequency tracking" OR "frequency measurement") AND ("power system" OR "grid" OR "PMU" OR "synchrophasor") AND (PLL OR Kalman OR DFT OR "least squares" OR Prony OR "neural network")` | ⬜ to be refined |
| 4. Inclusion | Peer-reviewed, proposes or compares a frequency estimator for power-system voltage or current signals | ⬜ pending |
| 5. Exclusion | Mechanical or radar frequency estimation, load-frequency control without an estimator | ⬜ pending |
| 6. Extraction | Family, signal model, test signals, sampling rate, tuning procedure, code availability | ⬜ pending |
| 7. Synthesis | Bibliometric trends and a comparison table per family | ⬜ pending |

> [!NOTE]
> No bibliometric counts are reported here because the database search has not been run yet. Numbers will be added only with the exported query, date and record count.

## 8. Bibliography

**Foundations and system view**

1. F. Milano, Á. Ortega Manjavacas, *Frequency Variations in Power Systems: Modeling, State Estimation, and Control*, Wiley-IEEE Press, 2020.
2. F. Milano, Á. Ortega, "Frequency divider," *IEEE Trans. Power Systems*, vol. 32, no. 2, 2017.
3. F. Milano, F. Dörfler, G. Hug, D. J. Hill, G. Verbič, "Foundations and challenges of low-inertia systems," *PSCC*, 2018.
4. A. G. Phadke, J. S. Thorp, *Synchronized Phasor Measurements and Their Applications*, Springer, 2008.
5. D. C. Rife, R. R. Boorstyn, "Single-tone parameter estimation from discrete-time observations," *IEEE Trans. Information Theory*, vol. 20, no. 5, 1974.
6. B. Boashash, "Estimating and interpreting the instantaneous frequency of a signal," *Proceedings of the IEEE*, vol. 80, no. 4, 1992.

**Time domain and DFT**

7. M. M. Begović, P. M. Djurić, S. Dunlap, A. G. Phadke, "Frequency tracking in power networks in the presence of harmonics," *IEEE Trans. Power Delivery*, vol. 8, no. 2, 1993.
8. A. G. Phadke, J. S. Thorp, M. G. Adamiak, "A new measurement technique for tracking voltage phasors, local system frequency, and rate of change of frequency," *IEEE Trans. Power Apparatus and Systems*, vol. PAS-102, no. 5, 1983.
9. G. Goertzel, "An algorithm for the evaluation of finite trigonometric series," *The American Mathematical Monthly*, vol. 65, no. 1, 1958.
10. F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," *Proceedings of the IEEE*, vol. 66, no. 1, 1978.
11. V. K. Jain, W. L. Collins, D. C. Davis, "High-accuracy analog measurements via interpolated FFT," *IEEE Trans. Instrumentation and Measurement*, vol. 28, no. 2, 1979.
12. T. Grandke, "Interpolation algorithms for discrete Fourier transforms of weighted signals," *IEEE Trans. Instrumentation and Measurement*, vol. 32, no. 2, 1983.
13. P. Romano, M. Paolone, "Enhanced interpolated-DFT for synchrophasor estimation in FPGAs: Theory, implementation, and validation of a PMU prototype," *IEEE Trans. Instrumentation and Measurement*, vol. 63, no. 12, 2014.
14. J. A. de la O Serna, "Dynamic phasor estimates for power system oscillations," *IEEE Trans. Instrumentation and Measurement*, vol. 56, no. 5, 2007.
15. M. A. Platas-Garza, J. A. de la O Serna, "Dynamic phasor and frequency estimates through maximally flat differentiators," *IEEE Trans. Instrumentation and Measurement*, vol. 59, no. 7, 2010.

**Loops**

16. V. Kaura, V. Blasko, "Operation of a phase locked loop system under distorted utility conditions," *IEEE Trans. Industry Applications*, vol. 33, no. 1, 1997.
17. S.-K. Chung, "A phase tracking system for three phase utility interface inverters," *IEEE Trans. Power Electronics*, vol. 15, no. 3, 2000.
18. M. Karimi-Ghartemani, M. R. Iravani, "A method for synchronization of power electronic converters in polluted and variable-frequency environments," *IEEE Trans. Power Systems*, vol. 19, no. 3, 2004.
19. M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "A new single-phase PLL structure based on second order generalized integrator," *IEEE PESC*, 2006.
20. P. Rodríguez, A. Luna, M. Ciobotaru, R. Teodorescu, F. Blaabjerg, "Advanced grid synchronization system for power converters under unbalanced and distorted operating conditions," *IEEE IECON*, 2006.
21. P. Rodríguez, J. Pou, J. Bergas, J. I. Candela, R. P. Burgos, D. Boroyevich, "Decoupled double synchronous reference frame PLL for power converters control," *IEEE Trans. Power Electronics*, vol. 22, no. 2, 2007.
22. M. Mojiri, M. Karimi-Ghartemani, A. Bakhshai, "Estimation of power system frequency using an adaptive notch filter," *IEEE Trans. Instrumentation and Measurement*, vol. 56, no. 6, 2007.
23. P. Rodríguez, A. Luna, I. Candela, R. Mujal, R. Teodorescu, F. Blaabjerg, "Multiresonant frequency-locked loop for grid synchronization of power converters under distorted grid conditions," *IEEE Trans. Industrial Electronics*, vol. 58, no. 1, 2011.
24. R. Teodorescu, M. Liserre, P. Rodríguez, *Grid Converters for Photovoltaic and Wind Power Systems*, Wiley-IEEE Press, 2011.
25. S. Golestan, J. M. Guerrero, J. C. Vasquez, "Three-phase PLLs: A review of recent advances," *IEEE Trans. Power Electronics*, vol. 32, no. 3, 2017.
26. S. Golestan, J. M. Guerrero, J. C. Vasquez, "Single-phase PLLs: A review of recent advances," *IEEE Trans. Power Electronics*, vol. 32, no. 12, 2017.

**Kalman and least squares**

27. R. E. Kalman, "A new approach to linear filtering and prediction problems," *Trans. ASME — Journal of Basic Engineering*, vol. 82, 1960.
28. A. A. Girgis, T. L. D. Hwang, "Optimal estimation of voltage phasors and frequency deviation using linear and non-linear Kalman filtering: theory and limitations," *IEEE Trans. Power Apparatus and Systems*, vol. PAS-103, no. 10, 1984.
29. P. K. Dash, A. K. Pradhan, G. Panda, "Frequency estimation of distorted power system signals using extended complex Kalman filter," *IEEE Trans. Power Delivery*, vol. 14, no. 3, 1999.
30. A. Routray, A. K. Pradhan, K. P. Rao, "A novel Kalman filter for frequency estimation of distorted signals in power systems," *IEEE Trans. Instrumentation and Measurement*, vol. 51, no. 3, 2002.
31. S. J. Julier, J. K. Uhlmann, "Unscented filtering and nonlinear estimation," *Proceedings of the IEEE*, vol. 92, no. 3, 2004.
32. I. Arasaratnam, S. Haykin, "Cubature Kalman filters," *IEEE Trans. Automatic Control*, vol. 54, no. 6, 2009.
33. R. K. Mehra, "On the identification of variances and adaptive Kalman filtering," *IEEE Trans. Automatic Control*, vol. 15, no. 2, 1970.
34. A. H. Mohamed, K. P. Schwarz, "Adaptive Kalman filtering for INS/GPS," *Journal of Geodesy*, vol. 73, 1999.
35. D. Simon, *Optimal State Estimation: Kalman, H∞, and Nonlinear Approaches*, Wiley, 2006.
36. M. S. Sachdev, M. M. Giray, "A least error squares technique for determining power system frequency," *IEEE Trans. Power Apparatus and Systems*, vol. PAS-104, no. 2, 1985.
37. V. V. Terzija, M. B. Djurić, B. D. Kovačević, "Voltage phasor and local system frequency estimation using Newton type algorithm," *IEEE Trans. Power Delivery*, vol. 9, no. 3, 1994.
38. S. Haykin, *Adaptive Filter Theory*, Prentice Hall.
39. T. R. Fortescue, L. S. Kershenbaum, B. E. Ydstie, "Implementation of self-tuning regulators with variable forgetting factors," *Automatica*, vol. 17, no. 6, 1981.
40. C. Paleologu, J. Benesty, S. Ciochină, "A robust variable forgetting factor recursive least-squares algorithm for system identification," *IEEE Signal Processing Letters*, vol. 15, 2008.

**Parametric and time-frequency**

41. J. F. Hauer, C. J. Demeure, L. L. Scharf, "Initial results in Prony analysis of power system response signals," *IEEE Trans. Power Systems*, vol. 5, no. 1, 1990.
42. R. O. Schmidt, "Multiple emitter location and signal parameter estimation," *IEEE Trans. Antennas and Propagation*, vol. 34, no. 3, 1986.
43. R. Roy, T. Kailath, "ESPRIT — Estimation of signal parameters via rotational invariance techniques," *IEEE Trans. Acoustics, Speech, and Signal Processing*, vol. 37, no. 7, 1989.
44. P. Stoica, R. Moses, *Spectral Analysis of Signals*, Prentice Hall, 2005.
45. J. F. Kaiser, "On a simple algorithm to calculate the 'energy' of a signal," *IEEE ICASSP*, 1990.
46. P. Maragos, J. F. Kaiser, T. F. Quatieri, "Energy separation in signal modulations with application to speech analysis," *IEEE Trans. Signal Processing*, vol. 41, no. 10, 1993.

**Data-driven background**

47. S. Hochreiter, J. Schmidhuber, "Long short-term memory," *Neural Computation*, vol. 9, no. 8, 1997.
48. K. Cho et al., "Learning phrase representations using RNN encoder-decoder for statistical machine translation," *EMNLP*, 2014.
49. S. Bai, J. Z. Kolter, V. Koltun, "An empirical evaluation of generic convolutional and recurrent networks for sequence modeling," arXiv:1803.01271, 2018.
50. A. Vaswani et al., "Attention is all you need," *NeurIPS*, 2017.
51. H. Jaeger, "The 'echo state' approach to analysing and training recurrent neural networks," GMD Report 148, 2001.
52. M. Raissi, P. Perdikaris, G. E. Karniadakis, "Physics-informed neural networks," *Journal of Computational Physics*, vol. 378, 2019.
53. P. J. Schmid, "Dynamic mode decomposition of numerical and experimental data," *Journal of Fluid Mechanics*, vol. 656, 2010.

**Standards and this project**

54. IEEE Std C37.118.1-2011, "IEEE Standard for Synchrophasor Measurements for Power Systems," with amendment C37.118.1a-2014.
55. IEEE/IEC 60255-118-1:2018, "Measuring relays and protection equipment — Part 118-1: Synchrophasor for power systems — Measurements."
56. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," *SGSMA 2026*, IEEE. [doi:10.1109/SGSMA65955.2026.11618772](https://doi.org/10.1109/SGSMA65955.2026.11618772)

---

⬅️ [Estimators](Estimators) · [Tutorial](Tutorial) ➡️
