This sentence uses `$` delimiters to show math inline: $\sqrt{3x-1}+(1+x)^2$

`This sentence uses `$` delimiters to show math inline: $\sqrt{3x-1}+(1+x)^2$`
# Zero-Crossing Detection (ZCD) – Analysis

## 1. Signal Model

Consider a single-phase sinusoidal signal with possible frequency deviation:

$`
x(t) = A \sin\!\big((\omega_0 + \Delta\omega)t + \phi \big)
`

where:

- \(A\) = amplitude  
- \(\omega_0 = 2\pi f_0\) = nominal radian frequency (e.g., 60 Hz system)  
- \(\Delta\omega\) = deviation from nominal  
- \(\phi\) = initial phase.  

The **instantaneous period** is:

\[
T = \frac{2\pi}{\omega_0 + \Delta \omega}.
\]

---

## 2. ZCD Estimator

ZCD estimates the frequency as:

1. Detect zero-crossing instants \(\{t_k\}\) (usually negative-to-positive).  
2. Compute periods:

\[
\Delta t_k = t_{k+1} - t_k.
\]

3. Average period:

\[
\hat{T} = \frac{1}{M-1} \sum_{k=1}^{M-1} \Delta t_k.
\]

4. Estimated frequency:

\[
\hat{f} = \frac{1}{2\hat{T}},
\]

since two zero-crossings occur per cycle.

---

## 3. Discrete Sampling

With digital sampling at rate \(f_s = 1/T_s\):

\[
x[n] = A \sin\!\big( (\omega_0 + \Delta\omega)nT_s + \phi \big).
\]

True zero-crossing instants (in sample index):

\[
n_k^* = \frac{k\pi - \phi}{(\omega_0 + \Delta\omega)T_s}.
\]

Since \(n_k^*\) is not generally an integer, ZCD introduces **quantization error**:

\[
|\delta t| \leq \tfrac{T_s}{2}.
\]

The resulting **relative frequency error**:

\[
\frac{\delta f}{f} \approx \frac{\delta t}{T}.
\]

Example: For \(f_0 = 60\ \text{Hz}\), \(T = 16.7\ \text{ms}\), \(f_s = 5\ \text{kHz}\) (\(T_s = 200\ \mu\text{s}\)):

\[
\frac{\delta f}{f} \leq 0.006 \quad \Rightarrow \quad \delta f \approx \pm 0.36\ \text{Hz}.
\]

Interpolation methods can reduce this quantization error.

---

## 4. Noise Sensitivity

At a zero crossing, the slope of the sinusoid is:

\[
\left. \frac{dx}{dt} \right|_{t_k} = \pm A(\omega_0 + \Delta\omega).
\]

If additive noise \(w\) perturbs the measurement, the zero-crossing instant shifts by:

\[
\delta t \approx \frac{w}{A(\omega_0+\Delta\omega)}.
\]

Variance of timing error:

\[
\mathrm{Var}[\delta t] \approx \frac{\sigma_w^2}{A^2(\omega_0+\Delta\omega)^2}.
\]

- Low amplitude (\(A\)) and low frequency (\(\omega_0\)) → **higher sensitivity** to noise.  
- Explains poor robustness in weak signals or distorted grids.

---

## 5. Harmonic Distortion

If harmonics are present:

\[
x(t) = A_1 \sin(\omega_1 t) + A_h \sin(h \omega_1 t + \phi_h).
\]

The distortion modifies the **true zero-crossing instant** because the slope at the crossing is no longer dominated by the fundamental. Approximate error:

\[
\delta t \propto \frac{A_h}{A_1}.
\]

Even small harmonic distortion shifts zero-crossings significantly.

---

## 6. Latency

- ZCD requires at least **two consecutive crossings** to form an estimate → minimum latency = half cycle:

\[
\text{Latency}_{\min} \approx \frac{1}{2f}.
\]

For 60 Hz: ≈ 8.3 ms.  
- Averaging over more cycles (to suppress noise) → latency ≈ 20–40 ms.  
- Too slow for **fast protective relaying**.

---

## 7. ROCOF (Rate of Change of Frequency) Bias

Suppose frequency is **ramping**:

\[
f(t) = f_0 + \alpha t, \quad \text{ROCOF} = \alpha.
\]

Phase:

\[
\theta(t) = 2\pi f_0 t + \pi \alpha t^2.
\]

Zero-crossing times become **quadratic in \(k\)**:

\[
t_k \approx \frac{k}{2f_0} - \frac{\alpha}{8 f_0^3}k^2.
\]

So the measured period is biased. The estimator effectively reports:

\[
\hat{f} \approx f_0 + \tfrac{\alpha}{2},
\]

while the true instantaneous frequency is:

\[
f(t) = f_0 + \alpha t.
\]

Thus, ZCD **lags ROCOF** and systematically under/overestimates during transients.

---

## 8. Frequency Range Limitations

- Maximum measurable frequency ≈ Nyquist limit:

\[
f_{\max} \approx \frac{f_s}{2}.
\]

- Accuracy degrades quickly unless **≥ 10 samples per cycle**.  
- For \(f_0 = 60\) Hz, practical \(f_s \geq 600\) Hz, though 5–10 kHz is typical.

---

## 9. Summary of Limitations

| Aspect | Limitation |
|--------|------------|
| **Quantization error** | Up to ±0.36 Hz at 5 kHz sampling (60 Hz system) |
| **Noise sensitivity** | Inversely proportional to \(A \cdot f\) (low slope → high error) |
| **Harmonics** | Cause false or shifted zero crossings |
| **Latency** | At least half-cycle; longer if averaging |
| **ROCOF** | Biased under ramps; cannot track fast changes |
| **Frequency range** | Needs oversampling; performance poor near Nyquist |

---

## 10. Practical Use

- Suitable for **low-cost meters** and **coarse monitoring**.  
- Sometimes used as **initialization** for more sophisticated estimators (DFT, PLL).  
- Not recommended for **PMUs, protection relays, or low-inertia grids** where fast and accurate tracking is required.
