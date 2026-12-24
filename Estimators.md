<p align="center"><img src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/banner.png" alt="OpenFreqBench Wiki" width="100%"></p>

[🏠 Home](Home) › **Estimators**

# Estimator catalog

The registry on `main` holds **40 entries**. Each one receives the same single-phase voltage samples and returns a frequency in hertz with a validity flag. Every page follows the same outline: idea, signal model, algorithm, how OpenFreqBench implements it, strengths and limitations, references, tuning parameters and a simulation.

> [!IMPORTANT]
> The *median RMSE* column comes from the project's published single-trial coverage matrix with **default, untuned** settings. It shows which entries run and roughly how they behave out of the box. It is not a ranking: read each page's default-configuration note before drawing conclusions.

```mermaid
flowchart LR
  V["v[n] voltage samples"] --> A["Loops<br/>PLL · FLL · ANF"] --> F["f̂[n] in Hz + valid flag"]
  V --> B["Kalman filters"] --> F
  V --> C["Window / spectral"] --> F
  V --> D["Time-domain / recursive"] --> F
  V --> E["Parametric"] --> F
  V --> G["Time-frequency"] --> F
  V --> H["Data-driven"] --> F
```

## 🔁 Phase- and frequency-locked loops

Closed loops that steer an internal oscillator until it matches the grid voltage.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [Synchronous Reference Frame PLL](Estimator-SRF_PLL) | `SRF_PLL` | O(1) | 333 samples · 33.3 ms | 273.0 mHz |
| [SOGI-based PLL](Estimator-SOGI_PLL) | `SOGI_PLL` | O(1) | 167 samples · 16.7 ms | 50.8 mHz |
| [SOGI Frequency-Locked Loop](Estimator-SOGI_FLL) | `SOGI_FLL` | O(1) | 166 samples · 16.6 ms | 213.0 mHz |
| [Dual SOGI Frequency-Locked Loop](Estimator-DSOGI_FLL) | `DSOGI_FLL` | O(1) | 166 samples · 16.6 ms | 16.9 mHz |
| [Decoupled Double Synchronous Reference Frame PLL](Estimator-DDSRF_PLL) | `DDSRF_PLL` | O(1) | 500 samples · 50.0 ms | 90.5 mHz |
| [Enhanced PLL](Estimator-EPLL) | `EPLL` | O(1) | 333 samples · 33.3 ms | 110.2 mHz |
| [Adaptive Notch Filter](Estimator-ANF) | `ANF` | O(1) | 500 samples · 50.0 ms | 66.0 mHz |

## 🎯 Kalman filters

State-space estimators that weigh a signal model against noisy samples.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [Linear Kalman Filter](Estimator-LKF) | `LKF` | O(1) | 166 samples · 16.6 ms | 108.3 mHz |
| [Extended Kalman Filter](Estimator-EKF_Freq) | `EKF_Freq` | O(1) | 333 samples · 33.3 ms | 1.20 Hz |
| [Unscented Kalman Filter](Estimator-UKF) | `UKF` | O(1) | 333 samples · 33.3 ms | 1.04 Hz |
| [Cubature Kalman Filter](Estimator-CKF) | `CKF` | O(1) | 333 samples · 33.3 ms | 1.20 Hz |
| [Adaptive Extended Kalman Filter](Estimator-Adaptive_EKF) | `Adaptive_EKF` | O(1) | 333 samples · 33.3 ms | 1.20 Hz |
| [Robust Adaptive Extended Kalman Filter](Estimator-RAEKF) | `RAEKF` | O(1) | 333 samples · 33.3 ms | 473.0 mHz |

## 📊 Window and spectral methods

Estimate frequency from the spectrum or a Taylor–Fourier fit of a sliding window.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [FFT Peak Search](Estimator-FFTPeak) | `FFTPeak` | O(N log N) | 511 samples · 51.1 ms | 367.1 mHz |
| [Interpolated DFT](Estimator-IpDFT) | `IpDFT` | O(N log N) | 1023 samples · 102.3 ms | 2.32 Hz |
| [Goertzel Single-Bin DFT](Estimator-Goertzel) | `Goertzel` | O(N) | 511 samples · 51.1 ms | 80.9 mHz |
| [Dynamic Phasor](Estimator-DynamicPhasor) | `DynamicPhasor` | O(N·K) | 511 samples · 51.1 ms | 114.7 mHz |
| [Taylor–Fourier Transform](Estimator-TFT) | `TFT` | O(N²) | 511 samples · 51.1 ms | 113.3 mHz |

## ⏱️ Time-domain and recursive methods

