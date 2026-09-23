# Research log: Scenario design

Designing scenario grids and sweeps so the results can be read cleanly.

10 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-18 | Stacking biodiversity targets by a pivot rule, and how much of a difference is noise |
| 2026-08-27 | Changing the climate while holding demand fixed, and the water floors that made it infeasible |
| 2026-08-26 | From a factorial grid to response curves around one key run |
| 2026-08-17 | Building historical and future FullCAM inputs for tree-planting carbon |
| 2026-08-12 | Redesigning a growing scenario grid as a full factorial, and the settings traps that came with it |
| 2026-08-05 | A constraint-ladder grid for testing regional land budgets on biodiversity plans |
| 2026-07-23 | Adding biodiversity targets one at a time to read each one's pure effect |
| 2026-07-22 | Setting regional species targets by habitat tier, coordinate ascent and a max-min inversion |
| 2026-06-23 | Regional species targets and regional caps on non-agricultural land conflict only when both are on |
| 2026-06-12 | Reproducing an older run's settings after the settings themselves had changed |

---

### 2026-09-18 — Stacking biodiversity targets by a pivot rule, and how much of a difference is noise

**Question.** Several biodiversity families (GBF2, then NVIS, SNES, ECNES, GBF8) are stacked on top of each other. At what level should each family enter the stack, and how do we tell a real marginal cost from solver noise?

**What was tried.**
- For each family, a ladder of uniform levels (5–60 % in 2.5-point steps), both alone on the base target and on top of the stack below it.
- A "pivot" rule for the stack level: the lowest level at which the ladder moves non-agricultural land beyond a small tolerance (0.02 points), that is, the highest level the stack below already delivers for free. A marginal-cost curve is drawn beside it as a second reading.
- The ladder's origin re-solved on the current code, rather than reusing an earlier run of the same scenario.
- Binding species and communities read from non-zero shadow prices at each rung.

**What went wrong or surprised us.**
- Re-solves of the same optimum differ in profit by a small but visible amount. Several rungs came out slightly more profitable than their origin, which is impossible in exact arithmetic. Marginal costs smaller than that spread are noise.
- The land pivot and the cost pivot can differ a lot. In one ladder, land moved just above the vegetation floor, but cost stayed within the noise band for another 10–15 points.
- A family can bind from some level yet cost nothing, because the model relocates restoration rather than adding it. Non-zero duals appeared only well above the land pivot.
- Almost half of one ladder's runs sat below floors that an earlier co-benefit read had already shown, so they could only reproduce the origin.

**What was found.**
- Re-solving the origin on refactored (model-identical) code reproduced the earlier run to within rounding, which confirms the gated refactors did not move results.
- Starting each ladder at the origin's own floor saves a large share of runs.

**What changed.**
- The study's stacking rule: stack levels are fixed by the land pivot; the cost curve is reported beside it. Later ladders start at the floor read from the origin.

**Lesson.** Measure the solver's reproducibility band on the reference run before reading marginal costs, and do not spend runs on levels the reference already exceeds.

---

### 2026-08-27 — Changing the climate while holding demand fixed, and the water floors that made it infeasible

**Question.** How much does climate change alone shift a biodiversity scenario's land use, with food demand held at the middle pathway? In `settings.py`, `SSP` sets `RCP` and `SCENARIO`, which normally moves climate and demand together.

**What was tried.**
- A grep of `luto/data.py`, `luto/economics/` and `luto/simulation.py` for every reader of `SSP`, `RCP` and `SCENARIO`. `SSP` selects water yield and GBF8 suitability layers, `RCP` selects the crop and livestock yield response, and `SCENARIO` selects the demand projections.
- Because the task generator writes each evaluated setting back as a literal, the three can be set independently: `SSP='585'`, `RCP='rcp8p5'`, `SCENARIO='SSP2'`. The generator asserts that triplet and writes a README into each run directory, because it looks like a mistake to anyone reading it cold.
- A ladder of SSP2-4.5, SSP3-7.0 and SSP5-8.5.

