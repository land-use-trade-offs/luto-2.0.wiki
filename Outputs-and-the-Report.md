# Outputs and the Report

Every run writes to its own directory, `output/<timestamp>_RF<resfactor>_<first year>-<last year>/`.

```
output/2026_09_23__12_13_13_RF5_2020-2050/
├── DATA_REPORT/index.html      the interactive report: open it in a browser
├── out_2010/ … out_2050/       one directory per year: NetCDF maps and CSV tables
├── Data_RES5.lz4               the whole Data object, solved years included (joblib + lz4)
├── debug_model_<base>_<target>.mps   the latest year's model, saved before its solve (each year replaces the last)
├── model_run_settings.txt      every setting of the run
├── LUTO_RUN__stdout.log        the run log
├── LUTO_RUN__stderr.log        warnings and errors
└── RES_5_mem_log.txt           memory use over time
```

`Data_RES<n>.lz4` can be reloaded with `luto.simulation.load_data_from_disk(path)`, for example to rerun the writing step or inspect a solved year.

## The interactive report

`DATA_REPORT/index.html` is a self-contained Vue.js app that works offline, with charts (Highcharts) and maps (Leaflet). It has views for Area, Economics, GHG, Production, Water, Biodiversity, Renewable and Transition. Each view can be switched between Australia, state and NRM region, and you narrow the data down step by step (e.g. category → management → dryland / irrigated → land use). Real-world solar and wind appear as the land use `'Existing Capacity'`.

## Per-year files (`out_<year>/`)

The maps are NetCDF (`xr_*.nc`), with dimensions such as `lm` (dry / irr), `lu` (land use), `am` (management option) and `cell`, plus an `'ALL'` entry that sums or combines the others. The tables are CSV.

| Topic | Maps (NetCDF) | Tables (CSV) |
|---|---|---|
| Land use | `xr_dvar_ag_`, `xr_dvar_am_`, `xr_dvar_non_ag_` (the solved shares), `xr_map_lumap_` | `area_agricultural_landuse_`, `area_agricultural_management_`, `area_non_agricultural_landuse_` |
| Economics | `xr_economics_{ag,am,non_ag}_{revenue,cost,profit}_`, `xr_economics_*_transition_*`, `xr_economics_sum_profit_` | `economics_*` |
| GHG | `xr_GHG_ag_`, `xr_GHG_ag_management_`, `xr_GHG_non_ag_`, `xr_GHG_sum_`, `xr_transition_GHG_` | `GHG_emissions_`, `GHG_emissions_separate_*`, `GHG_emissions_offland_commodity_` |
| Production | `xr_quantities_*` | `quantity_production_t_separate_`, `quantity_comparison_` (production against demand) |
| Water | — | `water_yield_separate_watershed_`, `water_yield_separate_NRM_`, `water_yield_limits_and_public_land_` |
| Biodiversity | `xr_biodiversity_overall_priority_*`, `xr_biodiversity_GBF*` | `biodiversity_overall_priority_scores_`, `biodiversity_GBF*` |
| Renewables | `xr_renewable_energy_`, `xr_renewable_existing_dvar_` | `renewable_energy_targets_`, `renewable_energy_with_existing_` |
| Transitions | `xr_transition_ag*`, `xr_transition_area_ag*` | `transition_matrix_start_end`, `crosstab*` |

## Diagnostic files, written while the model is built and solved

| File | What it tells you |
|---|---|
| `shadow_prices_<year>.csv` | The **shadow price** of every target row (demand, GHG, water, GBF2/3/4/8, renewables, regional caps): what one more unit of the target would cost, in AUD per unit (per tonne, ML, tCO2e, ha, MWh), with the row's labels (region, species / group / community, commodity, state). A price of zero means the target isn't binding |
| `bound_report_<year>.csv` | The pre-solve check of every target row: impossible, redundant or tight, with the target, the reachable range and any shortfall in real units |
| `bound_preflight_<year>.csv` | Variables that no constraint touches, and any NaN or inverted bounds |

These are the first things to read when a result looks surprising or a year fails. See [[Diagnosing Infeasible Years]].

## Memory and time of the writing step

Writing can take longer than solving, and at full resolution it sets the memory peak.
- `WRITE_REPORT_MAX_MEM_MB` caps the memory the parallel writers may use.
- The per-species biodiversity layers (`WRITE_GBF4_SNES = 'all'`) are the most expensive part.
- `WRITE_OUTPUTS = False` skips writing entirely.
