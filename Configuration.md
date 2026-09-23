# Configuration

Every setting lives in `luto/settings.py`, and each is documented there next to its value. This page covers the ones that define a scenario. [[Running LUTO2]] explains how to change them, [[Biodiversity Targets]] covers GBF2/3/4/8, and [[Renewable Energy]] covers solar and wind.

The defaults shown are the values in `settings.py` today.

## Run size and years

| Setting | Default | Meaning |
|---|---|---|
| `RESFACTOR` | `5` | Spatial resolution: 1 is full resolution (about 1 km cells); n keeps every n-th cell in each direction. The biggest lever on run time and memory |
| `SIM_YEARS` | `2020, 2025, …, 2050` | The target years: any list, e.g. annual (`list(range(2011, 2051))`) or 5-yearly. The base year 2010 is always added as the starting point, and each step runs from one listed year to the next |
| `OBJECTIVE` | `'maxprofit'` | `'maxprofit'` (revenue − cost) or `'mincost'` |

## Climate and demand

| Setting | Default | Meaning |
|---|---|---|
| `SSP` | `'245'` | Climate / socio-economic pathway: `'126'`, `'245'`, `'370'` or `'585'`. `SCENARIO` (SSP1–5) and `RCP` are derived from it |
| `DIET_DOM` / `DIET_GLOB` | `'BAU'` | Domestic / global diet: `'BAU'`, `'FLX'` (flexitarian), `'VEG'`, `'VGN'` |
| `CONVERGENCE` | `2050` | The year the diet shift completes: `2050` or `2100` |
| `IMPORT_TREND` | `'Trend'` | `'Static'` (2010 import shares) or `'Trend'` (historical trend) |
| `WASTE` | `1` | Food waste: `1` full, `0.5` halved |
| `FEED_EFFICIENCY` | `'BAU'` | Livestock feed efficiency: `'BAU'` or `'High'` |
| `APPLY_DEMAND_MULTIPLIERS` | `True` | Apply the demand multipliers from the AusTIMES model |
| `PRODUCTIVITY_TREND` | `'BAU'` | Agricultural productivity growth: `'BAU'`, `'LOW'`, `'MEDIUM'`, `'HIGH'`, `'VERY_HIGH'` |
| `CO2_FERT` | `'off'` | CO₂ fertilisation effect on yields (GAEZ v4): `'on'` / `'off'` |
| `DEMAND_BOUNDS` | per commodity | `[lower, upper]` multipliers on each commodity's demand. Most are `[1.0, 1.0]`. Sheep wool is `[0.1, 1.5]` because meat and wool are produced together in fixed ratios |

Demand is always a hard constraint: production must land inside each commodity's bounds.

## Greenhouse gas emissions

| Setting | Default | Meaning |
|---|---|---|
| `GHG_EMISSIONS_LIMITS` | `'low'` | `'off'`, `'low'` (a 1.8 °C, 67 % pathway) or `'high'` (1.5 °C, 50 %). The net land-sector emissions each year must stay under the pathway's limit |
| `CARBON_PRICES_FIELD` | `'CONSTANT'` | Which carbon-price series prices sequestration |
| `CARBON_EFFECTS_WINDOW` | `60` | Years over which planting carbon is averaged to an annual rate: 50, 60, 70, 80 or 90 |
| `RISK_OF_REVERSAL` | `0` | Buffer that discounts above-ground carbon for reversal risk (typical values 0.05–0.25) |

## Water

| Setting | Default | Meaning |
|---|---|---|
| `WATER_LIMITS` | `'on'` | Enforce a minimum net water yield per region |
| `WATER_REGION_DEF` | `'Drainage Division'` | Regions for the water limits: `'Drainage Division'` (13) or `'River Region'` (218) |
| `WATER_STRESS` | `0.6` | The share of historical yield that may be withdrawn; the yield target follows from it |
| `WATER_CLIMATE_CHANGE_IMPACT` | `'on'` | Include climate-driven yield change. Where the worst-case climate impact makes the historical target unreachable, the target is relaxed to what's attainable |
| `LIVESTOCK_DRINKING_WATER` / `INCLUDE_WATER_LICENSE_COSTS` | `1` | Include stock water and water licence costs |

## Land uses and management options