**What went wrong or surprised us.**
- There is no RCP7.0 yield-impact input, but `RCP='rcp7p0'` is derived from `SSP='370'`. The 370 leg had to set `RCP='rcp6p0'` explicitly (SSP3-7.0 water and GBF8 layers with the RCP6.0 yield response), which is documented in the run.
- Both hotter legs returned INFEASIBLE OR UNBOUNDED. The runs had been generated with the infeasibility diagnosis switched off, so the first attempt told us nothing. An earlier seven-step run under SSP5-8.5 had solved, so the layers themselves were not the problem.
- The first hypothesis pointed at the biodiversity targets. The actual cause was water.

**What was found.**
- With the water group tested and dropped where unreachable, both legs solved. Only two or three river-region water-yield floors in the far north were infeasible: under a hotter climate their historical yield floor cannot be met, and no land-use lever in those regions can restore it.
- With demand held, the climate layers moved yields and water but barely moved the restored land; the targets, not the climate, set the land needed.

**What changed.**
- No `luto` change was needed. The run generator gained per-run diagnosis groups and a drop policy for such tests.

**Lesson.** When a scenario key sets several things, trace every reader and set them separately; and when a changed-climate run is infeasible, check the historical-baseline floors (such as water yield) before blaming the policy targets.

---

### 2026-08-26 — From a factorial grid to response curves around one key run

**Question.** A factorial batch of biodiversity scenarios had shown that at moderate targets almost nothing bound. How should a regional biodiversity scenario be designed so that each run answers one question about how much land a target needs?

**What was tried.**
- A first stack of scenarios (a default plus added rungs), then redesigned the same day into a response curve: species and ecological-community targets alone, 5–60 % in 2.5-point steps.
- One-step solves (base year straight to 2050) instead of the seven-step path. They are about 10x cheaper and read the end state only.
- Each curve run with and without agricultural land counting as habitat (`HCAS_CONTRIBUTION_PERCENTILE='AG_UNIFORM'` with a new `HCAS_AG_UNIFORM_CONTRIBUTION`).
- A "pivot" per family: the lowest level at which adding that family moves non-agricultural land beyond what the families below it already bought.
- The same curve at national scope (`GBF4_*_REGION_MODE='AUSTRALIA'`) against local scope.

**What went wrong or surprised us.**
- A target the base year already meets still carries a dual. A "hold" constraint can bind and price land without forcing any planting, so non-zero shadow prices alone do not mean a target is doing work.
- The GBF2 mask cut is national. Because priority areas are concentrated, a national 15 % cut covered most of one small region, the single GBF2 row bound every year, and every species row went slack. A small viewer of the mask at every cut settled the choice before any run.
- Comparing a national target's restoration inside the study regions against a local target was misleading. A national target restores wherever it is cheapest, so each scope has to be read over its own area.
- Stacking all families added little beyond the species targets alone, so the stacking question was dropped.

**What was found.**
- Whether agricultural land counts as habitat changes the land a target needs by an order of magnitude. It is a first-order modelling choice, not a detail.
- Below some level the response curves are flat; above it they turn up sharply. A 2.5-point step is needed only near the turn.

**What changed.**
- Per-region target levels (`'SPECIFIED'` mode with `*_SEL_REGION_TARGETS`), and an automatic drop of any (region, item) below `*_MIN_AREA_HA` (100 ha) replacing hand-written exclusion lists.

**Lesson.** Design scenario batches as one-variable response curves around a single reference, and read each target over the area it applies to.

---

### 2026-08-17 — Building historical and future FullCAM inputs for tree-planting carbon

**Question.** LUTO's planting carbon (the `tCO2_ha_*.nc` inputs) comes from FullCAM runs. How can FullCAM's input layers be assembled on the LUTO grid for the historical period and for future SSP pathways, when the default climate source has no projections?

