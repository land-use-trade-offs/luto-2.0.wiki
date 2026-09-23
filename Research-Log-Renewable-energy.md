# Research log: Renewable energy

Solar and wind: inputs, economics, capacity, maps.

6 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-16 | An audit of every renewable energy input, and five things it turned up |
| 2026-09-11 | Solar and wind kept their host's full farm margin on land that no longer produced |
| 2026-08-14 | Auditing the renewable-energy inputs from raw data to solver |
| 2026-08-13 | Reading the renewable output layers, and why a small MWh cutoff is needed for maps |
| 2026-08-06 | What the renewable capex input contains and what a run actually pays per MW |
| 2026-07-28 | Recovering installed MW from reported MWh without an aggregation bias |

---

### 2026-09-16 — An audit of every renewable energy input, and five things it turned up

**Question.** The renewable energy module (utility solar PV and onshore wind as agricultural management options) reads four spatial layers, two existing-capacity layers, two exclusion masks and three tables. What does each one actually contain, and does the code read them the way their names suggest?

**What was tried.**
- Reading each input once, recording its dimensions, units and ranges, and tracing which function reads it.
- A one-page illustration: two technology columns, with each spatiotemporal layer drawn as a fan of maps over the years. The 5.3 GB layer file is read once and cached block-reduced 6x (18 MB).
- Counting the cells each exclusion mask removes at the default settings.

**What went wrong or surprised us.**
- The existing-capacity layers hold capacity commissioned in each year, not a running total. `quantity.get_exist_renewable_capacity` sums them itself; anything that reads the layer directly would understate the fleet by roughly an order of magnitude.
- Two input files are no longer read by any code, and they disagree with the files that are: an old electricity price table on a different scale (210–455 vs 27–114 A$/MWh), and a per-state existing-capacity table that totals about a quarter of the layer the model uses.
- The settings docstring for `RENEWABLE_TARGET_SCENARIO_TARGETS` names a scenario (`'Gladstone - BESS Sensitivity'`) that the targets CSV does not contain. Selecting it gives an empty target table, not an error.
- A GBF2 exclusion "cut of 20" removes 51.9 % of land cells, not 20 %. The cut indexes a Zonation performance curve (cumulative benefit against ranked area over the Zonation domain), not a share of LUTO's cells. A cut of 5 already removes 42.5 %.

**What was found.**
- Capacity factor has no year or scenario axis, so sweeping `RENEWABLE_TARGET_SCENARIO_INPUT_LAYERS` moves only cost and grid loss.
- Grid loss has no technology dimension, and the layer years start at 2030 (earlier years are clamped).
- The land-use bundle covers every compatible land use. Its multipliers are applied as relative changes to the host's cost and revenue, `c x (p*o - 1)` and `r x (p*v - 1)`.

**What changed.**
- The facts are written up beside the inputs. The dead files and the wrong scenario name were flagged for removal and correction.

**Lesson.** When a setting is called a "percent cut", check what the percentage is of before reporting it; here the two readings differ by a factor of 2.6.

---

### 2026-09-11 — Solar and wind kept their host's full farm margin on land that no longer produced

**Question.** Someone reported that putting renewables on farmland reduced production but not the matching farm cost. Is the renewable agricultural-management option priced inconsistently?

**What was tried.**
- Read the renewable bundle: per (lever, host land use, year) a `Productivity` p, `OM_Cost_Multiplier` o and `Revenue` multiplier v. Only the quantity effect used p (`q × (p − 1)`); revenue used `r × (v − 1)` with v = 1 everywhere, and cost used `c × (o − 1)`.
- Compared with every other ag-management option: all of them move revenue with productivity. Renewables were the only exception.
- Recomputed per-host column economics with the model's own functions, gated so the reproduced quantity ratio equals p (max difference 8.6e-9).
- Swapped a candidate fix in at runtime and solved both versions at RES10, first as two 20-year steps, then along the default 5-year timeline.

**What went wrong or surprised us.**
- Fixing cost alone, the reported symptom, would have made things worse: the hosted hectare would keep the host's full revenue while paying less cost. Revenue and cost have to move together.
- Whether fixed farm costs should stay when output is displaced was debated. It was settled as a design rule: an ag-management effect is a relative change to its host's revenue and cost. Splitting cost components belongs in the ag cost functions.
- A two-step run showed a few thousand hectares of wind moving between hosts; the 5-year run did not reproduce it. Differences that size sit inside LP degeneracy at `OPTIMALITY_TOLERANCE = 0.01`.

**What was found.**
- On hosts with p = 0 (e.g. solar on winter cereals), the column kept 100 % of the crop margin while producing nothing.
- Under default settings the accounting error was ~10 MAUD/yr from 2035 (≈ 0.01 % of the objective). Renewable generation, production (≤ 0.001 %) and land use were essentially unchanged, because solar mostly sat on grazing land with p ≥ 1 or low margins, and wind keeps 98 % of its host's output.
- On the 5-year timeline the objective gap tracked the phantom margin year by year.

