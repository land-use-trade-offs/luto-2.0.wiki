# Troubleshooting

## Memory

- **Raise `RESFACTOR`.** It's the biggest lever by far. As a rough guide: 16 GB is enough at `RESFACTOR >= 10`, 32 GB or more at 5, and full resolution is an HPC job with several hundred GB.
- **Output writing** often sets the peak, not the solve. Lower `WRITE_REPORT_MAX_MEM_MB` so fewer parallel writers start, and keep `WRITE_GBF3_NVIS`, `WRITE_GBF4_SNES` and `WRITE_GBF4_ECNES` at `'off'` or `'selected'` unless you need every layer.
- **Profile a function** with the built-in monitor:

  ```python
  from luto.tools.mem_monitor import trace_mem_usage

  @trace_mem_usage
  def my_step(data):
      ...
  ```

  Every run also logs its memory use to `RES_<n>_mem_log.txt` in the run directory.

## Gurobi licence

- Check where the licence file is and that it hasn't expired. On a cluster, export `GRB_LICENSE_FILE` in the job script, because job scripts often don't source your shell profile.
- A size-limited (trial) licence can't solve LUTO2 models; you need a full or academic licence.

## Input data

- Check that every required file is in `input/` (or `settings.INPUT_DIR`), and that you can read it.
- Some biodiversity targets are prepared only for some resolutions (GBF3/4 target files cover `RESFACTOR` 1–10). Choose a supported `RESFACTOR`, or turn the target off.
- A GBF8 `'medium'` / `'high'` target covers about 10,600 species. At fine resolution the model can be too big to build; use `'CSV_DEFINED'` with a smaller species list.

## A setting seems to have no effect

Several modules read settings when they're imported. Set them before `import luto.simulation`, or edit `luto/settings.py` (see [[Running LUTO2]]). Batch runs each carry their own settings file, so check the run's copy under `Run_<name>/luto/settings.py`.

## The build log fails on `to_markdown`

The build log prints its tables with pandas' `to_markdown`, which needs `tabulate`. Update the environment from `requirements.yml`, or run `conda install -c conda-forge tabulate`.

## A year is infeasible, numeric or stuck

See [[Diagnosing Infeasible Years]].

## Getting help

1. Read `LUTO_RUN__stdout.log` and `LUTO_RUN__stderr.log` in the run directory.
2. Contact the development team: **b.bryan@deakin.edu.au**.
3. Open an issue on [GitHub](https://github.com/land-use-trade-offs/luto-2.0/issues).