**What was tried.**
- Matched every layer to one reference, the 2010–11 national land-use raster (GDA94, 0.01°). Layers were reprojected with bilinear resampling, pixels outside the reference removed and gaps filled from nearest neighbours, so the count of valid cells is always the same.
- Soil inputs are held constant through the simulation. Clay fraction came from the national soil grid (averaged over the top three depths and aggregated from 90 m). The initial soil carbon pools and moisture deficit were taken from a pre-assembled FullCAM file.
- Historical climate follows FullCAM's default source. The forest productivity index (FPI) was mosaicked from regional rasters.
- Future climate: projections exist only as two 30-year windows per SSP, plus a historical run that ends in 2014. A delta method was used: extend the first window's linear trend back to a projection-consistent 2014 base, take ratios (2030/2014, 2050/2014, …), and apply them to the historical layers.
- Future FPI was predicted with a random forest trained on historical climate and FPI. Future maximum above-ground biomass used the published M–FPI relation, times a lambda layer (optimised M ÷ FPI-derived M). Pan evaporation was derived from FAO-56 Penman–Monteith ET0 with a pan coefficient calibrated on history.

**What went wrong or surprised us.**
- The live FullCAM data API was slow and sometimes returned implausible soil values, so an older local release of the soil data was used. It was validated against the API at sample locations.
- Climate alone could not reproduce FPI, because FullCAM derives FPI from site factors too. The random forest needed the full set of soil attributes as static predictors.
- The lambda layer is not published and had to be derived.
- Long-term average FPI was set equal to the future FPI, so the growth multiplier stays near 1 and the default yield curve still reaches its expected maximum biomass.

**What was found.**
- Every assembled layer was checked against the FullCAM API at sample locations (scatter plots against the 1:1 line). Near-future projections are checked against recent history.

**What changed.**
- No code change in `luto/`; this documents how the carbon inputs read by `dataprep.py` / `data.py` are derived.

**Lesson.** When projections cover only a few windows, anchor a ratio (delta) method on a base year rebuilt from the projections themselves, not on observed history, so model bias cancels in the ratio.

---

### 2026-08-12 — Redesigning a growing scenario grid as a full factorial, and the settings traps that came with it

**Question.** An earlier regional grid grew wave by wave and ended with columns that did not all cross, so some questions had no clean comparison. How should the grid be laid out so that every question is a one-variable difference by construction?

**What was tried.**
- A three-factor full factorial:
  - A cumulative constraint ladder (base → + vegetation → + species → + communities → + GBF2).
  - A crossed climate factor (SSP2-4.5 against SSP5-8.5).
  - An 8-level column (target level × scope × land budget).
  Cells where a factor cannot matter (the base row carries no target) collapse, giving 74 runs.
- Plain targets (the same percentage for every group, species and community) instead of habitat-size tiers, and GBF2 halved together with the others, so a column's target level means one thing across the whole stack.
- A simulation-only run mode (`WRITE_OUTPUTS=False`). Indicators are recomputed from checkpoints, which roughly halves walltime and quarters disk use.
- Originally the second factor was the GHG constraint (off / low). It was switched to climate so that GHG became background.

**What went wrong or surprised us.**
- Every `GHG_EMISSIONS_LIMITS='off'` run died at data load. One line did `GHG_TARGETS_DICT['off'].split(...)`, and `'off'` maps to `None`. Every other use was guarded, so the setting had simply never been exercised. The fix needed a modelling decision: with no carbon pathway, the biofuel demand multipliers tied to that pathway were set to 1.0. So "GHG on against off" measures the whole policy package, not the constraint alone.
- A scenario is three settings (`SSP`, `RCP`, `SCENARIO`). `settings.py` derives the last two from `SSP` at import, but the task generator writes already-evaluated settings back as literals. Setting only `SSP` would give a run labelled SSP5-8.5 that reads SSP2-4.5 yields and demand.
- A resubmitted run kept a stale empty output directory, and the job monitor read the dead job's log. Both would have reported the old failure indefinitely.

