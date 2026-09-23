# Installation

## What you need

| | |
|---|---|
| Python | 3.12, installed through the conda environment below |
| Memory | 16 GB at `RESFACTOR >= 10`; 32 GB or more at `RESFACTOR = 5`. Full resolution (`RESFACTOR = 1`) is an HPC job: budget several hundred GB, and expect the output-writing phase to set the peak |
| Disk | about 50 GB for the input data and outputs |
| Solver | a Gurobi licence (free academic licences are available at gurobi.com); `gurobipy` is pinned to 13.0.0 |
| Operating system | Windows 10/11, macOS 10.15+, or Linux |

## 1. Clone the repository

```bash
git clone https://github.com/land-use-trade-offs/luto-2.0.git
cd luto-2.0
```

## 2. Create the conda environment

```bash
conda env create -f requirements.yml
conda activate luto
```

All pinned versions come from `requirements.yml`. If you update an existing environment after pulling new code, check that file for new packages (for example `tabulate`, which the build log needs).

## 3. Set up Gurobi

Get a licence from gurobi.com and install the `gurobi.lic` file where Gurobi looks for it (see Gurobi's licence documentation). On a cluster that uses a token server, point `GRB_LICENSE_FILE` at the licence file in your job scripts.

LUTO2 solves with Gurobi today. We're working on support for other engines, such as IBM CPLEX and NVIDIA cuOpt; see [Other solving engines](How-the-Model-Works#other-solving-engines-in-progress). The `cplex` / `docplex` packages are already in `requirements.yml`, but no code uses them yet and there's no setting to choose an engine.

## 4. Get the input data

The input database is about 40 GB and contains sensitive data, so it isn't in the repository. Ask **b.bryan@deakin.edu.au** for access, then put it in `input/` at the repository root (or point `settings.INPUT_DIR` at it).

## 5. Check the installation

A coarse run is the quickest way to see everything working. This runs one step, 2010 → 2020, at about 50 km resolution, without writing outputs:

```python
import luto.settings as settings
settings.RESFACTOR = 50
settings.SIM_YEARS = [2020]
settings.WRITE_OUTPUTS = False

import luto.simulation as sim
data = sim.load_data()
data = sim.run(data=data)
print(data.last_year)      # 2020 when the year solved
```

Next: [[Running LUTO2]].
