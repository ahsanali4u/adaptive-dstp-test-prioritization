# Adaptive Dominating Set-Based Test Prioritization (Adaptive DSTP)

This repository contains the algorithm implementation and evaluation code for an MPhil Computer Science thesis: **"Adaptive Dominating Set-Based Test Prioritization Using Historical Fault and Code Change Data for Efficient Regression Testing,"** completed at Quaid-i-Azam University, Islamabad.

## About

Dominating Set-Based Test Prioritization (DSTP) selects a small set of test cases that cover most of a program's methods, instead of running an entire test suite in an arbitrary order. The static version of DSTP, introduced by Demir and Amrahov (2022), ranks test cases using code coverage alone.

Adaptive DSTP extends this baseline by combining code coverage with two additional signals:

- **Code change data**: how much a file changed between two consecutive project releases (lines changed, cyclomatic complexity delta, and how widely the file is referenced elsewhere in the codebase).
- **Historical fault data**: how often a file has been linked to bug-fixing commits in the project's history.

These two signals are combined into a per-method risk score, which drives a greedy set-cover selection process to produce a prioritized test order. The goal is to detect faults earlier in the test run than coverage-only prioritization.

Adaptive DSTP is compared against three baselines: Static DSTP, Total Function Coverage TCP, and Random Ordering, using APFD, APFDc, and fault-detection recall as evaluation metrics, with PIT mutation testing as the fault oracle.

## Repository Structure

```
Adaptive_DSTP_Project/
├── Apache_commons-lang_experiments.ipynb   # Full pipeline for Apache Commons Lang v3.20.0
├── Apache_commons-math_experiments.ipynb   # Full pipeline for Apache Commons Math v3.6.1
├── Google_guava_experiments.ipynb          # Full pipeline for Google Guava v33.0.0
├── data/
│   ├── commons-lang/
│   ├── commons-math/
│   └── guava/
└── outputs/results/
    ├── commons-lang_results/
    ├── commons-math_results/
    └── guava_results/
```

### `data/<project>/` — input data per project

| File | Contents |
|---|---|
| `*_coverage_matrix.csv` | Test-class × method coverage matrix (1 = covered, 0 = not covered), extracted with JaCoCo |
| `*_code_changes.csv` | Per-file, per-version-pair LOC, cyclomatic complexity delta, change-dependency count, and the combined code change score |
| `*_historical_faults.csv` | Per-file fault count and normalized fault score, derived from bug-fixing commits |
| `mutations.csv` | Raw PIT mutation testing output (mutant location, mutator, kill status, killing test) |
| `test_execution_costs.csv` | Execution time per test class, used for the cost-aware APFDc metric |

### `outputs/results/<project>_results/` — generated outputs

| Folder | Contents |
|---|---|
| `orders/` | Prioritized test order produced by each technique |
| `metrics/` | Execution time and memory usage per technique |
| `evaluation/` | APFD, APFDc, and recall scores per technique |
| `plots/` | Recall curve and comparison charts |

## Scope of this Repository

This repository covers the **algorithm implementation and evaluation** stage of the pipeline only: the Static DSTP and Adaptive DSTP algorithms, the two baseline techniques, and the APFD / APFDc / recall computation. The CSV files in `data/` are the already-collected inputs to this stage.

The **data collection** stage (JaCoCo per-test coverage extraction, `git diff`-based code change scoring, and JIRA / GitHub API-based historical fault mining) was carried out separately per subject project and is not included here.

## Requirements

This project uses Python 3 with the following packages: `pandas`, `numpy`, `matplotlib`, `psutil`, and `jupyter` (to run the notebooks).

```bash
pip install pandas numpy matplotlib psutil jupyter
```

Each notebook is self-contained and uses paths relative to the repository root, so it should be run with the repository root as the working directory.

## Running the Experiments

Each of the three notebooks runs the full pipeline for one subject project, top to bottom:

1. Load the coverage matrix
2. Run Static DSTP
3. Run Adaptive DSTP (risk weights are set per project based on the sensitivity analysis in the thesis)
4. Run the Random Ordering and Total Function Coverage baselines
5. Compute APFD
6. Compute APFDc
7. Generate the fault-detection recall curve
8. Generate comparison plots

Outputs are written to `outputs/results/<project>_results/`.

## Risk Score

For each production method, the risk score combines the code change score and fault history score of its containing file:

```
Method Risk Score = (w_code x Code Change Score) + (w_fault x Fault History Score)
```

A Coverage Floor of 0.1 is added per covered method so that methods with no recorded risk still contribute to the greedy selection. The risk weights used for the results reported in the thesis are:

| Project | w_code | w_fault |
|---|---|---|
| Apache Commons Lang | 0.9 | 0.1 |
| Apache Commons Math | 0.15 | 0.85 |
| Google Guava | 0.5 | 0.5 |

An equal-weight configuration (w_code = w_fault = 0.5) is also evaluated as a theoretically motivated default and is within a small margin of the tuned optimum for all three projects; see the thesis for the full sensitivity analysis.

## Citation

If you use this code, please cite:

> Ahsan Ali, "Adaptive Dominating Set-Based Test Prioritization Using Historical Fault and Code Change Data for Efficient Regression Testing," MPhil Thesis, Quaid-i-Azam University, Islamabad, 2026. Supervised by Dr. Muddassar Sindhu.

## License

Not yet specified.