**What was found.**
- Targets are credited with natural habitat outside the modelled area, so most of each requirement is inherited. A constraint can still carry a large dual while forcing no new conversion: it is what holds the existing restoration against profit.

**What changed.**
- `194f96cd`: guarded the GHG-off data load. The task generator asserts that the SSP / RCP / SCENARIO triple survives into the final settings. A single canary run went first before the other resubmissions.

**Lesson.** Plan the grid as a factorial before submitting, and when a factor has never been run at the current code version, send one canary run before the rest.

---

### 2026-08-05 — A constraint-ladder grid for testing regional land budgets on biodiversity plans

**Question.** How much of a regional biodiversity plan is still deliverable when all restoration (non-ag land) has to fit within a fixed share of the region, and how should the runs be laid out so each answer is a clean comparison?

**What was tried.**
- A grid. The rows stack the constraints cumulatively: a base run with only GHG and water limits, then + vegetation groups (GBF3 NVIS), + species (SNES), + communities (ECNES), + GBF2. The columns test the stack: two target levels, then land budgets (`REGIONAL_ADOPTION_CONSTRAINTS='NON_AG_CAP'`, scoped to the region) paired with each level. National-scope columns were added later.
- Submitted one wave at a time, with a conditional wave reserved in case a tight budget went infeasible.
- Predictions written down before the runs: which budgets would bind and which were likely to be infeasible.
- A rule that only one-variable differences inside the grid are valid comparisons (layer, target, budget, package). An earlier study's runs could not serve as controls, because they differed from these in three settings at once.
- A collision guard in the task generator, and a live monitor started with every submission.

**What went wrong or surprised us.**
- The land a constraint needs was predicted from an uncapped run's footprint, and that prediction was badly wrong. The uncapped vegetation-floor run placed about 2.5× the tightest budget, yet every capped run met the same hard floor within its budget. An uncapped run has no reason to save land: its footprint is the profit-optimal response, not the requirement. A cap sets an upper bound, not a target.
- The conditional wave was never needed, because every tight budget solved.
- A `Run_Archive.zip` exists even for failed runs, so completion had to be verified from the per-year outputs. One run's report write crashed on a missing variable in the no-biodiversity path, while its solve was intact.
- The grid grew wave by wave and ended with columns that did not all cross, which limited some comparisons. This motivated a full factorial redesign.

**What was found.**
- The regional cap was spent to within 1e-4 in every binding year, in the sub-region carrying the burden. The other sub-region's cap dual was zero throughout.
- Target-level labels only mean something for rows that carry that target. Rows without it should sit outside the columns.

**What changed.**
- Added `GBF4_ECNES_TARGETS_OVERRIDE` and later `GBF3_NVIS_TARGETS_OVERRIDE` (`68efe64a`), the community and vegetation counterparts of the SNES override. With an empty override, results are byte-identical.

**Lesson.** Design the scenario grid so every question is a one-variable difference, and never read an unconstrained run's land use as the land the constraint requires.

---

### 2026-07-23 — Adding biodiversity targets one at a time to read each one's pure effect

**Question.** With several biodiversity targets switched on together (species, communities, priority degraded areas), the planting footprint cannot be attributed to any one of them. How do you isolate what each target does to land use, profit and the shadow prices?

**What was tried.**
- A branching build-up from a base run with only GHG and water limits. We added species (SNES) alone, communities (ECNES) alone, both together, and then branched: add the national GBF2 target; add a regional non-ag land cap; add both. Each run differs from its parent in exactly one thing, so each delta is that element's pure contribution.
- For each step we compared the 2050 EP map and its delta, the national and regional profit (including transition costs) and the per-constraint duals.

