# Running LUTO2

## A single run

```python
import luto.simulation as sim

data = sim.load_data()      # reads input/ at the resolution set by settings.RESFACTOR
data = sim.run(data=data)   # solves every step in settings.SIM_YEARS, then writes the outputs
```

`run` always starts from the base year (2010), even if `SIM_YEARS` doesn't list it. It solves one step after another, from each year in the list to the next (with the default list: 2010 → 2020, 2020 → 2025, …; with an annual list such as `list(range(2011, 2051))`: 2010 → 2011, 2011 → 2012, …), and each solved year becomes the starting point of the next. Each run gets its own directory, `output/<timestamp>_RF<resfactor>_<first>-<last>/`, which holds the logs, the per-year outputs and the report (see [[Outputs and the Report]]).

`load_data` is the slow part at low `RESFACTOR`. You can reuse one `Data` object for several `run` calls with the same resolution and input settings.

## Setting up a scenario

Several modules read `luto.settings` when they're imported. The dependable way to set up a scenario is therefore one of:

- **Edit `luto/settings.py`.** This is what the batch tooling does: every run directory gets its own settings file.
- **Set values from a script before importing `luto.simulation`**:

```python
import luto.settings as settings

settings.RESFACTOR = 10                          # about 10 km cells
settings.SIM_YEARS = list(range(2020, 2051, 5))
settings.GHG_EMISSIONS_LIMITS = 'high'           # 'off', 'low' or 'high'
settings.GBF2_TARGET = 'high'
settings.WATER_LIMITS = 'on'

import luto.simulation as sim                    # import AFTER the settings are set
data = sim.load_data()
data = sim.run(data=data)
```

[[Configuration]] explains the settings that matter most.

## Checkpoints and resuming

A long run, typically at full resolution on a cluster, can save a checkpoint after every solved year:

```python
sim.run(data=data, checkpoint_dir='output/my_run/checkpoint')
```

`data_<year>.lz4` is written each time a year solves to optimality, and only the latest one is kept. Running the same command again resumes from that checkpoint instead of starting over.

## When a year doesn't solve

A year is accepted only when Gurobi reports `OPTIMAL`. If the first attempt doesn't, the attempts in `settings.RETRY_PARAMS` are tried in order: barrier by default, then dual simplex. If none succeeds, the run stops at that year and keeps every year before it. It can also stop *before* building the model, when the pre-solve bound check proves a target can't be met (`BOUND_PROP_ON_IMPOSSIBLE = 'stop'`). See [[Diagnosing Infeasible Years]].

## Quick tests

- `settings.RESFACTOR = 20` to `50` makes a year take seconds to minutes.
- `settings.WRITE_OUTPUTS = False` (or `sim.run(data=data, do_report=False)`) skips the output and report writing, which can take longer than the solves.
- `settings.SIM_YEARS = [2020]` runs a single step.

## Many scenarios: batch and grid-search runs

The batch tooling lives in `luto/tools/create_task_runs/`.

1. **Define the runs.** Edit the `grid_search` dict in `create_grid_search_tasks.py`. Each key is a setting, and each value is the list of values to try; one run is created for every combination. Keys that are cluster parameters (`MEM`, `NCPUS`, `TIME`, `QUEUE`) set the job resources. Set `TASK_ROOT_DIR` to where the runs should go, then run the script:

   ```bash
   python luto/tools/create_task_runs/create_grid_search_tasks.py
   ```

   It writes `grid_search_parameters.csv` (one row per run) and one directory per run, `Run_G0001/`, `Run_G0002/`, …. Each has a frozen copy of the `luto/` code with its own `settings.py`, so every scenario can be reproduced exactly.

2. **Launch them.**

   ```bash
   python <TASK_ROOT_DIR>/run_all.py              # everything
   python <TASK_ROOT_DIR>/run_all.py --dry-run    # show what would run, launch nothing
   python <TASK_ROOT_DIR>/run_all.py Run_G0003    # one run
   ```

   `run_all.py` detects the platform. On Linux it submits a PBS job per run; on Windows it starts local processes, `--max` at a time (default 2). Finished runs are skipped. A run that has a checkpoint is resumed; on PBS the resume can get new resources (`--mem`, `--ncpus`, `--time`, `--queue`).

The step-by-step guides are in the repository under `docs/CLAUDE_SKILL/`: `create_task_runs.md`, `submit_task_runs_windows.md`, `retry_task_runs.md` and `redo_failed_write.md`.