| Setting | Meaning |
|---|---|
| `NON_AG_LAND_USES` | Which non-agricultural land uses are available: Environmental Plantings, Riparian Plantings, Sheep / Beef Agroforestry, Carbon Plantings (Block), Sheep / Beef Carbon Plantings (Belt), BECCS (off by default), Destocked – natural land |
| `NON_AG_LAND_USES_REVERSIBLE` | Whether a non-ag land use can be taken back out. Plantings are irreversible by default (once planted they stay); destocking is reversible |
| `AG_MANAGEMENTS` | Which agricultural management options are available: Asparagopsis taxiformis, Precision Agriculture, Ecological Grazing (off), Savanna Burning, AgTech EI, Biochar, HIR – Beef, HIR – Sheep, Utility Solar PV, Onshore Wind |
| `AG_MANAGEMENTS_REVERSIBLE` | Whether an option can be dropped once adopted (solar and wind can't) |
| `EXCLUDE_NO_GO_LU` | Exclude land uses from designated no-go areas |

## Regional adoption caps

| Setting | Default | Meaning |
|---|---|---|
| `REGIONAL_ADOPTION_CONSTRAINTS` | `'off'` | `'off'`; `'on'` (per-land-use area caps per region, read from `input/regional_adoption_zones.xlsx`); or `'NON_AG_CAP'` (all non-ag land uses together capped at a share of each region) |
| `REGIONAL_ADOPTION_ZONE` | `'NRM_CODE'` | The regions for `'on'`: `'ABARES_AAGIS'`, `'LGA_CODE'`, `'NRM_CODE'`, `'IBRA_ID'`, `'SLA_5DIGIT'` |
| `REGIONAL_ADOPTION_NON_AG_CAP` | `15` | The percentage cap under `'NON_AG_CAP'` |

## Economics

| Setting | Default | Meaning |
|---|---|---|
| `DYNAMIC_PRICE` | `True` | Adjust commodity prices with demand elasticity (price multiplier = 1 + demand change / elasticity) |
| `AMORTISE_UPFRONT_COSTS` | `False` | Spread establishment costs over `AMORTISATION_PERIOD` years at `DISCOUNT_RATE` (default 7 %) |
| `TRANSITION_COST_MULT` | `1` | Scales every land-use transition cost: below 1 makes switching cheaper, above 1 dearer |
| `TECH_ADOPT_MULT` | `1` | Scales the adoption ceilings of Asparagopsis, Precision Agriculture, AgTech EI and Biochar |

## Solver

| Setting | Default | Meaning |
|---|---|---|
| `THREADS` | `32` | Gurobi threads |
| `RETRY_PARAMS` | barrier, then dual simplex | The solve attempts tried in order for each year, each a `(NumericFocus, Method, Crossover, Presolve, BarHomogeneous)` tuple |
| `FEASIBILITY_TOLERANCE` | `1e-6` | Gurobi's primal feasibility tolerance; `ROUND_DECIMALS` and near-zero bound snapping follow from it |
| `SOLVER_COEFF_MIN` | `1e-4` | Coefficients smaller than this are dropped from the constraint matrix |
| `RESCALE_FACTOR` | `1e3` | The magnitude each constraint row is rescaled towards, for numerical stability |
| `BOUND_PROP_ON_IMPOSSIBLE` | `'stop'` | What to do when the pre-solve bound check proves a target unreachable: `'stop'` the run or `'solve'` anyway (see [[Diagnosing Infeasible Years]]) |
| `BOUND_PROP_DROP_FAMILIES` | `[]` | Constraint families whose provably redundant rows are dropped before the build |
| `BOUND_PROP_REL_TOL` | `1e-6` | The relative margin of the bound check |

Every constraint is hard. There are no soft or penalised versions and no `*_CONSTRAINT_TYPE` settings.

## Outputs

| Setting | Default | Meaning |
|---|---|---|
| `WRITE_OUTPUTS` | `True` | Write the outputs and the report at the end of the run |
| `WRITE_REPORT_MAX_MEM_MB` | `65536` | Memory budget for the parallel output writing; the worker count follows from it |
| `WRITE_GBF3_NVIS` / `WRITE_GBF4_SNES` / `WRITE_GBF4_ECNES` | `'off'` | Per-vegetation-group / species / community biodiversity layers: `'off'`, `'all'` or `'selected'` (only the ones the run constrained). `'all'` SNES adds hours |
| `WRITE_CHUNK_SIZE` | `4096` | Chunk size for writing NetCDF |
