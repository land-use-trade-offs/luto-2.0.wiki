# Research log: Output writing and reporting

Writing outputs and building the report: memory, speed, and reporting correctness.

18 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-22 | Reported production quietly excluded small land-use shares that the solver counted |
| 2026-08-09 | Extending the dust cut to every output layer, and a regression the summary statistics hid |
| 2026-08-09 | Barrier dust made renewables appear on a third of the map |
| 2026-07-22 | Output writing peaked at 258 GB because of uncapped workers, not copies of the data |
| 2026-07-15 | Exporting option-level values to explain why the optimiser chose a land use |
| 2026-07-02 | Rebuilding transition reports from the solved from-to flows |
| 2026-06-18 | Annual and 5-yearly runs report different one-off costs per year but agree over each window |
| 2026-06-12 | Annual-rate outputs were divided by the year gap a second time |
| 2026-05-30 | Profiling each output writer on its own, and what a 100-species test run hides |
| 2026-05-29 | SNES score writer used about 200 GB at full resolution because of a dense intermediate array |
| 2026-05-29 | Report data build sped up 166 times by replacing many small to_dict calls |
| 2026-05-29 | Chunked biodiversity map layers were invisible to the report pipeline |
| 2026-05-28 | Re-profiling biodiversity writers to set write-stage parallelism |
| 2026-05-27 | SNES writing took three quarters of an eight-hour run because of 1,552 dask recomputations |
| 2026-05-27 | A sparse SNES score writer, and the silent axis-order bug in going from xarray to numpy |
| 2026-05-25 | Threading the biodiversity writers is limited by NetCDF, and SNES needs sparse inputs first |
| 2026-05-21 | A memory-budget tier scheduler for the output write phase |
| 2026-05-20 | Transition writers 5–6.5 times faster by swapping to_dataframe for a matrix product |

---

### 2026-09-22 — Reported production quietly excluded small land-use shares that the solver counted

**Question.** A target year's production was taken from the demand constraint's own product (`q_block @ x`), while the base year's was recomputed from the decision variables. Could both be computed the same way, from the stored decision variables, so that no extra matrix had to be kept beside the model?

**What was tried.**
- Computing production after the solve with `data.get_actual_production_lyr`, the function the base year already used, and comparing it with the constraint's own number on the same solution.
- Splitting the difference into non-ag, ag and ag-management parts, and recomputing each by name from the solver inputs.

**What went wrong or surprised us.**
- The two numbers differed by up to 7.5e-3 relative (about 16,000 t), for every commodity, and almost always lower on the recomputed path. That is far more than the coefficient floor could explain.
- The first suspect, the `SOLVER_COEFF_MIN` drop, was ruled out: a dense recomputation from the solver inputs reproduced `q_block @ x` to the last digit.
- The cause was elsewhere: the converters `ag_mrj_to_xr`, `non_ag_rk_to_xr` and `am_mrj_to_xr` zero every cell whose total share is at most 0.01 (`threshold=0.01`). This is a clean-up for maps, but it had also been applied to the production total, so the base year's reported production had always left out those slivers.

**What was found.**
- The gap was mostly ag-management slivers (2–30 % of that part per commodity) plus a little ag (hay 8e-4).
- With `threshold=0`, the recomputed production matched the constraint's view within 7.5e-7 relative, which is float32 accumulation.
- For the base year, 19 of 26 commodities were unchanged; the rest rose by 1e-6 to 8.6e-4 relative.

**What changed.**
- `get_actual_production_lyr` takes a `threshold`; the stored total (base year and target years) passes 0. The map writers keep 0.01, and their docstrings now say the spatial layers sum to slightly less than the total.

**Lesson.** A display clean-up (dropping tiny values from maps) must not feed a model total; keep one threshold for pictures and none for accounting.

---

### 2026-08-09 — Extending the dust cut to every output layer, and a regression the summary statistics hid

**Question.** Barrier dust is not specific to renewables. Every layer built as dvar × per-cell rate (area, economics, GHG, water, biodiversity) carries it. Could the renewable fix be applied to all 57 layer families, about 100 k layers per run?

