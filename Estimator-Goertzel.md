[🏠 Home](Home) › [Estimators](Estimators) › 📊 Window and spectral methods › **Goertzel**

# Goertzel Single-Bin DFT

![registry id: Goertzel](https://img.shields.io/badge/registry%20id-Goertzel-1F3B64) ![family: Window](https://img.shields.io/badge/family-Window-1F3B64) ![complexity: O(N)](https://img.shields.io/badge/complexity-O%28N%29-6B7280) ![output: block](https://img.shields.io/badge/output-block-227357) ![structural latency: 511 samples · 51.1 ms @ 10 kHz](https://img.shields.io/badge/structural%20latency-511%20samples%20%C2%B7%2051.1%20ms%20%40%2010%20kHz-245780)

| | |
|---|---|
| **Class** | `GoertzelEstimator` |
| **Source** | [`src/openfreqbench/estimators/monophasic/f2_window/goertzel.py`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/src/openfreqbench/estimators/monophasic/f2_window/goertzel.py) |
| **Input → output** | one voltage sample (pu) → frequency (Hz) + validity flag |
| **Nominal / valid range** | 60 Hz / 40–80 Hz |
| **Default configuration** | `{"fs": 10000.0, "window_size": 512}` |

---

> [!WARNING]
> **Block-rate validity.** In the sample-wise interface this estimator sets `valid = True` only on the single
> sample that completes each non-overlapping block of $`N`$ samples. The value is held in between, but flagged
> invalid. At defaults that is 1 sample in 512 (≈ 0.2 % of the trace), so benchmark scores for `Goertzel` are
> computed from about 20 points per second and are not directly comparable with estimators scored on every
> sample. Also, the tuning-parameter description in the source states the bin spacing in mHz; the real
> spacing $`f_s/N`$ is 19.5 **Hz** for $`N = 512`$.

> [!TIP]
> **Update, December 2026.** The source text was corrected to match the code ([#296](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/issues/296)): the tuning description now gives the bin width in Hz (19.5 Hz at N = 512 and 9.8 Hz at N = 1024, at 10 kHz), not mHz. No executed code changed.

## 💡 Idea

Only the neighbourhood of the nominal frequency matters, so a full FFT is unnecessary. The Goertzel
recursion evaluates a single DFT bin with one real multiplication per sample. The estimator evaluates the
three bins around 60 Hz and locates the spectral peak between them with a three-point interpolator
(Jacobsen) that uses the complex bin values.

## 📐 Signal model

One stationary tone per block of $`N`$ samples, no window (rectangular):

```math
v[n] = A\cos\!\left(2\pi\frac{f}{f_s}n + \varphi\right) + e[n], \qquad
\frac{fN}{f_s} = k_0 + \delta
```

with the centre bin fixed in advance from the nominal frequency,

```math
k_0 = \mathrm{round}\!\left(\frac{f_0 N}{f_s}\right)
```

($`k_0 = 3`$, i.e. 58.59 Hz, for $`N = 512`$ at 10 kHz; clamped to $`[1, N/2 - 2]`$). The peak is not
searched: $`\delta`$ is measured relative to this fixed bin.

## ⚙️ Algorithm

```mermaid
flowchart LR
    A["v[n]"] --> B["block of N samples (no overlap, no window)"]
    B --> C1["Goertzel, bin k0-1"]
    B --> C2["Goertzel, bin k0"]
    B --> C3["Goertzel, bin k0+1"]
    C1 --> D["Jacobsen 3-point interpolation"]
    C2 --> D
    C3 --> D
    D --> E["clip to +/- 1 bin, band check"]
    E --> F["f_hat (valid on the block-end sample)"]
```

1. **Goertzel recursion** for each bin $`k \in \{k_0-1, k_0, k_0+1\}`$, with $`c_k = 2\cos(2\pi k/N)`$ and
   $`s_k[-1] = s_k[-2] = 0`$:

```math
s_k[n] = v[n] + c_k\, s_k[n-1] - s_k[n-2], \qquad n = 0,\dots,N-1
```

2. **Complex bin value** from the last two states (exactly the DFT coefficient for integer $`k`$):

```math
X[k] = s_k[N-1]\, e^{\,j 2\pi k/N} - s_k[N-2]
```

3. **Jacobsen interpolation**:

```math
\hat\delta = -\,\mathrm{Re}\!\left\{\frac{X[k_0+1] - X[k_0-1]}{2X[k_0] - X[k_0-1] - X[k_0+1]}\right\},
\qquad \hat f = \left(k_0 + \hat\delta\right)\frac{f_s}{N}
```

4. **Guards**: $`\hat\delta`$ is clipped to $`[-1, 1]`$; if the denominator magnitude is below $`10^{-30}`$,
   or $`\hat f`$ is outside $`(40, 80)`$ Hz, the nominal 60 Hz is returned for that block.

**Textbook versus implementation.** The classic Goertzel filter runs sample by sample and needs no buffer.
Here the samples are stored and the three recursions are executed in a Python loop over the stored block
when it completes, so the arithmetic is the same but the per-sample cost is not spread out. No window is
applied, which is the case for which this form of the Jacobsen estimator is intended; the source docstring
mentions a Hann variant that is not implemented.

**Timing and causality.** Blocks are contiguous and do **not** overlap (hop $`= N`$). A block is evaluated
when its last sample arrives, and the value is published at that sample: window-end timestamping, no
look-ahead. Structural latency is $`N - 1`$ samples (511 samples, 51.1 ms). The estimate describes the
average frequency over the block, i.e. it is centred $`(N-1)/2`$ samples in the past, and a new value arrives
only every $`N`$ samples (51.2 ms).

## 🧩 Implementation in OpenFreqBench

- Source: `src/openfreqbench/estimators/monophasic/f2_window/goertzel.py`, class `GoertzelEstimator`.
- State: `deque` with the last $`N`$ samples, block counter `_block_cnt`, held estimate `_f_est`, and the
  precomputed bins and coefficients $`c_k`$.
- Warm-up / validity: `valid = False` until $`N`$ samples have arrived. Afterwards `valid` is `True` only when
  `_block_cnt == 0`, i.e. on the block-end sample; on all other samples the held value is returned with
  `valid = False`. `latency_type` is declared as `"block"`.
- `window_size` ($`N`$, minimum 16): block length. Sets bin spacing $`f_s/N`$, the centre bin $`k_0`$, the
  first-output delay and the output rate $`f_s/N`$.
- `run()` (batch) uses the same non-overlapping blocks but fills the held value on every sample and returns
  no mask.

> [!NOTE]
> **Default-configuration behaviour** (verified by experiment, `tools/agent_spectral/exp1.py`).
> *Validity:* on a 1 s trace the valid samples are exactly indices 511, 1023, 1535, … (19 samples), which
> reproduces the `valid_fraction` of 0.0019 in the coverage matrix. This is a property of `update()`, not a
> numerical failure.
> *Accuracy:* on a clean real tone the block estimates oscillate with the block phase; the RMSE is 8 mHz
> at 59 Hz, 28 mHz at 60 Hz and 47 mHz at 61 Hz. The same interpolator applied to a complex exponential at 60 Hz is
> accurate to 0.02 mHz, so the residual comes from leakage of the negative-frequency image: with a
> rectangular window and a tone only three bins from DC, the image side lobes are not negligible. With
> $`N = 2048`$ the clean-tone RMSE drops to 1.5 mHz.
> *Guards:* an all-zero input yields "valid" block outputs equal to the nominal 60 Hz; there is no
> signal-presence check.

## ⚖️ Strengths and limitations

| ✅ Strengths | ⚠️ Limitations |
|---|---|
| Three second-order recursions instead of an FFT; $`O(N)`$ per block and tiny memory in a streaming realisation. | Only one valid sample per block in the sample-wise interface (≈ 0.2 % at defaults). |
| Complex three-point interpolation is unbiased for a single complex tone with a rectangular window. | Rectangular window: slow side-lobe decay, so the negative-frequency image, harmonics and inter-harmonics leak into the three bins. |
| Causal, window-end timestamp, no look-ahead. | Non-overlapping blocks: one new value every $`N`$ samples; steps and ramps are averaged over the block. |
| Tens-of-mHz accuracy on steady tones at defaults despite a 19.5 Hz bin spacing. | Centre bin is fixed at the nominal frequency; usable range is about ±1 bin around $`k_0`$. |
| | Silent input is not flagged invalid; implementation loops in Python over stored samples. |

## 📚 References

1. **(Primary)** G. Goertzel, "An algorithm for the evaluation of finite trigonometric series," The American Mathematical Monthly, vol. 65, no. 1, 1958.
2. E. Jacobsen, P. Kootsookos, "Fast, accurate frequency estimators," IEEE Signal Processing Magazine, 24(3), 123-125, 2007. DOI: 10.1109/MSP.2007.361611. *As cited in the source docstring (interpolation formula).*
3. F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," Proceedings of the IEEE, vol. 66, no. 1, 1978.
4. T. Grandke, "Interpolation algorithms for discrete Fourier transforms of weighted signals," IEEE Trans. Instrumentation and Measurement, vol. 32, no. 2, 1983.
5. J. L. Mayorga Taborda, Y. Africano Rodriguez, F. Jimenez, "Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis," SGSMA 2026, IEEE, doi:10.1109/SGSMA65955.2026.11618772. (Benchmark context.)

---

## 🎛️ Tuning parameters

Declared by the class in `tuning_spec()`; the grid is what the tuning runner may search.

| Parameter | Default | Search grid | Meaning |
|---|---|---|---|
| `window_size` | `512` | `256`, `512`, `1024`, `2048` | DFT block length N (samples). Larger → finer bin spacing fs/N, higher latency. At fs=10 kHz: N=512→19.5 mHz/bin, N=1024→9.8 mHz/bin. |

## 📈 Simulation

![Goertzel on a frequency step, a frequency ramp and a distorted steady state](https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/sim/Goertzel.png)

Three deterministic signals at 10 kHz, one trial each, **default configuration**. The green band is the warm-up before the first valid output. The dashed line is the reference frequency, which the estimator never sees.

| Demo signal | RMSE, 700–1000 ms | First valid output |
|---|---|---|
| Frequency step 60 → 59.5 Hz (SNR 40 dB) | 20.4 mHz | 51.1 ms |
| Frequency ramp −2 Hz/s (SNR 40 dB) | 40.4 mHz | 51.1 ms |
| Steady state + 5 % 3rd, 3 % 5th harmonic (SNR 30 dB) | 47.6 mHz | 51.1 ms |

**Published coverage matrix** (one trial per case, defaults, [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv)): scored on 27 of 28 scenarios, median RMSE 80.9 mHz.

| Scenario | RMSE | Valid fraction |
|---|---|---|
| `G1_E1_1_Pure_60Hz` | 27.9 mHz | 0.2 % |
| `G1_E2_Gaussian_Noise` | 29.2 mHz | 0.2 % |
| `G2_E6_Freq_Step_60_to_59p5` | 80.9 mHz | 0.2 % |
| `G2_E9_Slow_Ramp_minus0p5Hzs` | 18.0 mHz | 0.2 % |
| `G3_E12_Phase_Jump` | 226.4 mHz | 0.2 % |
| `G3_E14_Noise_Harmonics` | 30.3 mHz | 0.2 % |
| `IBR_Nightmare` | 396.0 mHz | 0.2 % |

> [!NOTE]
> These numbers illustrate behaviour, they do not rank methods. Defaults are untuned, each case is a single trial, and methods report on different sample supports. See [Scenarios & Metrics](Scenarios-and-Metrics) for how a paired, tuned comparison is run.

## ▶️ Try it

```python
import numpy as np
from openfreqbench.runners.paired import registered_method

fs, f0 = 10_000.0, 60.0
t = np.arange(int(fs)) / fs
v = np.sin(2 * np.pi * 59.8 * t)          # 1 pu tone at 59.8 Hz

est = registered_method("Goertzel").create(fs, f0)
est.reset()
out = [est.update(float(vi), float(ti)) for vi, ti in zip(v, t)]
f_hat = np.array([o.frequency_hz if o.valid else np.nan for o in out])
print(np.nanmean(f_hat[-2000:]))
```

```sh
ofb matrix run --method Goertzel --method Baseline_Passthrough \
    --scenario G2_E6_Freq_Step_60_to_59p5 --trials 2 --seed 40124 -o out-goertzel
```

---

⬅️ [IpDFT](Estimator-IpDFT) · [All estimators](Estimators) · [DynamicPhasor](Estimator-DynamicPhasor) ➡️