**What changed.**
- `revenue.py` / `cost.py` renewable effects became `Δr = r × (p·v − 1)` and `Δc = c × (p·o − 1)`; electricity revenue and renewable OPEX/CAPEX were unchanged (commit 2e3c73ab). GHG and water carry the same pattern and were left open.

**Lesson.** When an option scales its output, scale its revenue and cost by the same factor; fixing only the symptom that was reported can widen the error.

---

### 2026-08-14 — Auditing the renewable-energy inputs from raw data to solver

**Question.** Solar and wind enter LUTO as agricultural-management options driven by targets, prices, a land-use bundle table and several spatial layers. What does each input actually contain, how does the model use it, and what do the numbers imply for where and why renewables get built?

**What was tried.**
- Read the three upstream preparation scripts and the model code that reads their outputs, then listed every file with its size and whether the model's copy matched the source.
- Summarised each input (targets by scenario, state prices, bundle multipliers, the capacity-factor, cost and loss layers, existing capacity, the two exclusion masks) and ran consistency checks.
- Calculated a unit cost per MWh with LUTO's own formulas and compared it with the electricity price.

**What went wrong or surprised us.**
- With the default `AMORTISE_UPFRONT_COSTS = False`, `tools.amortise()` does nothing, so the full installation cost is charged in every year of the run. That is 99 % of the annual renewable cost and about 13× the amortised figure. A docstring said "amortised annual cost".
- The "distribution loss" layer looked like a power-flow result. It is a distance-decay function: its correlation with distance to the nearest transmission line is −0.997.
- The two biodiversity exclusions behave differently. The GBF2 mask removes the decision variable. The MNES mask only removes cells from the target's left-hand side, so renewables can still be built there; they just do not count towards the target. The MNES layer covers only one state but is applied nationally.
- A nearest-neighbour gap fill had overwritten every legitimate zero. Some transmission-scenario layers held their 2050 values in every year. The layers start in 2030, and earlier years reuse the 2030 values.
- One target-scenario name listed in the settings documentation does not exist in the targets CSV, and choosing it fails in the solver. Two delivered inputs (one bundle multiplier, one water column) are never read.

**What was found.**
- A MWh costs more than it earns in every configuration tested: about 1,100–1,300 AUD/MWh as configured, or about 100 amortised, against prices of 47–81. Renewables are built only because the target forces them, so their siting is a "cheapest MWh" choice.
- For solar, the capacity factor is nearly flat across the country, so grid-connection cost drives siting. Wind is the only technology whose resource layer carries real spatial signal.

**What changed.**
- The quantity docstring was corrected to state that the loss layer is a surviving fraction. The other items were logged as caveats and open issues.

**Lesson.** Before tuning a module, work out what one unit of its output costs and earns under the shipped settings. A default flag can dominate the economics.

---

### 2026-08-13 — Reading the renewable output layers, and why a small MWh cutoff is needed for maps

**Question.** How do you get a clean spatial picture of where a full-resolution run put solar and wind: rasters, vectors and hex heat maps from the 2050 renewable output?

**What was tried.**
- Opened `xr_renewable_energy_<year>.nc`. It is written by `save2nc` in the stacked valid-layer form: one `data(cell, layer)` variable with a CF-compressed MultiIndex. It has to be decoded with `cf_xarray.decode_compress_to_multi_index` and unstacked to (am, lm, lu).
- Mosaicked solar and wind into one categorical raster (none / solar / wind / both), with and without the injected `Existing Capacity`.
- Studied the per-cell MWh distribution to choose a presence cutoff, then built a 10 km equal-area hex grid and vectorised the patches.

**What went wrong or surprised us.**
- Opened with plain `xr.open_dataset`, the layer coordinate is an opaque integer.
- `ALL` levels are sums. `Existing Capacity` is carried only on `lm='dry'` (zeros on `irr`), so `lm='ALL'` does not double-count. Summing every level by hand would.
- State clipping needs the state layer rebuilt from inputs, because `save2nc` drops the region coordinate. `fakedata` must be built with `settings.RESFACTOR` forced to 1, otherwise the mask is wrong.
- The per-cell MWh distribution was bimodal: a speckle tail of cells at 10–1,000 MWh (small fractional shares), a gap, then real deployments at 1e4–1e6 MWh.
- The summed layer came out a few per cent below the state targets although the targets are hard constraints. The gap was put down to coefficients below `SOLVER_COEFF_MIN` being dropped when the rows are built.
- Writing to an existing GeoPackage appends rather than replaces. Shapefile field names are cut to 10 characters, so the script asserts their length.

