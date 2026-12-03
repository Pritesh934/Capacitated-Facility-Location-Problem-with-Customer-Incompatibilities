# Reproducing and Extending a Capacitated Facility Location Model with Customer Incompatibilities

IE 5301 Operations Research, Fall 2026, Group 2, The University of Texas at Arlington.
Authors: Maleeha Sheikh, Loren Gonzalez, Pritesh Das, Rony Kumar Shill, Md Zahidur Rahman Farazi.

## What this project is

We reproduce the published optimum (30,728) for benchmark instance `cflp-ci_11` of the multi-source capacitated
facility location problem with customer incompatibilities (Ceschia and Schaerf, 2024) using an independent
Gurobi mixed-integer model. We then add a reserve-capacity requirement (rho) and solve nine reserve levels
(0% to 20% in 2.5-point steps), changing only rho in the capacity constraints. The instance has 69 candidate
facilities, 156 customers and 662 incompatible customer pairs. No disruption is simulated, so the results show
the modeled cost of holding reserve capacity, not resilience.

## Folder layout

```
group2-cflp-ci/
  README.md
  requirements.txt          library ranges and Python version
  requirements-lock.txt     pip freeze from the run that produced the results
  data/raw/                 cflp-ci_11.dzn exactly as downloaded (never edited)
  data/processed/           parsed arrays written by the notebook
  notebooks/                IE5301_Group2_Gurobi_Final.ipynb (the only notebook)
  results/tables/           CSV tables written by the notebook
  results/figures/          PNG figures written by the notebook
  results/run_metadata.json solver version, data SHA-256, statuses and gaps
  report/                   final report (PDF)
```

## Requirements

- Python 3.11 (results were produced with 3.11.7).
- **A Gurobi licence** (free academic licences are available). The model has about 21,600 variables and
  over 67,000 constraints, far beyond the size-limited licence that comes with `pip install gurobipy`.
  Never commit your licence file (`gurobi.lic` is in `.gitignore`).

## Install

Windows (PowerShell):

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

macOS / Linux:

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`requirements-lock.txt` lists the exact versions used for our results (`pip install -r requirements-lock.txt`).

## Run (one command)

From the project root:

```
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 notebooks/IE5301_Group2_Gurobi_Final.ipynb
```

The timeout flag matters: the default 30-second cell limit is shorter than a single solve.
Alternatively, open the notebook in JupyterLab and choose **Kernel > Restart and Run All**.
In our report the three main solves took about 3.5 minutes combined, and the nine-level sweep adds six more.

The notebook stops with an error if the baseline objective is not certified optimal and equal to 30,728, if any
scenario is not solved to proven optimality, if any independent feasibility audit fails, or if the previously
reported 10% and 20% objectives (31,665 and 33,442) are not reproduced.

## What comes out

| Report item | File |
|---|---|
| Table 2 (0%, 10%, 20% scenarios) | `results/tables/main_scenarios_0_10_20.csv` |
| Table 3 (nine-level sensitivity) | `results/tables/reserve_sensitivity_increments.csv` and `scenario_summary_9levels.csv` |
| Figure 1 (cost and open facilities, nine levels) | `results/figures/sensitivity_cost_and_facilities_9levels.png` |
| 56.58% capacity-only reserve bound | `results/tables/capacity_feasibility_bound.csv` |
| Facility choices and customer allocations | `facility_results.csv`, `customer_allocations.csv`, `facility_transitions_9levels.csv` |
| Solver version, data hash, statuses, gaps | `results/run_metadata.json` |

Key results to compare against the report: optimal cost 30,728 / 31,665 / 33,442 at 0% / 10% / 20% reserve,
with 32 / 35 / 39 open facilities.

## Data

`data/raw/cflp-ci_11.dzn` comes from the Intelligent Optimization Lab (University of Udine) repository,
https://github.com/iolab-uniud/ms-cflp-ci, accessed Oct. 29, 2026. The raw file is never edited; all
parsing and fixes happen in code. The notebook downloads it only if it is missing. Its SHA-256 hash is printed
when the notebook runs and saved in `results/run_metadata.json`. Costs are in benchmark units, not dollars.

## Reference

S. Ceschia and A. Schaerf, "Multi-neighborhood simulated annealing for the capacitated facility location
problem with customer incompatibilities," Computers & Industrial Engineering, vol. 188, Art. no. 109858, 2024,
doi: 10.1016/j.cie.2023.109858.

Note: solve times vary with hardware, so the runtime column differs from the report. The costs, facility counts and solver statuses reproduce exactly.
