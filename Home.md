<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/banner.png" alt="OpenFreqBench Wiki" width="100%">
</p>

<p align="center">
  <a href="https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench"><img alt="Repository" src="https://img.shields.io/badge/code-GitHub-1F3B64"></a>
  <a href="https://jlmayorgaco.github.io/py-power-systems-frequency-estimator-open-bench/"><img alt="Documentation site" src="https://img.shields.io/badge/docs-online-227357"></a>
  <a href="https://doi.org/10.1109/SGSMA65955.2026.11618772"><img alt="SGSMA 2026 paper" src="https://img.shields.io/badge/paper-SGSMA%202026-245780"></a>
  <img alt="40 estimators" src="https://img.shields.io/badge/estimators-40-6CBE45">
  <img alt="28 scenarios" src="https://img.shields.io/badge/scenarios-28-6CBE45">
  <img alt="Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-227357">
</p>

**OpenFreqBench** gives every frequency estimator the same voltage samples, hides the reference frequency until scoring, and keeps the predictions so another lab can check the result. This wiki is the study companion to the code: it explains *how each method works*, where it comes from in the literature, and how to run it yourself.

<table>
  <tbody>
    <tr>
      <td align="center" width="33%">
        <a href="Theory-and-Math"><img width="100%" src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/card_theory.png" alt="Theory and Math"></a>
      </td>
      <td align="center" width="33%">
        <a href="Estimators"><img width="100%" src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/card_estimators.png" alt="Estimators"></a>
      </td>
      <td align="center" width="33%">
        <a href="Literature-Review"><img width="100%" src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/card_literature.png" alt="Literature Review"></a>
      </td>
    </tr>
    <tr>
      <td align="center">
        <a href="Tutorial"><img width="100%" src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/card_tutorial.png" alt="Tutorial"></a>
      </td>
      <td align="center">
        <a href="Scenarios-and-Metrics"><img width="100%" src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/card_scenarios.png" alt="Scenarios and Metrics"></a>
      </td>
      <td align="center">
        <a href="Research-and-Citation"><img width="100%" src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/card_research.png" alt="Research and Citation"></a>
      </td>
    </tr>
  </tbody>
</table>

## 🧭 Where to start

| If you want to… | Read |
|---|---|
| Understand what "the frequency of a bus voltage" means during a transient | [Theory & Math](Theory-and-Math) |
| Learn one method in depth, with equations and a simulation | [Estimators](Estimators) → pick a page, for example [Zero-Crossing Detection](Estimator-ZeroCrossing) |
| See how the methods relate and which papers introduced them | [Literature Review](Literature-Review) |
| Install the package and run your first comparison | [Tutorial](Tutorial) |
| Know which disturbances are simulated and how error is scored | [Scenarios & Metrics](Scenarios-and-Metrics) |
| Cite the benchmark or the software | [Research & Citation](Research-and-Citation) |

## 🗂️ The estimator families

```mermaid
mindmap
  root((Frequency estimators))
    Loops
      SRF-PLL
      SOGI-PLL
      SOGI-FLL
      DSOGI-FLL
      DDSRF-PLL
      EPLL
      ANF
    Kalman
      LKF
      EKF
      UKF
      CKF
      Adaptive EKF
      RAEKF
    Window and spectral
      FFT peak
      IpDFT
      Goertzel
      Dynamic phasor
      TFT
    Time domain and recursive
      Zero crossing
      Interpolated ZC
      Recursive DFT
      RLS
      VFF-RLS
      Windowed LS
    Parametric
      Prony
      MUSIC
      ESPRIT
    Time-frequency
      Hilbert
      TKEO DESA-2
    Data-driven
      Frozen-encoder regressors
      Koopman
      PI-GRU
```

## 📏 Reading the wiki honestly

> [!IMPORTANT]
> - Every simulation on the estimator pages uses the **default configuration** on a **single trial**. It shows how a method behaves, not how it ranks. Several defaults are far from tuned, and each page says so where it matters.
> - Tuned, paired, multi-trial results are in the [SGSMA 2026 paper](https://doi.org/10.1109/SGSMA65955.2026.11618772) (16 estimators × 34 scenarios). The registry now holds 40 entries; the extra ones have a single-trial coverage run, not a tuned comparison.
> - The background on what frequency *is* follows F. Milano and Á. Ortega Manjavacas, *Frequency Variations in Power Systems* (Wiley-IEEE Press, 2020). Method pages cite the paper that introduced each algorithm.

## 🔗 Project links

- 💻 Code: [`py-power-systems-frequency-estimator-open-bench`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench)
- 📖 Reference documentation and interactive catalog: [documentation site](https://jlmayorgaco.github.io/py-power-systems-frequency-estimator-open-bench/)
- 📦 Releases: [GitHub releases](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/releases)
- 🐛 Questions and corrections to this wiki: [open an issue](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues)