**What was found.**
- A 1,000 MWh cutoff removed about a third of the non-zero solar cells and a sixth of the wind cells, but only ~0.2 % of generation. 10,000 MWh gained little, and 100,000 cut into real deployments.
- Deployment was fragmented: a median patch of about one cell, and only a few large clusters.

**What changed.**
- No change in `luto/`; reusable extraction, mosaic, hex and vectorising scripts.

**Lesson.** Before mapping presence from a fractional-share model, look at the value distribution: a tiny cutoff removes visual speckle at almost no cost to the totals.

---

### 2026-08-06 — What the renewable capex input contains and what a run actually pays per MW

**Question.** A collaborator derived capital costs of about $7.5m/MW for wind and $2.1m/MW for solar from LUTO outputs, and asked whether the inputs were too high. What are the capex inputs, and what does the model actually pay?

**What was tried.**
- We traced the chain from the delivered capex rasters (AUD 2024 per kW) through preprocessing into `Cost_of_install_AUD_kw` in `renewable_energy_layers_1D.nc` and the cost functions in `cost.py`.
- We tested whether the raster is plant cost plus transmission cost: for every cell, wind capex − solar capex should equal wind plant cost − solar plant cost.
- We recomputed realised capex on the cells a run actually built: new-build area × `INSTALL_CAPACITY_MW_HA` × the layer value, with the run's resolution mask rebuilt exactly.
- We validated by recomputing opex the same way and comparing the total with the run's reported ag-management cost.
- We tested alternative numerators and denominators to see which reproduces the reported figures.

**What went wrong or surprised us.**
- The capex layer is not a plant-only cost. It is a flat national plant cost plus a spatial transmission-connection cost shared by both technologies. The identity held to 0.0005 AUD/kW across 4.6 million cells. Transmission was about half of wind capex and about 70 % of solar capex at the median cell. Opex had the same structure.
- LUTO never reports nameplate MW. The production output is MWh delivered, and `MWh / 8760` is nameplate derated by capacity factor and losses (about 0.32 for wind, 0.23 for solar), which inflates $/MW three- to fourfold.
- The solver objective and the reported economics count capex differently. The objective prices the standing stock through the variable, while the report books capex on new build only (`dvar_delta × capex / gap`).
- Year-by-year $/MW spiked in years with almost no build. When a single cell supplies the whole year, the average is just that cell's value.

**What was found.**
- The optimiser sites renewables where transmission cost is near zero, so realised capex was close to plant cost only: about $0.97m/MW solar and $2.66m/MW wind (AUD 2024), 2–3× below the collaborator's figures.
- Averages over years must be weighted by capacity. About 95 % of MW was built in years where the ratio is stable.
- The renewable transition functions return zeros, so capex is not double counted.

**What changed.**
- Nothing in `luto/`. A stale documentation claim, that renewable transitions carry the upfront capex, was flagged.

**Lesson.** Before comparing a derived unit cost with an external benchmark, check what the input bundles and whether the denominator is nameplate or delivered capacity.

---

### 2026-07-28 — Recovering installed MW from reported MWh without an aggregation bias

**Question.** Reports give renewable output in MWh, but installed capacity (MW) was needed by state and year. Can MW be recovered by dividing MWh by 8,760 × capacity factor × distribution loss, and at what level of aggregation?

**What was tried.**
- Documented the yield formula in `get_quantity_renewable()`. The capacity factor is a static per-cell layer (no year, no scenario). Only the distribution-loss layer changes by year and scenario, and the model limits its year to 2030 or later.
- Saved a small per-cell extract (cell, state, area, solar CF, wind CF) so that the 5.3 GB layer file never had to be read again.
- Method A (exact): MW = `INSTALL_CAPACITY_MW_HA` × area under the option.
- Method B: MWh divided by the state-mean CF × DL.
- Method C: the same division done cell by cell, then summed.

**What went wrong or surprised us.**
- Method B overstated MW by 8 % for solar and 47 % for wind. The solver builds on the best cells, so the capacity factor weighted by output is well above the plain cell mean. The gap is large for wind, whose CF varies a lot across cells, and small for solar, whose CF is nearly uniform.
- Selecting `lu = 'ALL'` silently includes the injected "Existing Capacity", whose MWh was calculated with the 2030 loss layer as a proxy. The capacity factor is technology-specific, so `am = 'ALL'` cannot be divided either.
- The distribution-loss layer is specific to the input-layer scenario, so runs with different layer scenarios need their own divisor.

**What was found.**
- The per-cell back-out (method C) matched the area method to 0.0000 % for both technologies. The area method needs no capacity factor at all and reads a small CSV, so it became the method used.

**What changed.**
- No model change. The analysis now uses the area method, and existing capacity is reported separately from the MW the model installs.

**Lesson.** Do not divide an aggregate by an average when the optimiser chose which cells to use. Divide cell by cell, or use a quantity that needs no division.
