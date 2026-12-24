<p align="center"><img src="https://raw.githubusercontent.com/wiki/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/images/banner.png" alt="OpenFreqBench Wiki" width="100%"></p>

[🏠 Home](Home) › **Research & Citation**

# Research & Citation

![paper](https://img.shields.io/badge/paper-SGSMA%202026-245780) ![doi](https://img.shields.io/badge/doi-10.1109%2FSGSMA65955.2026.11618772-1F3B64) ![license](https://img.shields.io/badge/software-Apache%202.0-227357)

## 📄 The benchmark paper

**Benchmarking Dynamic Frequency Estimators for Low-Inertia IBR Grids: A Latency–Robustness Trade-off Analysis**
Jorge Luis Mayorga Taborda, Yessica Africano Rodriguez and Fernando Jimenez
Department of Electrical and Electronics Engineering, Universidad de los Andes, Bogotá, Colombia
*2026 5th International Conference on Smart Grid Synchronized Measurements and Analytics (SGSMA)*, IEEE. [doi:10.1109/SGSMA65955.2026.11618772](https://doi.org/10.1109/SGSMA65955.2026.11618772)

| Design choice | Value |
|---|---|
| Estimators | 16 |
| Scenarios | 34, grouped in 10 families |
| Input | The same 10 kHz samples for every method |
| Tuning | 100 trials per estimator and scenario |
| Evaluation | 60 Monte Carlo runs per estimator and scenario |
| Records | 32,640 |
| Aggregation | Mean across trials, then equal weight per scenario within a family |

**Headline finding.** In the composite IBR event, the PLL had the lowest RMSE (173.5 mHz on average), while IpDFT spent the least total time with error above 0.5 Hz (43.9 ms on average). Ranking by overall error alone would miss the method with the lowest trip-risk proxy. Accuracy and time-above-threshold are different objectives, and the choice depends on the application.

> [!NOTE]
> The paper's results use **tuned** estimators and repeated paired trials. The figures on this wiki's estimator pages use default settings on one trial, and the registry has since grown to 40 entries. The two are not interchangeable.

## 🔬 What each kind of evidence supports

| Evidence | Where | Supports |
|---|---|---|
| Tuned, paired, 60-run comparison of 16 methods | The paper | Statements about relative performance in the tested scenarios |
| Single-trial 40 × 28 coverage matrix | [`docs/guide/assets/coverage.csv`](https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/blob/main/docs/guide/assets/coverage.csv) | Which combinations run and produce valid output |
| Default-configuration demo figures | [Estimator pages](Estimators) | How a method behaves qualitatively |

## 📚 Cite the paper

```bibtex
@inproceedings{mayorga2026benchmarking,
  author    = {Jorge Luis Mayorga Taborda and Yessica Africano Rodriguez
               and Fernando Jimenez},
  title     = {Benchmarking Dynamic Frequency Estimators for Low-Inertia
               {IBR} Grids: A Latency--Robustness Trade-off Analysis},
  booktitle = {2026 5th International Conference on Smart Grid
               Synchronized Measurements and Analytics (SGSMA)},
  publisher = {IEEE},
  year      = {2026},
  pages     = {1--6},
  doi       = {10.1109/SGSMA65955.2026.11618772},
  url       = {https://doi.org/10.1109/SGSMA65955.2026.11618772}
}
```

## 💾 Cite the software

Use the `CITATION.cff` of the version you ran. For a source checkout, record the exact commit together with your recipe and seeds.

```bibtex
@misc{openfreqbench040,
  author = {{OpenFreqBench Contributors}},
  title  = {{OpenFreqBench}: Reproducible benchmarks for power-system
            frequency estimation},
  year   = {2026},
  note   = {Software, version 0.4.0},
  url    = {https://github.com/jlmayorgaco/py-power-systems-frequency-estimator-open-bench/releases/tag/v0.4.0}
}
```

## 📖 Cite a method

Each [estimator page](Estimators) ends with the paper that introduced the algorithm. Cite that paper for the method, and this project for the implementation and the comparison. The collected list is on the [Literature Review](Literature-Review) page.

---

⬅️ [Scenarios & Metrics](Scenarios-and-Metrics) · [Home](Home)
