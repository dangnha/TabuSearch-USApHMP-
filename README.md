# Tabu Search for the Multi-Objective Hub Location Problem

This repository contains the source code for the paper **"Metaheuristics for Multi-Objective Hub Location Problem"** (Journal of Industrial Engineering and Management, JIEM — Q2).

The project solves the **Uncapacitated Single Allocation p-Hub Median Problem (USApHMP)** using Tabu Search. It provides two approaches:

1. **Single-objective** — minimize total transportation cost.
2. **Multi-objective** — minimize total cost **and** maximum travel time simultaneously, using a Pareto-based Multi-Objective Tabu Search (MOTS).

---

## Repository structure

```
optimization-code/
├── data/
│   ├── AP/                      # Australia Post instances (single-objective)
│   │   ├── generated/           # small instances (10.x, 20.x, ..., 100.x)
│   │   ├── generated_large/     # larger generated instances
│   │   ├── generate.c
│   │   └── generate_all.py
│   └── TL/                      # multi-objective instances (10.x, 54.x) + source Excel
│       ├── 10.2 ... 10.5
│       ├── 54.2 ... 54.10
│       └── data10x10-54x54.xlsx
│
├── single_objective/
│   ├── main.py                  # run single-objective Tabu Search
│   ├── data.py                  # load AP instances
│   ├── utils.py                 # parsing, cost function, Tabu Search
│   ├── plot.py                  # visualize solutions from solution.txt
│   ├── test.py                  # scratch test / cost sanity check
│   ├── show.py                  # helper for potential-hub ordering
│   ├── criteria.txt             # stopping criteria notes
│   ├── solution.txt             # pre-computed results used by plot.py
│   └── visualize/               # generated step images per instance
│
└── multi_objective/
    ├── main.py                  # run multi-objective Tabu Search + all plots
    ├── data.py                  # load TL instances
    ├── utils.py                 # parsing, cost/time, dominance, Tabu Search
    ├── read_data.py             # generate .txt instances from the Excel file
    ├── handle_solutions.py      # post-process generated-solution counts
    ├── plot_box.py              # cost/time deviation box plots
    ├── plot_iteration.py        # Pareto-front size over iterations
    ├── plot_pareto.py           # Pareto front per (n, p)
    ├── plot_pareto_MOTS_NSGAII.py
    ├── plot_performance.py      # best cost/time over iterations
    ├── plot_solution.py         # solutions per iteration
    ├── hub_node.txt             # list of experiments to run
    ├── box_plot_data.txt        # NSGA-II baseline data for comparison
    ├── output/                  # pareto/solution/iteration logs
    └── figures/                 # generated plots
```

---

## Requirements

- Python 3.10+
- NumPy, SciPy, Matplotlib, pandas, openpyxl

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## How to run

### 1. Single-objective Tabu Search

```bash
cd single_objective
python main.py
```

- `main.py` loads an AP instance, runs Tabu Search, and prints the best hubs, objective value, allocation, and runtime.
- By default it runs only `["10.2"]`. Edit the `experements` list in `main.py` to run other instances (e.g. `["10.2", "10.3", "20.2"]`).

To visualize a pre-computed solution set:

```bash
python plot.py
```

`plot.py` reads `solution.txt` and saves step-by-step figures into `visualize/<n>-<p>/`.

### 2. Multi-objective Tabu Search (MOTS)

```bash
cd multi_objective
python main.py
```

- `main.py` reads the experiment list from `hub_node.txt`, runs the Pareto-based Tabu Search, and writes results to `output/`.
- After optimization, it automatically runs the `plot_*.py` scripts and saves figures into `figures/`.

---

## Problem and methods

The hub location problem routes flows between origin/destination nodes through a set of hub nodes. The classic **USApHMP** minimizes:

```
sum_{i,j} w_ij * (ksi * d(i,k) + alpha * d(k,l) + delta * d(l,j))
```

where `k = assignment[i]` and `l = assignment[j]` are the hubs serving nodes `i` and `j`.

The multi-objective extension also minimizes the **maximum travel time** across all origin-destination pairs, forming a Pareto front of non-dominated (cost, time) solutions.

Tabu Search explores the neighborhood by swapping hub/non-hub nodes while a tabu list prevents revisiting recent solutions.

---

## Notes

- `single_objective/solution.txt` already contains pre-computed results for several instances; it is used by `plot.py`.
- `multi_objective/box_plot_data.txt` is the NSGA-II baseline used for comparison plots.
- `multi_objective/read_data.py` is a standalone generator: it converts the Excel dataset into the `.txt` instance files used by the solver.