**What went wrong or surprised us.**
- A local species target changed profit outside the region. The national loss was larger than the regional loss. The model has one national optimisation with national demand, so beef and sheep output lost in the region had to be replaced elsewhere. That reshuffle needed land-use transitions, and their upfront cost outweighed the other regions' gain in operating profit.
- Operating profit was not the main cost. Most of the profit loss came from upfront transition costs (EP establishment plus the reshuffle), not from the change in commodity prices.
- Summing `|dual × RHS|` per constraint family looked like a profit attribution, but it is not. It measures constraint pressure (the family's share of the dual objective), and only its direction and ranking are meaningful.

**What was found.**
- The model met the species targets almost entirely with Environmental Plantings. The ag-to-non-ag transition cost from grazing was the same for every non-ag option, so the choice was driven by biodiversity per hectare (EP scores about 0.7 against 0.12 for block carbon plantings). The higher-scoring options are spatially restricted.
- The source land was mostly grazing, chosen for its low foregone margin rather than its conversion cost. Cropland was kept to meet crop demand.
- Only the demand duals of spatially bound extensive livestock moved; relocatable commodities stayed flat. Sheep live export showed a yield-mix effect, because its per-cell yield is bimodal.
- A demand dual is the marginal cost of the last tonne, not `area × yield`: under hard demand, production is fixed.

**What changed.**
- Nothing in `luto/`. The design (one-element deltas, branching after the shared local-species step) was reused in later scenario grids.

**Lesson.** To explain a multi-constraint result, build it one constraint at a time from a shared parent and read every delta against its own parent.

---

### 2026-07-22 — Setting regional species targets by habitat tier, coordinate ascent and a max-min inversion

**Question.** How do you choose feasible species target levels for a region when about 80 species compete for the same land, the model takes hours per run, and raising all the targets together quickly becomes infeasible?

**What was tried.**
- We grouped species into tiers by restorable habitat inside the model (`IN_LUTO_HA`), from under 100 ha to over 100k ha.
- An offline overlay predictor of the planting footprint. It ranks cells by Σ min(eligible habitat × EP contribution, remaining deficit), caps each species' deficit at its eligible habitat, and is checked against a solved run.
- A monotone target ladder with all tiers raised together, then coordinate ascent: raise one tier at a time with the higher tiers switched off.
- An inversion. Fix a non-ag land budget and maximise a uniform target `z` that every species must reach, by rewriting the SNES rows of a built model outside the codebase.
- A sweep of the regional non-ag cap (`REGIONAL_ADOPTION_CONSTRAINTS='NON_AG_CAP'`).

**What went wrong or surprised us.**
- Tiny-habitat species could often not be helped at all. Their habitat sat on land that cannot take plantings (natural or excluded), so their eligible habitat was zero.
- The planting footprint was set by which large-habitat species were included, not by the exact percentage. Changing their target from 70 to 50 shed little area. The largest species "free-ride" only when the mid-sized ones are already on.
- The all-tiers-together ladder could not say which tier broke feasibility. Coordinate ascent was needed for that.
- The max-min inversion was infeasible from a late base year, because irreversible plantings already locked in exceeded the budget. It had to start from the base year. The achievable uniform target was almost insensitive to the budget: tripling the budget added only a few points.
- Full runs with `GHG_EMISSIONS_LIMITS='off'` crashed at data load (an unguarded `None.split`), so checkpoint-based scripts were used as a workaround (fixed in `luto/` later).
- Species targets and the national priority-restoration target (GBF2) overlapped about 90 % spatially. Turning one off relocates everything, so a joint solve cannot be split per constraint without a re-solve.

**What was found.**
- A feasible cap exists between the cap values that failed and those that solved. The cap binds exactly, and because GBF2 is national, a regional cap pushes GBF2 restoration out of the region rather than removing it.

**What changed.**
- Added `REGIONAL_ADOPTION_NON_AG_CAP_REGIONS` and `REGIONAL_ADOPTION_NON_AG_CAP_OVERRIDE` (scope the non-ag cap to named regions).
- Added `GBF4_SNES_CAP_MARGIN`.

**Lesson.** When targets interact through shared land, sweep one group at a time and check eligibility first: a target on land the model cannot convert is just a number.

---

### 2026-06-23 — Regional species targets and regional caps on non-agricultural land conflict only when both are on

**Question.** In a 15-run sensitivity batch for a regional scenario, several runs went infeasible in late years. If GBF4 SNES/ECNES targets were relaxed from about 50 % → 70 % to 30 % → 50 % (by 2030 → 2050), which failures would go away? That tells us which failures the biodiversity targets cause.

**What was tried.**
- Ran the same batch twice, changing only `GBF4_TARGET_SNES` and `GBF4_TARGET_ECNES`, and compared, run by run, the first infeasible year.

**What went wrong or surprised us.**
- Neither constraint was infeasible on its own. Runs with high regional species targets and no cap on non-ag adoption were optimal, and so were runs with a cap and national-scope targets. Only the combination failed, so looking at one setting at a time would have blamed neither.
- Relaxing the targets did not fix the tightest caps. With non-ag capped at 5 % or 10 % of each region, the failure only moved from 2045 to 2050.
- Two water-stress runs failed in 2020 under both target levels. That failure had nothing to do with biodiversity, and it showed up as the same "infeasible" status.

**What was found.**
- The binding interaction: regional species/community targets need non-ag land (plantings) in the same regions where the adoption cap limits it. With lower targets, the 15 % and 20 % caps became feasible, and the 5 % and 10 % caps gained one more feasible step.
- Runs that were feasible at the higher targets stayed feasible, so the high targets are achievable when land can move freely.
- A single-factor contrast between otherwise identical batches cleanly separated three failure types: joint target and cap, water stress, and none.

**What changed.**
- No code change. The finding shaped scenario design: regional biodiversity targets and regional adoption caps are chosen together, and a "social licence" cap is checked against the planting area the targets imply.

**Lesson.** When a stack of constraints fails, re-run with exactly one lever changed and compare the first infeasible year per run; failures that only move in time point to a joint conflict, not a single impossible target.

---

### 2026-06-12 — Reproducing an older run's settings after the settings themselves had changed

**Question.** A follow-up batch for a regional scenario had to start from the same base settings as a run made about five weeks earlier. In that time several settings had been renamed, restructured or removed, and new ones added. How could we define a "same as before" baseline honestly?

**What was tried.**
- Compared the old run's saved settings with the current `luto/settings.py`, and sorted every difference into one of four groups.
- Matched exactly through current defaults. Some defaults had already been changed back to the old values, for example `IMPORT_TREND`, `DYNAMIC_PRICE`, `CARBON_EFFECTS_WINDOW` and the biodiversity contribution factors.
- Matched exactly through explicit overrides in the batch's `BASE_GRID`. This covered renamed keys (`BIODIVERSITY_TARGET_GBF_2` → `GBF2_TARGET`, a renamed NVIS class value), and new features switched off because the old run predates them (a blended transition-cost option, and `DEMAND_CONSTRAINT_TYPE = 'soft'`, because the old code always used soft demand).
- Left different on purpose, and said so in the batch docstring: resolution, start year and GHG level.

**What went wrong or surprised us.**
- Some settings had no exact equivalent. The old GBF4 value `'on'` no longer existed, and the nearest current mode needs its own target dictionaries. A separate IBRA target setting had been merged into the GBF3 framework.
- Exclusion lists had grown since the old run to fix infeasibilities. Reverting them would have reproduced the old settings and also brought back the old failures, so they were kept.
- A value difference hid behind an unchanged name. `GBF3_TARGETS_DICT['high']` had changed from a flat 50 % to a ramp of 30 % in 2030 and 50 % in 2050. A key-by-key diff reports a changed value, but not that the meaning changed. This was left as an explicit open decision rather than quietly overridden.

**What was found.**
- A reproducible baseline needs a written list of deviations, not just a settings file. "Matched at best" and "deliberately different" are separate categories and should be recorded separately.

**What changed.**
- No model change. The alignment notes became the reference record for the batch.

**Lesson.** When re-creating an old run, diff settings by meaning as well as by name, and record every setting that cannot be matched and why.