Zero crossings, recursive DFT and least-squares fits updated sample by sample.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [Zero-Crossing Detection (ZCD)](Estimator-ZeroCrossing) | `ZeroCrossing` | O(W) | 43 samples · 4.3 ms | 91.4 mHz |
| [Interpolated Zero Crossing](Estimator-IZC) | `IZC` | O(W) | 168 samples · 16.8 ms | 78.0 mHz |
| [Recursive DFT](Estimator-RDFT) | `RDFT` | O(1) | 256 samples · 25.6 ms | 11.06 Hz |
| [Recursive Least Squares](Estimator-RLS) | `RLS` | O(1) | 1000 samples · 100.0 ms | 371.6 mHz |
| [RLS with Variable Forgetting Factor](Estimator-RLS_VFF) | `RLS_VFF` | O(1) | 1000 samples · 100.0 ms | 315.6 mHz |
| [Windowed Least Squares](Estimator-WLS) | `WLS` | O(N²) | 512 samples · 51.2 ms | 604.8 mHz |

## 🧮 Parametric (subspace) methods

Fit a sum of complex exponentials and read the frequency from its poles.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [Prony Analysis](Estimator-Prony) | `Prony` | O(N·M² + M³) | 511 samples · 51.1 ms | 50.0 mHz |
| [MUSIC](Estimator-MUSIC) | `MUSIC` | O(N·M² + M³ + B·M·p) | 511 samples · 51.1 ms | 49.8 mHz |
| [ESPRIT](Estimator-ESPRIT) | `ESPRIT` | O(N·M² + M³) | 511 samples · 51.1 ms | 49.9 mHz |

## 🌊 Time-frequency operators

Instantaneous frequency from the analytic signal or the Teager–Kaiser energy operator.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [Hilbert Instantaneous Frequency](Estimator-Hilbert_IF) | `Hilbert_IF` | O(N·S) | 649 samples · 64.9 ms | 63.7 mHz |
| [Teager–Kaiser Energy Operator (DESA-2)](Estimator-TKEO_DESA2) | `TKEO_DESA2` | O(1) | 169 samples · 16.9 ms | 37.6 mHz |

## 🤖 Data-driven methods

Learned or operator-theoretic regressors on a window of samples.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [Windowed MLP Regressor](Estimator-MLP_Window) | `MLP_Window` | O(NL + LH + H²) | 511 samples · 51.1 ms | 80.8 mHz |
| [LSTM Regressor](Estimator-LSTM_Regressor) | `LSTM_Regressor` | O(NL + LH²) | 511 samples · 51.1 ms | 81.8 mHz |
| [Bidirectional LSTM Regressor](Estimator-BiLSTM_Regressor) | `BiLSTM_Regressor` | O(NL + LH²) | 511 samples · 51.1 ms | 86.8 mHz |
| [GRU Regressor](Estimator-GRU_Regressor) | `GRU_Regressor` | O(NL + LH²) | 511 samples · 51.1 ms | 61.6 mHz |
| [Temporal Convolutional Network](Estimator-TCN_Freq) | `TCN_Freq` | O(NL + LH²) | 511 samples · 51.1 ms | 64.6 mHz |
| [Temporal CNN](Estimator-TemporalCNN) | `TemporalCNN` | O(NL + LH²) | 511 samples · 51.1 ms | 93.2 mHz |
| [Transformer Regressor](Estimator-Transformer_Freq) | `Transformer_Freq` | O(NL + L²H + LH²) | 511 samples · 51.1 ms | 92.6 mHz |
| [Echo State Network (Reservoir)](Estimator-EchoState_Reservoir) | `EchoState_Reservoir` | O(NL + LH²) | 511 samples · 51.1 ms | 73.6 mHz |
| [Koopman / DMD Estimator (RK-DPMU)](Estimator-Koopman_RKDPMU) | `Koopman_RKDPMU` | O(N r² + r³) | 511 samples · 51.1 ms | 161.6 mHz |
| [Physics-Informed GRU](Estimator-PI_GRU) | `PI_GRU` | O(H²) | 100 samples · 10.0 ms | 752.3 mHz |

## 🧪 Controls

Reference rows that make the rest of the table interpretable.

| Method | Registry id | Complexity | Structural latency | Median RMSE (defaults) |
|---|---|---|---|---|
| [Baseline Passthrough (control)](Estimator-Baseline_Passthrough) | `Baseline_Passthrough` | O(1) | 0 samples · 0.0 ms | 0.0 mHz |

---

Next: [Theory & Math](Theory-and-Math) · [Literature Review](Literature-Review) · [Tutorial](Tutorial)