**What was tried.**
- Masked each layer with its matching decision variable at `dvar ≥ 1e-3` (ag, ag-management or non-ag, depending on the layer's dimensions). Layers with no matching variable fell back to a `|value|` 99 % rule.
- Applied the threshold to `|value|`, because 28 families carry real negative values. NaN (nodata) was left alone.
- For `ALL` aggregates, kept a cell if any of its components survived, so the model's own totals were preserved exactly.
- Ran a pilot, then all runs with 40 workers (about 23 minutes each). Recorded before and after values for every layer.

**What went wrong or surprised us.**
- The `ALL` union was built from every value in the decision-variable file, not only the values present in the layer being filtered. The ag-management file holds nine options, so any cell with any option kept the renewable `ALL` map painted. The headline map still covered 30.65 % of the country. Whole-file statistics looked fine (99.4 % of |value| kept) because dust weighs almost nothing. A person looking at the map found it.
- Transition layers carry land-use levels but are flows between land uses, so masking them by the end-state dvar removed 49 % of transition GHG.
- Ag-management adoption is genuinely fractional, so a flat cut removed 12 % of that area.
- On signed layers, removing small cells changed the sign of 68 net totals, although each cell's value was untouched.

**What was found.**
- After two fixes (unions restricted to the file's own values; any file whose name contains "transition" uses the value rule), plus a guard that redoes a file under the value rule if masking would cost more than 5 % of its |value|, no rule lost more than 1 %. Overall, 61 % of painted cells were removed and 99.48 % of magnitude kept.
- The colour ramps had to be recomputed from the corrected values. Otherwise half the fix stays invisible.

**What changed.**
- Output post-processing only. The model-side fix (crossover, or thresholding in `write_*`) is still open.

**Lesson.** Percent of magnitude kept cannot detect a regression in painted area. Check the extent that is drawn directly, starting with the headline aggregate layer.

---

### 2026-08-09 — Barrier dust made renewables appear on a third of the map

**Question.** A full-resolution run's renewable-energy map showed solar or wind on about 30 % of Australia's land by 2050. The model had not built anything like that. Where did the paint come from, and how should it be removed?

**What was tried.**
- Traced the cause. The solver ran barrier without crossover (`SOLVE_METHOD = 2`), which stops at an interior point. Every eligible cell kept a tiny share of the renewable option, and `write_renewable_production()` multiplied that share by the cell's full generation potential.
- Examined the committed share `f` on a 1-in-5 cell sample.
- Compared three thresholds: a per-layer data-driven knee, a cut on MWh/ha, and a cut on `f` itself. Later also tried "keep 99 % of the energy", per layer and pooled.

**What went wrong or surprised us.**
- The colour ramp is set from the 0.5/99.5 % quantiles of non-zero values. With 99 % of the values being dust, the ramp topped out at 0.35 MWh/ha, while real sites produce about 1,000. Every genuine site was drawn the same colour as moderate dust.
- Per-layer rules fail. Most of the 49 component layers (for example, wind on cotton) contain nothing but dust, so the 99 % point of such a layer is itself dust.
- Pooled 99 % rules gave a threshold that moved by three orders of magnitude from year to year. The painted area then rose from 0.18 % to 4.5 % partly because the threshold moved, not because the model built more.

**What was found.**
- `f` has two clear groups: dust at about 1e-6 to 1e-5, an empty gap from 1e-3 to 0.5, and real builds at about 1. The smallest 99 % of non-zero records held 1.7 % of the energy.
- A fixed cut at `f ≥ 1e-3` (0.1 % of a cell, about 0.11 ha) reduced painted land to 0.02–0.38 % across 2020–2050 and kept 98.3–99.8 % of the energy. It leaves "Existing Capacity" untouched, and rebuilding each `ALL` layer by summation reproduced the original to 3e-8.
- There were no negative values. Gurobi keeps lower bounds at exactly 0.

**What changed.**
- A post-processing correction was applied to the report layers. The fix recommended for the model itself is crossover, or the same `f` threshold inside `write_*`, so that maps and charts agree.

**Lesson.** Cut on the quantity that causes the artefact (here the committed cell share), not on the value that is drawn. Rules based on percentiles move with the data.

---

### 2026-07-22 — Output writing peaked at 258 GB because of uncapped workers, not copies of the data

**Question.** For a full annual (41-year) run on the HPC cluster, `write_outputs` peaked at about 258 GB. A 5-yearly run peaked at about 83 GB, and the solve itself at about 100 GB. Where did the memory go?

**What was tried.**
- An A/B test of the obvious hypothesis: every parallel worker pickles its own copy of `data` (58.7 GB uncompressed). We compared joblib's default behaviour with an explicit dump-and-memmap of `data`.
- We measured each worker's private memory (USS) and scaled the worker count from 6 to 15.
- We located which phase of writing hits the peak.

**What went wrong or surprised us.**
- The intuitive hypothesis was wrong. joblib's loky backend already memory-maps large arrays, so each worker's private footprint is only about 0.4 GB. The explicit memmap changed nothing (79 GB vs 83 GB). Memory grew by about 3 GB per worker, linear in the worker count, not in the data size.
- The lightest task set the peak. `get_n_jobs` divided the memory budget by each task's working set and ignored the fixed per-process cost. A task needing about 10 MB (`write_crosstab`) was granted as many workers as there were CPUs.
- The CPU cap applied only on Windows (`if os.name == 'nt'`). On a Linux node, a light task could start around 200 workers, each paying about 0.8 GB.

**What was found.**
- A better model of the peak is: resident parent `data` (grows with years and resolution, about 150 GB at 41 years), plus the concurrent workers x (task working set + about 0.4 GB), plus about 40 GB of accumulated per-cell magnitude lists.
- The peak comes at the end of `write_data` (the light tier), not in map-layer generation.

**What changed.**
- `get_n_jobs` now subtracts the live parent RSS from the budget and charges each worker its working set plus 500 MB. `WRITE_REPORT_MAX_MEM_MB` is now the total RAM budget.
- `max_workers` is capped at `min(os.cpu_count(), 32)` on every platform. `write_data` recomputes the worker count for each tier. A validation write with a 128 GB budget peaked at 123 GB.

**Lesson.** When you budget parallel workers by memory, charge each one its fixed process cost too, or the cheapest task will start the most processes and use the most memory.

---

### 2026-07-15 — Exporting option-level values to explain why the optimiser chose a land use

**Question.** A collaborator wanted to explain why the optimiser picked one option over another in a regional scenario. That needs, for every feasible option in every cell, the pre-optimisation values (revenue, cost, transition cost, profit, production, GHG, water, biodiversity, eligibility), plus the solved shares and the constraint duals. Where should these values come from, and in what form?

**What was tried.**
- Used the solver input module only as a map of which matrices exist and how the objective combines them (profit = revenue − cost − transition).
- Read the values from the raw economics getters that `write.py` calls (e.g. `ag_revenue.get_rev_matrices`, `non_ag_cost.get_cost_matrix`), one GeoTIFF per option per year, clipped to the region's cells.
- Ran a units audit first: one cell compared with the run's own economics output, plus per-layer ranges, before generating thousands of files.
- Reported transition cost two ways: what moving into option j would cost from each cell's actual source land use, and the realised bill (Σ cost × solved flow) as a cross-check.

**What went wrong or surprised us.**
- The solver-facing arrays are rescaled (magnitude 0–1e3) and not in real units. Reading them would silently corrupt every economic layer, so the audit was step one.
- Getters differ: some return per-cell totals, some per-hectare values. Each layer needed its unit checked before dividing by `REAL_AREA`.
- Transition cost depends on the source: there is no single "cost to switch this cell" without the cell's from-state.
- Constraint duals are one national scalar per constraint, not spatial values. A per-cell "shadow map" needs a separate weighting (|dual| × habitat) and has to be labelled as such.
- The first source run was replaced by a more complete configuration once that solved, so everything was regenerated. Scripted exports made this cheap.

**What was found.**
- One final checkpoint holds the solved shares of every year, and the getters rebuild each year's option matrices from it. The whole export needs one checkpoint, not one per year.

**What changed.**
- No change in `luto/`; a reusable GeoTIFF helper built on `arr_to_xr` and a data dictionary that gives units and the source function for each layer.

**Lesson.** To explain an optimum, export raw-unit option values from the economics getters (never the rescaled solver inputs), audit units first, and label duals as national quantities.

---

### 2026-07-02 — Rebuilding transition reports from the solved from-to flows

**Question.** After the solver switched to explicit per-source transition flows, `write.py` still reported transitions with the old "dominant land use per cell" picture and called functions that no longer existed. How should transition cost, area, GHG and water be reported so the report states exactly what the solver charged?

**What was tried.**
- Inspected a fresh single-step checkpoint to confirm the solved flow dictionaries (keyed by source land use, leaves over the source's cells and target land uses).
- Rebuilt each broken writer (`write_economics`, `write_transition_ag2ag`, `write_transition_ag2nonag`, `write_transition_nonag2ag`, `write_ghg`) as one rule: report = Σ over sources of (per-source cost or emission) × (solved flow).
- Replaced the start-to-end transition matrix with a per-cell chain propagated period by period, so a two-hop move (Beef → Sheep → plantings) is reported as one Beef → plantings move.
- Cross-checked every new total against an independent recomputation, and ran the full writer end to end.

**What went wrong or surprised us.**
- The old ag-to-ag "water" column was a dollar-valued licence cost carried under an ML label.
- The old ag-to-non-ag GHG and water blocks multiplied by the flow and again by the target share, which weights new allocations roughly by the square of the change.
- A composition cross-product (start share × end share) bills a cell that stays 50/50 for both directions of a phantom move; on one solution it over-counted cost about 6× compared with the true flows.
- Test traps: the regional CSVs contain the national row twice (once per region level); pandas `.query('abs(...)')` crashed with the default engine on small frames; `types.SimpleNamespace` as a mock broke an `lru_cache` because it is unhashable; the report builder crashed on an empty category because 23 `pd.concat` calls had no empty guard.

**What was found.**
- Report totals now match the solver's charged quantities to about 1e-7 relative, and the same total appears in three writers (economics, transition, GHG).
- On a matched-settings comparison, non-transition outputs were unchanged (production, demand, water limits identical; ag area and revenue within ~0.1 %).
- Splitting the change in reported ag-to-ag cost: the method alone lowered it 37 % on the same solution; the new solution itself moved 27 % more land.

**What changed.**
- The transition writers, the transition parts of `write_economics` and `write_ghg`, and the start-to-end matrix in `luto/tools/write.py` read the solved flows; `create_report` gained an empty-safe concat helper.

**Lesson.** Report a flow model from its solved flow variables, never from differences between start and end shares, which can neither attribute a move to its source nor tell a real move from a mixed cell that stayed put.

---

### 2026-06-18 — Annual and 5-yearly runs report different one-off costs per year but agree over each window

**Question.** After fixing write.py so that only period-aggregate values (one-off transition and installation costs) are divided by the year gap, we compared a 5-year-step run with an annual run of the same scenario. Land areas matched closely at the shared years, but renewable CAPEX and ag → non-ag transition costs looked very different. Was there still a reporting bug?

**What was tried.**
- Compared ag, non-ag and ag-management areas at the shared years (2020, 2025 … 2050).
- Rebuilt renewable CAPEX from first principles: new adoption since the previous simulated year × per-hectare CAPEX ÷ gap. Checked it against the CSVs.
- Checked consistency over windows rather than single years: 5-year CAPEX × 5 should equal the sum of the annual run's CAPEX over the same five years.
- Repeated the check for non-ag economics. Operating cost and revenue should not depend on the gap; transition costs are divided by it.

**What went wrong or surprised us.**
- Comparing single years was misleading. In the annual run, the value reported for 2030 covers only the 2029 → 2030 step. If adoption is uneven within the window, that one year can be 0.01× or 2.4× the 5-year average. Several "discrepancies" were timing, not bugs.
- The window check did not close for ag → non-ag transition costs. The annual run's window totals were 1.4–2.1× the 5-yearly run's in every window, while the underlying land change was similar.

**What was found.**
- Renewable CAPEX is consistent: window totals agree within about 5 % (ratios 0.99–1.05), so the ÷gap annualisation is right for installation costs.
- Ag → non-ag transition costs have an extra source of cost in annual runs. It fits a known pattern of the blended cost model at the time, which charged establishment against the full target allocation rather than the net increase, so each additional solve re-charged part of the land. The folder does not confirm the cause.

**What changed.**
- The same day, write.py was changed to charge ag → ag and ag → non-ag transition costs only on the clipped increase in each allocation (`41898b3a`). Later, the exact per-source flow model charged transitions only on actual flows.

**Lesson.** Check one-off costs in outputs with different time steps by summing over matching windows, not by comparing single years; a mismatch that survives the window sum points to a cost being charged more than once.

---

### 2026-06-12 — Annual-rate outputs were divided by the year gap a second time

**Question.** `write.py` had gained `get_year_gap(data, yr_cal)` to turn period totals (one-off transition costs and changes since the previous simulated year) into annual values. We compared a run with 5-year steps against one with 1-year steps. Revenue, cost, production and water came out about 80 % lower in the 5-year run. Why?

**What was tried.**
- We classified every output quantity as either a period aggregate (should be divided by the gap) or an annual rate or stock (should not).
- We removed the division from the annual-rate quantities and re-ran `write_data` for the 5-year run.
- We investigated the mismatches that remained after the fix.

**What went wrong or surprised us.**
- The `/gap` had also been applied to quantities that are already per year: revenue, cost, production, water net yield, renewable MWh, and most GHG matrices. The shortfall matched (gap − 1)/gap.
- One path was missed at first: the one-off installation CAPEX of newly allocated solar and wind cells. The validation runs had renewables switched off, so that code never ran. It was added the next day.
- After the fix, 2020 showed a +900 % difference. This was an artefact: only one of the two comparison runs had been re-written, and the other still divided by a gap of 10.
- Total GHG stayed noisy. That number is not computed in `write_ghg` at all; it is the solver's own GHG expression value, so the fix could not affect it. The difference was a real divergence between the two runs' paths near the point where net emissions cross zero. The runs differed by about 19 Mt against a net value close to zero, because plantings were established at different times.

**What was found.**
- The systematic −80 % errors on revenue, cost, production and water fell to single-digit percentages.

**What changed.**
- `/gap` is kept only on period-transition quantities (ag → ag, ag → non-ag, non-ag → ag, non-ag → non-ag transition cost, area, GHG and water deltas, and renewable CAPEX). It was removed from annual-rate and stock quantities.

**Lesson.** Before annualising, label each output as a stock, a rate or a period total, and check that the validation runs actually exercise every labelled code path.

---

### 2026-05-30 — Profiling each output writer on its own, and what a 100-species test run hides

**Question.** Writing outputs took longer and used more memory than solving. Which writer functions drive time and peak memory at RES5, and which can safely run in parallel?

**What was tried.**
- A harness that loads one saved RES5 data object and runs every `write_*` function for 2050 alone. Garbage collection runs between functions, and each function's own memory timeline is recorded. The functions are labelled with the scheduling groups used by `write_output_single_year` (runs first / high memory / low memory / start–end).
- A re-run on 30 May, on a run with the GBF3 / GBF4 targets switched on, so the biodiversity writers had real work to do.
- A smaller harness for only the NVIS, SNES (first 100 species) and ECNES writers, comparing old and new code.

**What went wrong or surprised us.**
- The first profile (targets off) showed every GBF3/4/8 writer at about 0 s and 0 MB. With targets on they became the most expensive writers by far: SNES 4,727 s, ECNES 2,402 s and NVIS 431 s. NVIS had the largest peak increase of any writer (+15 GB), and it was labelled "low memory".
- Two other writers were also in the wrong group. The biodiversity-quality writer was labelled low-memory but was the third heaviest, and GBF2 was labelled high-memory but was light.
- The 100-species SNES test showed old and new code nearly equal (150 s against 166 s, both with a peak increase of about 4.8 GB). At full resolution the same writer reached about 200 GB, because of a dense intermediate array that a small species batch at RES5 never makes large.

**What was found.**
- Excluding biodiversity, the heaviest writers were the ag to ag and non-ag to ag transition writers (+6.5 and +6.8 GB peak), economics (+4.6 GB) and GHG (+4.7 GB). Without the species writers, one sequential write of one year took about 20–30 minutes at RES5. With them it took over two more hours.

**What changed.**
- The groups were corrected, and the write phase moved to a tier scheduler based on memory budget. The SNES full-size layer builder was rewritten to avoid the dense intermediate array.

**Lesson.** Profile with the features switched on, at a size close to production. A writer that does nothing in the test configuration will be placed in the wrong group.

---

### 2026-05-29 — SNES score writer used about 200 GB at full resolution because of a dense intermediate array

**Question.** At RES5 with 100 species, `write_biodiversity_GBF4_SNES_scores` peaked at about 7 GB. At full resolution (about 2,600 species) it used about 200 GB, much more than simple scaling by cell count would suggest. Were batches accumulating in memory?

**What was tried.**
- Suspected that the per-batch score DataFrames, concatenated in a loop, were building up.
- Worked through the array shapes inside `_save_fullsize_layers`, which is called four times per species batch (ag, non-ag, am, sum).

**What went wrong or surprised us.**
- The DataFrame hypothesis was wrong. The score tables are aggregates by species, region and land use, not per cell, so even 260 batches add only a few MB.
- The real cost was one dense array of shape `[am, lm, lu, batch, NCELLS]`. For the ag-management case that is 10 × 3 × 30 × 10 cells per batch, or 18 GB at full resolution.
- Filling the array through `.loc[]` and then calling `.stack(layer=...)` produced a non-contiguous array, and stacking forced a copy. So 36 GB was live in each call, and about 72 GB per batch across the four calls.
- Memory from earlier batches that the operating system had not yet reclaimed pushed the observed RSS to about 200 GB. Three times 72 GB is 216 GB, which matches.

**What was found.**
- Only a small set of valid layers (typically 50–200) is ever written, but the code allocated the full cross-product first and filtered afterwards.

**What changed.**
- `_save_fullsize_layers` now iterates over `valid_layers` and fills a `(n_valid, NCELLS)` float32 array directly. That is about 400 MB per call at full resolution, down from 36 GB.
- The species dimension is found by name (`layer_dims.index('species')`) rather than assumed to be the last position.

**Lesson.** Before blaming accumulation or garbage collection for memory growth, multiply out the shape of every dense intermediate, and watch for reshapes such as `stack` that silently copy.

---

### 2026-05-29 — Report data build sped up 166 times by replacing many small to_dict calls

**Question.** For a full RES5 run, building the report data took more than an hour and never finished the biodiversity section. Where was the time going?

**What was tried.**
- Timed each stage from log timestamps and from the modification times of the output JS files.
- Benchmarked CSV readers on five SNES score files (135 MB each): pandas default, pandas with pyarrow, polars, pyarrow directly, Parquet, Feather and Dask.
- Benchmarked six ways to build the nested chart dictionary on a 50-species sample and scaled the results to the full 1,937 species.

**What went wrong or surprised us.**
- `write_outputs` took 88 minutes, mostly writing the SNES and ECNES scores (about 20 minutes each).
- In the report stage, SNES Ag alone took 20 minutes (a 208 MB file), and SNES Am was never reached.
- Every `manifest.json` inside a chunk directory was classed as "Unknown" and silently dropped. The chunk-directory logic only handled `.nc` files.
- Dask was the slowest CSV reader (0.4 times the baseline speed, with the most memory).
- The obvious fixes to the dict builder, such as pre-indexing the area table or merging the loops, gained only about 1.1 times.

**What was found.**
- The cost came from two things: a full-table boolean filter for every group, which is O(N²), and thousands of `to_dict(orient='records')` calls on tiny sub-DataFrames. Python overhead per call dominated.
- Taking each column once with `.tolist()` and grouping with a `defaultdict` ran 166 times faster (26.9 s down to 0.16 s on the sample, about 6 s projected for the full set).
- `pd.read_csv(engine='pyarrow')` was 6 times faster with a one-keyword change.

**What changed.**
- `_build_out_dict_bulk` in `create_report_data.py`, used at 21 call sites across the Quality, GBF2, GBF3, SNES and ECNES sections. It was not used for two small Sum sections that add per-group target lines.
- The pyarrow engine for the 6 biodiversity CSV reads.
- `manifest.json` in chunk directories is now recognised.

**Lesson.** When Python code is slow over grouped DataFrames, count the calls before tuning the algorithm. Pulling every column out once can beat any clever per-group lookup by orders of magnitude.

---

### 2026-05-29 — Chunked biodiversity map layers were invisible to the report pipeline

**Question.** Biodiversity map layers had been moved to chunked NetCDF files (`chunk_000000.nc` inside `xr_..._<year>_chunks/`). Several parts of the report pipeline were slow or quietly lost data. What needed to change?

**What was tried.**
- Profiled the magnitude pass, the file discovery step, the SNES per-species aggregation (`_score_to_df`) and the number of JS files produced.

**What went wrong or surprised us.**
- After writing, `_mag_from_chunks` re-read every chunk file from disk to get min/max values that had been in memory moments before.
- `extract_dtype_from_path` matched on the file's own name. `chunk_000000.nc` never matches `xr_`, so every chunk was classed "Unknown" and dropped. The stored base name, `chunk_000000`, would not have matched any query anyway.
- `_score_to_df` looped over species, running a boolean selection, a groupby and `to_dataframe` for each one. On dask-backed arrays that meant about 80 groupby computations per batch of 10 species.
- With 10 species per chunk and about 270 species, each combination produced about 27 small JS files.

**What was found.**
- File discovery for chunked outputs has to use the parent directory name.
- Per-species aggregation can be one matrix product: stack the layer dimensions into a (layers × cells) matrix and multiply by a one-hot (cells × species) matrix for the national total. Regional totals loop over at most 10 species, each limited to its non-zero cells.

**What changed.**
- `save2chunk` returns its magnitude as it writes, and `_mag_from_chunks` was removed.
- `extract_dtype_from_path` and `_base_name_ext` strip `_<year>_chunks` from the parent directory and use that as the base name.
- `_score_to_df` calls `.compute()` once and aggregates with BLAS matrix products.
- `get_map2json_snes` gained `chunk_num` to merge N chunks into one JS file. The page index is grouped the same way so the Vue side builds the right filenames without code changes.

**Lesson.** When you change an on-disk layout (for example, to chunked directories), follow every consumer that finds files by name. Discovery code tends to fail silently rather than with an error.

---

### 2026-05-28 — Re-profiling biodiversity writers to set write-stage parallelism

**Question.** The write stage chooses how many writers to run in parallel from a table of measured peak memory per writer (`n_jobs = floor(WRITE_REPORT_MAX_MEM_MB / peak_delta_mb)`). After recent changes, were the NVIS and ECNES entries still right?

**What was tried.**
- Profiled `write_biodiversity_GBF3_NVIS_scores` and `write_biodiversity_GBF4_ECNES_scores` on a saved RES5 data object, recording duration, peak memory increase and peak working set.

**What went wrong or surprised us.**
- The first ECNES profiling attempt failed before finishing. The region mode was national, but the selected regions were regional names, so the filtered target table was empty. The mismatch gave an empty table rather than a clear error.
- The NVIS peak had gone down (from 17.3 GB to 15.4 GB), while ECNES had gone up slightly (from 7.0 GB to 7.3 GB). Stale entries can err in either direction.

**What was found.**
- NVIS writer: 220 s, 15,447 MB peak increase.
- ECNES writer: 648 s, 7,317 MB peak increase (with the region mode matching the selected regions).

**What changed.**
- The `peak_mb_RES5` table in `luto/tools/write.py` was updated to 15,448 MB for NVIS and 7,318 MB for ECNES (rounded up).

**Lesson.** A memory-based scheduler is only as good as its profile table. Re-profile after changing a writer, and make sure the profiling configuration is self-consistent (region mode matching region names), or the profile measures nothing.

---

### 2026-05-27 — SNES writing took three quarters of an eight-hour run because of 1,552 dask recomputations

**Question.** In a 5-year RES5 run that took 8 h 12 min in total, the SNES score writer took 3 h 35 min and the SNES map layers another 2 h 40 min, about 76 % of the run. Peak memory reached 236 GB. Why was one writer so costly?

**What was tried.**
- Counted the dask `.compute()` calls in the species-batch loop.
- Compared with `write_transition_ag2ag`, which aggregates all land uses in 257 s.
- Read the memory trace of a 100-species profiling run.

**What went wrong or surprised us.**
- Every batch of 10 species, for each of 2 region levels and 4 array types, plus a national total, ran `groupby().sum().to_dataframe()`. For 1,937 species that is 1,552 full recomputations of a 5.7 GB array, moving about 8.8 TB of data per year.
- We had assumed that the growing list of DataFrames drove peak memory, and extrapolated a peak of 346 GB. That was wrong. The trace went up and down with each batch: xarray arrays were freed between batches, and the peak was a constant per-batch spike of about 16 GB.
- The scheduler table had held a 1 MB placeholder for this writer, so all five years ran at once.

**What was found.**
- The cost was repeated materialisation through dask, not the arithmetic. The ag2ag writer avoids it with one BLAS matrix-product pass over cell chunks (reshaped chunk @ region one-hot).
- The per-year peak for all species is about the same as for 100 species, about 17.9 GB.

**What changed.**
- `peak_mb_RES5` for this writer was set to 17,878 MB, so 3 years run in parallel under a 64 GB budget.
- Zero-score rows are filtered before each DataFrame extend in the SNES, ECNES and NVIS writers (12 call sites). For all species this cuts the accumulated baseline from about 44 GB to about 2 GB.
- A cell-chunked matrix-product rewrite was planned. It was later carried out as a sparse numpy writer.

**Lesson.** Count how many times a lazy array is materialised inside loops. With dask, the number of `.compute()` triggers often matters more than the size of any single array.

---

### 2026-05-27 — A sparse SNES score writer, and the silent axis-order bug in going from xarray to numpy

**Question.** The threatened-species (SNES) score writer was slow because of dask/xarray regional groupbys. Could a sparse numpy path that works only on the non-zero species-cell pairs replace it without changing the results?

**What was tried.**
- For each 10-species batch: compute the coarsened habitat score once, take `np.nonzero`, slice every input at those cells only, and add up regional scores with `np.add.at`. Build DataFrames once per batch.
- Benchmarked the aggregation step (`np.add.at` against pandas groupby) and an xarray `isel` then groupby variant.
- Timed `get_resfactored_average_fraction` separately.
- Refactored the loop into named helpers for readability.
- Validated against the archived output of the xarray implementation, 100 species, year 2050.
- Tried an incremental NetCDF writer to avoid the temp-file concat step.

**What went wrong or surprised us.**
- The first sparse version produced a negative "ALL" ag-management score for one species, even though its positive contributions (savanna burning, regrowth) should have dominated.
- Cause: `am_impact_amr.unstack()` sorts the `am` level alphabetically, but the decision-variable array keeps data order. xarray had aligned the two by label without anyone noticing. Once converted with `.values`, the alignment is by position and the wrong impacts were multiplied by the wrong variables.
- xarray `isel` is itself cheap (4 ms), but selecting the union of non-zero cells turns 17,680 real pairs into a 1.68 million-entry rectangle, about 95 times more work.
- The incremental NetCDF writer was feasible but was reverted. The existing temp-file and concat path already matched the downstream report code.

**What was found.**
- 100 species at RES5: old xarray path 607 s and 17.9 GB. Dense numpy 348 s. Sparse 94 s and 4.5 GB. After the alignment fix 119 s, which projects to about 38 minutes per year for 1,937 species.
- `np.add.at` was 18–36 times faster than pandas groupby for the aggregation step.
- After the fix, all 20,783 detailed rows and 1,960 sum rows matched the archive key for key. Differences were float32 summation-order noise.

**What changed.**
- `write_biodiversity_GBF4_SNES_scores` uses the sparse path with helper functions. `am_impact_amr` is reindexed to the `am` and `lu` order of the decision variables before conversion to numpy.

**Lesson.** When moving from xarray to raw numpy, reindex every array to one explicit coordinate order first. Label alignment you never wrote down disappears with `.values`.

---

### 2026-05-25 — Threading the biodiversity writers is limited by NetCDF, and SNES needs sparse inputs first

**Question.** The GBF3 and GBF4 biodiversity writers loop over vegetation groups or species. Would threading speed them up, and would storing the input layers as sparse arrays help?

**What was tried.**
- Ran the NVIS writer with 8 threads and compared it with serial.
- Measured how sparse the three input NetCDF files are, and how long it takes to build a COO sparse version of each.

**What went wrong or surprised us.**
- 8 threads gave only 1.5 times speed-up (551 s to 360 s) for 5.9 GB of extra memory.
- The temp NetCDF writes were serialised behind a lock, because the netCDF4 C library is not thread-safe (it keeps a global ID registry). Threads also hit `RuntimeError: NetCDF: Not a valid ID` from stale per-thread file handles.
- The dense SNES input would take 112 GB, so threading SNES on dense arrays was impossible.

**What was found.**
- Sparsity: NVIS 95.0 % zero (0.8 GB dense, about 125 MB as COO), ECNES 99.6 % zero (5.6 GB to about 88 MB), SNES 99.65 % zero (112 GB to about 1.6 GB, 447 s to build once).
- Loading the whole NVIS array into memory once before the parallel loop removed all per-thread file I/O and the invalid-ID errors.
- Estimated SNES runtime: about 10 h serial, about 1.3 h with 8 threads on sparse inputs.

**What changed.**
- The NVIS writer pre-loads its array with `.load()` and stays dense, since 7 times compression is not worth the overhead.
- Recommendation: build sparse `.npz` versions of ECNES and SNES in `dataprep.py`, so that parallel workers index plain numpy arrays without file handles.

**Lesson.** Before threading an I/O-heavy loop, check whether the file library is thread-safe. Moving the reads out of the loop, and making very sparse inputs sparse, often matters more than the number of workers.

---

### 2026-05-21 — A memory-budget tier scheduler for the output write phase

**Question.** Writing outputs for 5 years with all writers in parallel (12 workers) took 16.4 minutes but peaked at 81 GB. Splitting the writers into a high-memory group run one at a time and a low-memory group run in parallel cut the peak to 34.5 GB, but took 41.3 minutes. Was there something in between?

**What was tried.**
- Profiled every writer for one year (2050) at RES5, one after another with garbage collection between them, recording time and peak memory increase.
- Replaced the two-group split with a budget rule: `n_jobs = floor(WRITE_REPORT_MAX_MEM_MB / peak_delta_mb)`. Writers are grouped by their computed `n_jobs`, and the groups run in turn, most constrained first.
- Tried `prefer='threads'` to avoid starting a new process pool for each group.

**What went wrong or surprised us.**
- Two writers were in the wrong group. `write_biodiversity_quality_scores` (6.1 GB, the third heaviest) had been running unchecked with the "low-memory" writers, while `write_biodiversity_GBF2_scores` (1.8 GB) had been treated as heavy.
- The quality writer kept 28 arrays alive (7 backends × 4 arrays) in accumulator lists until one concat and compute at the end. Deleting intermediates inside the loop did not help, because the lists held references to everything.
- `write_transition_nonag2ag` peaked higher (7.6 GB) than ag2ag, even though non-ag to ag transitions were all zero. It builds a nested dict with one entry per non-ag land use and stacks all of them into a dense array of zeros.
- On Windows, each `Parallel` call starts a new loky pool, costing 3–10 s per group. The threads option was reverted after a pickle error suggested loky was still being used.

**What was found.**
- The tier scheduler ran in 23.3 minutes with a 49.2 GB peak: 39 % less memory than all-parallel, and most of the speed recovered.
- With a 64 GB budget the groups came out at 8, 10, 13 and 16 workers.

**What changed.**
- `WRITE_FUNC_PEAK_MB` holds the profiled peak for each writer. `write_output_single_year` returns `(task, peak_mb)` pairs, and `write_data` runs one group at a time.
- `WRITE_PARALLEL` was removed. `WRITE_REPORT_MAX_MEM_GB` became `WRITE_REPORT_MAX_MEM_MB`.

**Lesson.** Schedule parallel work from measured peak memory per task, not from hand-assigned "heavy" or "light" labels. Profiling showed two of those labels were wrong.

---

### 2026-05-20 — Transition writers 5–6.5 times faster by swapping to_dataframe for a matrix product

**Question.** Which output writers dominate the write phase, and why was `write_transition_ag2ag` taking half an hour for a single year?

**What was tried.**
- Profiled each writer on its own for 2050 at RES5 with `trace_mem_usage`.
- Looked inside `process_chunks`, which the ag2ag and ag2nonag transition writers call 4 times each (area, cost, GHG, water).
- Replaced its hot path with a matrix-product accumulator, first as a separate `process_chunks_numpy` test, then inside `write.py`.

**What went wrong or surprised us.**
- For each 4096-cell chunk, `to_dataframe()` built the full Cartesian product (3 × 29 × 3 × 29 × 4096 = 31 million rows) before a pandas groupby. That added up to about 8.4 billion rows across all chunks and calls.
- After xarray broadcasting, `cell` ended up in the middle of the dimension order, so `reshape(n_combos, -1)` silently mixed cells and combinations until an explicit transpose was added.
- The standalone test reported FAIL. The numbers matched, but the reference CSV used different water-supply labels and had an extra national row, so the row-count join failed. The full write run confirmed the new code was correct.
- Some profiles in the first pass were lost to file conflicts when writers ran together.

**What was found.**
- Aggregation to regions is a matrix product: `chunk.reshape(n_combos, cells) @ onehot(cells, regions)`, keeping only one chunk in memory. On the area array, 460 s dropped to 40 s, 1534/1534 rows matched, and the maximum relative difference was 1.9e-7.
- End to end, ag2ag went from 1,838 s to 282 s and ag2nonag from 824 s to 166 s. Combined transition writing fell from about 44 minutes to about 7.5 minutes.
- The new time bottlenecks are `write_economics` (4.9 min, 11.6 GB peak) and the quality-score writer.

**What changed.**
- The body of `process_chunks` in `luto/tools/write.py` was replaced, with the signature unchanged, so all 8 call sites work as before. It transposes to `(*non_cell_dims, 'cell')` first.

**Lesson.** Grouped sums over a spatial axis are a matrix product with a one-hot region matrix. Never expand an n-dimensional array into a long DataFrame just to group it, and fix the axis order before any reshape.
