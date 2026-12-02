# Stochastic Cancer Evolution | Wright–Fisher Simulation

A computational biomedicine coursework project exploring how genetic drift affects the proportion of cancer cells in a finite population using a neutral Wright–Fisher model.

## Research question

How do population size and initial cancer-cell proportion influence stochastic trajectories under neutral sampling?

## Experimental design

| Parameter | Values |
| --- | --- |
| Population size | 50, 100, 1,000, 5,000 |
| Initial proportion | 0.01, 0.10, 0.50, 0.80 |
| Replicates per setting | 50 |
| Generations | 100 |
| Random seed | 20261123 |

The script specifies 16 parameter combinations and 800 trajectories, including the initial state. At each generation, the next cell count is sampled from a binomial distribution with the current proportion as its probability. Initial counts are rounded to integers. Population size is held constant; there is no selection or mutation.

## Run locally

Requires R and ggplot2. From the repository root:

```bash
Rscript analysis.R
```

The script installs ggplot2 if unavailable. Internet access may be required.

## Expected output files

Generated in `Week4_R_outputs/`:

- `01_WF_simulations.csv` — individual replicate trajectories.
- `02_WF_trajectories.pdf` — faceted trajectory visualization.
- `03_WF_summary.csv` — mean and standard deviation by generation and parameter setting.

## Interpretation and limitations

Under the model, smaller populations are expected to experience stronger stochastic fluctuations. States zero and one are absorbing in the absence of mutation. This is an illustrative neutral model, not a calibrated model of clinical cancer evolution.

## Validation status

The script has a fixed random seed and basic input checks. The extracted R script has not been independently rerun in the preparation environment. Generated figures and numerical results should be verified before reporting. No empirical data are required.

## Skills demonstrated

R · ggplot2 · stochastic simulation · experimental design · reproducible random sampling · statistical visualization

Coursework: Computational Biomedicine, University of Göttingen. Verify course permission before distributing course-derived material.
