# Research log: Numerics and infeasibility

Why solves failed or stalled, false infeasibility, bounds, scaling, and how infeasibility was diagnosed.

23 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-11 | Classifying every constraint row before the solver runs, using bound arithmetic alone |
| 2026-08-27 | A regional non-agricultural cap ladder: the wrong area base, then numerical breakdown |
| 2026-08-13 | Every SSP5 run stopped at 2045 because the input demand went negative |
| 2026-08-10 | Triage of failures in a land-budget scenario grid, with one-difference probe runs |
| 2026-08-10 | Stalled solves fixed by including transition-flow rows in the infeasibility diagnosis |
| 2026-08-10 | A model "reduction" that built a different model, and the convincing IIS it produced |
| 2026-08-06 | Irreversible land use makes a biodiversity target unreachable, and Gurobi stalls instead of saying so |
| 2026-07-22 | Hours-long Gurobi crossovers in annual runs were mostly fixed by a looser optimality tolerance |
| 2026-07-21 | Tiny coefficients leaking past the coefficient floor through sliver re-expression |
| 2026-07-18 | Two different barrier failures behind "infeasible" species-target runs |
| 2026-07-09 | Finding which species targets are really infeasible, by isolation and cumulative build-up |
| 2026-06-24 | Capping destocking at the livestock-natural share left some coarse cells with no feasible allocation |
| 2026-06-23 | Three runtime failures from non-ag upper bounds on coarsened edge cells |
| 2026-06-13 | Finding infeasible species targets by adding them one at a time to a model without them |
| 2026-06-10 | A species target on nine cells that barrier could neither satisfy nor prove infeasible |
| 2026-06-06 | Retrying runs that barrier wrongly declared infeasible, from their last checkpoint |
| 2026-06-06 | Barrier NUMERIC failures traced to a units bug in a transition cost, after weeks of workarounds |
| 2026-06-05 | Near-degenerate variable bounds and how one locked renewable cell spreads through the model |
| 2026-06-05 | A lower bound above its upper bound, a relative snap rule, and a wrong root cause |
| 2026-06-04 | An irreversibility regression in non-ag upper bounds and 889 near-fixed riparian variables |
| 2026-06-03 | Barrier reports infeasible on feasible models after the non-ag lock-in fix |
| 2026-06-03 | Barrier failures traced to degenerate optimal vertices, not coefficient scaling |
| 2026-05-19 | Hard demand constraints and co-produced sheep commodities |

---

### 2026-09-11 — Classifying every constraint row before the solver runs, using bound arithmetic alone

**Question.** Every row is a linear form over columns whose bounds are already known. Can two sparse matrix-vector products classify each row as redundant, impossible or undecided before Gurobi sees the model, and name the cause in hectares, ML or tCO2e?

**What was tried.**
- A box pass: lo = A⁺·lb + A⁻·ub and hi = A⁺·ub + A⁻·lb, compared with the right-hand side within a relative margin that is never tighter than the solver's feasibility tolerance.
- A census of real models, from RES50 (about 100 k rows, 82 M nonzeros) up to RES5 with every GBF8 species (6 M rows, 5.3 B nonzeros).
- Stage 2, "implied bounds": an all-positive ≤ or = row bounds each of its columns, and an all-ones row bounds a group of columns together (a fractional-knapsack bound).
- Checks against ground truth: a dense brute force; 60 random LUTO-shaped LPs solved with HiGHS; and Gurobi maximising and minimising real rows, over the box and over the whole model.

**What went wrong or surprised us.**
- The box alone was weak. Each cell's columns were all at their own upper bound while they share one cell, and flow arcs had infinite upper bounds. Every biodiversity row straddled, with a box maximum 5–30× the target, and the GHG row could not be classified at all.
- At the 2010 base nothing biodiversity-related was redundant, because no column had a lower bound above zero.
- The first gate "failed" on the gate script, not the model: dropped row names were printed but not written to the metadata the comparison read.
- The grouped pass copied A with its columns permuted, which cost a 177 GB peak on the 5.3 B-nonzero model.

**What was found.**
- Implied bounds made every infinite end finite and cut hi/target 2–3×. Against Gurobi, the implied maximum was about 1.8–2.1× the true maximum, and the box maximum 4.3–5.6×.
- Speed: 3 s (box) to 10–18 s (implied) at RES50; 15.6 min for 5.3 B nonzeros.
- Dropping redundant rows is exact (identical objective, byte-identical x, every dropped dual 0). Gurobi presolve removes such rows anyway, so the gain is build size, not solve time.

**What changed.**
- `luto/solvers/row_bounds.py` (`4d627d7b`), run between `get_rows` and `LutoSolver`, writes `bound_report_<year>.csv` and `bound_preflight_<year>.csv`.
- New settings: `BOUND_PROP_REL_TOL`, `BOUND_PROP_DROP_FAMILIES` (opt-in, dropping by box verdict only) and `BOUND_PROP_ON_IMPOSSIBLE` (stop the year before building).

**Lesson.** Interval arithmetic on the matrix is cheap, independent of the solver and provably sound, but only once you add the bounds the rows imply; the raw column box overcounts too much to prove anything interesting.

---

### 2026-08-27 — A regional non-agricultural cap ladder: the wrong area base, then numerical breakdown

**Question.** If a region's non-agricultural land is capped below what a biodiversity target would choose, how far can the cap go before the target becomes infeasible?

**What was tried.**
- A ladder of caps in 1-point steps below the uncapped run's own non-ag share, using `REGIONAL_ADOPTION_CONSTRAINTS='NON_AG_CAP'` with per-region overrides, first on two regions together.
- After a first read, separate ladders per region and a joint ladder, re-based correctly.
- A contrast case: the same cap ladder on a run with only a national GBF2 target.

**What went wrong or surprised us.**
- The first four caps never bound. The cap is a percentage of the summed `REAL_AREA` of whole coarse cells, while the non-ag share we reported is over the LUTO fraction of each cell (median 84 %, only 57 % in one region). A cap written as "current share minus 1" was really several points above the current share.
- With the base fixed, caps that bit hard did not fail cleanly. Some returned INFEASIBLE OR UNBOUNDED from the barrier and then diverged in the dual-simplex fallback. Others sat in crossover with objectives of 1e33–1e39, or froze at a constant primal infeasibility for over an hour. Nine runs were stopped.
- In the national-target contrast, every cap down to zero stayed feasible: the national target simply moved its restoration elsewhere.

**What was found.**
- A binding cap raises the species and vegetation duals several-fold before it becomes infeasible. The point where the cap meets a local habitat floor shows up as numerical fragility, not a clean infeasibility certificate.
- Whether a cap is feasible depends on the target's scope: a local target pins land to the region, and a national one relocates it.

**What changed.**
- Caps are specified as (target share in LUTO-area terms) x (the region's LUTO fraction). The generator writes `REGIONAL_ADOPTION_NON_AG_CAP_REGIONS` to the capped region only, so one region's failure does not hide the other's result.

**Lesson.** Before building a ladder on a percentage setting, confirm the area it is a percentage of; and expect a hard-biting cap to show up as numerical trouble rather than a clean infeasible status.

---

### 2026-08-13 — Every SSP5 run stopped at 2045 because the input demand went negative

**Question.** Every SSP5-8.5 run in a scenario grid solved 2020–2040, then reported `INFEASIBLE OR UNBOUNDED` at 2045. Yet each run exited with status 0. Why?

**What was tried.**
- Rebuilt the 2045 model from a checkpoint and dumped the matrix.
- Ran `computeIIS`.
- Inspected small right-hand-side and bound values.
- Read the raw demand projections for each SSP.

**What went wrong or surprised us.**
- Two wrong turns:
  - `computeIIS` answered "Cannot compute IIS on a feasible model", which reads as "the model is feasible". That answer was itself an artefact of the dual reductions behind the ambiguous "infeasible or unbounded" status. With `DualReductions=0` the status became a definite `INFEASIBLE`, and the IIS was a single row.
  - Float32 dust in equality RHS and bounds (values of 2⁻²⁷ and 2⁻²⁶, left over from the previous year's variables) was real and plausible, but cleaning it changed nothing.
- The single row was a demand equality. In the SSP5 slice of the demand projections, one commodity's production declines linearly, crosses zero between 2040 and 2041, and stays negative for 60 years. The other SSPs and commodities are clean. With demand bounds of [1, 1], the model was asked to make about 105k non-negative variables with all-positive coefficients sum to a negative number. Presolve rejected it in 0 iterations.
- The failure came from the socio-economic demand slice (`SCENARIO`), not from the climate (`RCP`).
- A run that stops at a failed year still saves and exits 0. Neither the archive's existence nor the exit status proves success; count the optimal solves against the simulation years.
- The diagnose-and-drop flow correctly refused to relax demand and reported the conflict instead.

**What was found.**
- With demand clamped at zero, the same 2045 model solved to optimal.

**What changed.**
- `6d581e8c`: negative demand is clamped at zero, with a warning naming the commodity and years. It is clamped in two places: in `Data.__init__`, and again where the limits are built, because a resumed run reloads the pickled `Data` and never runs `__init__`. The clamp changes what the SSP5 arm means (zero production of that commodity from 2045), which has to be stated wherever it is used. The proper fix belongs upstream in the demand data.

**Lesson.** When barrier or presolve says "infeasible or unbounded", re-solve with `DualReductions=0` before trusting the IIS. And make sure a data fix applies on the code path that resumed runs actually take.

---

### 2026-08-10 — Triage of failures in a land-budget scenario grid, with one-difference probe runs

**Question.** A regional run with a 15 % non-ag cap had failed earlier, while 20 % solved. In the new grid, rows with community targets (ECNES) broke at 2025 even without a cap. Real land-budget limits, or artefacts?

**What was tried.**
- Probe P1: replicate the earlier failed 15 % run with θ (the land-use fold threshold) as the only change, from 1.0 to 0.01. The hypothesis: folding lowers the biodiversity baseline, which inflates percentage targets, and it shrinks the set of feasible transitions.
- Probe P2: θ = 0.0, which switches folding off completely. The hypothesis: folded-sliver re-expressions fall below the coefficient floor and leave a small species row as `0 ≥ RHS`.
- Checked the ECNES tier. A community lifted to a 95 % target against an attainable level of 96 %, and ECNES had no cap margin (SNES does).
- Read the Gurobi coefficient statistics for signs of a badly scaled row.

**What went wrong or surprised us.**
- P1 solved every year, so the earlier 15 % "infeasibility" was a folding artefact. That earlier failure had also been declared after a single solver attempt; the retry ladder never ran.
- P2 was negative. At θ = 0 the barrier reported numerical trouble instead of infeasible, and simplex then stalled for 17 h in the same way. The folding mechanism is real, but it did not cause this failure.
- The ECNES margin suspect was partly right (one community is structurally unreachable and was screened out every year) but it was not the stall cause either.
- The actual cause was not on the risk list. The pre-solve infeasibility diagnosis left out the transition-flow rows, so targets that could not be reached by moving land were certified feasible. The barrier then died in Gurobi's internal simplex fallback, sometimes for days.
- The non-ag cap row was the one row never rescaled: coefficients of about 2,500 ha per cell against a right-hand side up to 5e5, in an otherwise normalised matrix. It was real but not fatal, and it was not fixed mid-grid, to keep runs comparable.

**What was found.**
- After adding the flow rows to the diagnosis scope, every blocked year solved by ordinary barrier. Each capped cell finished with an explicit list of the targets it dropped, rather than a silent relaxation.

**What changed.**
- `INFEASIBILITY_DIAGNOSIS_GROUPS` gained `flow_in` / `flow_out` (`4508f9ca`). That diagnose-and-drop flow was itself removed later in favour of pre-solve bound propagation (`solvers/row_bounds.py`).

**Lesson.** Test each suspected cause with a replication that changes only that one setting. A cause that does not reproduce is ruled out, even when its mechanism is real.

---

### 2026-08-10 — Stalled solves fixed by including transition-flow rows in the infeasibility diagnosis

**Question.** Five runs of a multi-scenario batch with capped non-agricultural land and tightened species or community targets kept stalling in late years. Each attempt spent 5–24 hours in Gurobi's internal simplex fallback without finishing. Why did the pre-solve diagnosis, which was meant to find and drop unreachable biodiversity rows, find nothing?

**What was tried.**
- The pre-solve `feasibility_spectrum` probe had been scoped to the biodiversity rows plus the land cap. We widened `INFEASIBILITY_DIAGNOSIS_GROUPS` to include the transition-flow rows (`flow_in` / `flow_out`).
- A ground-truth feasibility check on a saved MPS file of one stalled year, using the widened scope.
- We applied the settings change to each run and resubmitted from its checkpoint.

**What went wrong or surprised us.**
- The old probe certified the rows as feasible, and it was right for the model it was shown: without the flow rows the targets are reachable. They are unreachable only once you account for how land is allowed to move (which transitions are allowed, and whether a source land use is available).
- Probing the full model (every row family) returned NUMERIC, which pushed us toward an unsound "reduction" (see the next entry). The real issue was scope. Biodiversity + cap + flow, without GHG, water, demand and adoption rows, was cleanly decidable: INFEASIBLE in 74 s on a 4.6 M-row model.
- One run had a national GBF2 row whose dual reached about -1.5e11, around 500 times the largest species dual. With that row in scope, `computeIIS` took up to 27 minutes per round. We took it out of the probe scope but kept it as a hard constraint in the model. The risk we accepted is that a real GBF2 conflict would now show up only as a solve failure.
- One barrier solve jumped from near convergence to an objective of -3.1e11 in a single iteration, then recovered over about 190 iterations. With `BarHomogeneous=1`, a bad Newton step loses centrality but not interiority. That is different from the stall class, where barrier is abandoned for simplex.
- The `record_dropped()` CSVs were silently corrupted across code versions: the header comes from whichever version creates the file, and appends in a different column order are never checked against it.

**What was found.**
- The widened scope named one to three flow-dependent rows per run in 3–5 minutes. After those rows were dropped, every stalled year solved with ordinary barrier in 448–812 s.
- Some species targets recurred as flow-dependent conflicts across runs.

**What changed.**
- The flow rows were added to the diagnosis scope. The corrupted CSVs were repaired by using each row's field count to identify its schema. The appending code was not fixed at the time.

**Lesson.** A feasibility probe that leaves out the rows governing how land moves can certify a target that the full model cannot reach. Choose the probe scope so that it is small enough to decide but still contains the conflict.

---

### 2026-08-10 — A model "reduction" that built a different model, and the convincing IIS it produced

**Question.** The full model for one stalled year returned NUMERIC when asked whether it was feasible. Could removing zero-RHS node-balance rows, and pinning their variables to zero, make it small enough to decide?

**What was tried.**
- A diagnostic script removed every zero-RHS equality whose name started with the node-balance prefix and set the upper bound of every variable in those rows to 0.
- The argument behind it: if `sum(a_i x_i) = 0` with every `a_i > 0` and `x_i >= 0`, then every `x_i` must be 0.
- The reduced model was solved, its IIS was computed, and three further analyses were built on that IIS.

**What went wrong or surprised us.**
- The script picked rows by name and pinned variables without checking signs. 96 % of the selected rows had mixed signs, of the form `X = sum of inflows`, where all-zeros is only one of many solutions. The script forced 4.2 M variables to zero that the model never forced.
- The script printed "no var had LB>0 -- reduction is exact". That check could not fail for the relevant reason, so it read as reassurance while testing nothing.
- The artefact looked very specific: an IIS of 34 rows naming one species, five cells and a chain of land-management links. That precision made it more convincing, not less.
- The written argument was correct, but it described a different, sign-checking function (`tools.reduce_forced_zero_rows`). It was never re-derived against the script that actually ran.

**What was found.**
- The correct sign-checking reduction removes 59,902 rows and pins 135,134 variables. The name-prefix version removed 1,393,366 rows and pinned 4,369,481. Running both side by side made the 20x gap obvious.
- A maximisation formulation (drop constraint C, maximise its left-hand side, compare with its RHS) solved the full, unreduced model in 107 s and 26 barrier iterations. It also reports by how much the target is missed.
- The next entry shows the real cause of NUMERIC was the probe scope, so no reduction was needed.

**What changed.**
- The script was discarded. `tools.reduce_forced_zero_rows` was confirmed correct (and off by default). Maximisation became the preferred probe for reachability questions.

**Lesson.** An IIS describes only the model it was handed; check a reduction on the model itself, for example by comparing it with an independent implementation, before believing anything computed from it.

---

### 2026-08-06 — Irreversible land use makes a biodiversity target unreachable, and Gurobi stalls instead of saying so

**Question.** In one run, a whole simulation year failed. Barrier returned `INF_OR_UNBD`. The fallback dual simplex then ran 2.28 M iterations over 5 hours, with the objective heading to -4.7e32, and never terminated. Was this a numerical problem?

**What was tried.**
- We traced the failing GBF4 ECNES row by hand. It targets an ecological community that occupies a single cell, and the trace used the saved 2020 state.
- We re-ran the failing configuration with no sliver folding (θ = 0).
- We built a pre-solve screen that computes each cell's highest reachable biodiversity contribution.

**What went wrong or surprised us.**
- The cause was path dependence, not numerics. In 2020 the optimiser met a low target with the cheapest adequate option: Environmental Plantings (contribution 0.70) on 60 % of the cell. Environmental Plantings is irreversible (8 of 9 non-ag land uses are), so from 2025 the rising target (0.798) needed a higher-contribution option. The best reachable was 0.736. Riparian planting would have worked, but `RP_PROPORTION` was 0 in that cell.
- The row missed by only 0.2 %. Marginal infeasibility is the hardest case to certify: the dual ray (objective -4.7e32) was effectively the proof, but poor conditioning prevented termination.
- `INF_OR_UNBD` needs `DualReductions=0` to become a definite answer, and only `BarHomogeneous=1` is designed to certify infeasibility. Our retry ladder used neither.
- Setting θ to 0 changed the error message but not the stall.
- The first version of the screen let the single best option cover the whole free share. One cell with a 0.12 sliver of natural land (contribution 1.0) got that credit everywhere, so nothing was ever flagged. Using `max` instead of a sum would have made the opposite mistake and dropped rows that are satisfiable. Each mistake cost a 24-hour run to find.

**What was found.**
- A per-cell ceiling works: the locked contribution, plus a greedy best-first fill of the free share, with each option capped by its own bound headroom. Because it reuses the solver's own bound matrices, it inherits no-go zones, transition reachability and lock-in. Every contribution is at most 1, so "ceiling < target" is a sound proof.
- Ag-management values are increments and can be negative, so they are added to their host land use's contribution instead of treated as separate options.

**What changed.**
- `LutoSolver._max_reachable_contr_r()` and `_bio_row_admitted()` were added, gated by `DROP_UNREACHABLE_BIO_CONSTRAINTS`. Each dropped row is written to `unreachable_bio_constraints_<yr>.csv` before the solve. The failing year then solved on the first attempt.

**Lesson.** A target that rises over the years can be made permanently unreachable by an earlier year choosing a cheaper irreversible option; a bound built from the model's structure can prove this in milliseconds, where the solver may stall for hours.

---

### 2026-07-22 — Hours-long Gurobi crossovers in annual runs were mostly fixed by a looser optimality tolerance

**Question.** An annual national run (40 solves, about 11.7 M rows × 16.6 M columns) spent 27.6 h in Gurobi crossover against about 0.5 h of barrier per year, with single years taking 4.6 h and 10 h. A 5-yearly run of the same model size never did this. Which solver lever fixes it without giving up the vertex solution that shadow prices need?

**What was tried.**
- Reproduced one bad year exactly. We used the run's own archived code, settings and inputs, rebuilt year Y from the stored history (base year Y−1) without re-solving earlier years, and matched the original model size to the column.
- Planned three variants: as run (`OptimalityTol` 1e-4), a relaxed tolerance (1e-2, crossover on), and crossover off.
- Once the relaxed variant clearly won, re-ran the whole annual trajectory with it, recording memory per second.
- Compared old and new decision variables cell by cell, and summed them per land use.

**What went wrong or surprised us.**
- We had assumed the tighter tolerance was secondary and that the cause was per-year degeneracy. The tolerance turned out to be the main lever.
- It did not fix everything. Four years (2019, 2021, 2023, 2025) still had 0.8–1.3 h crossovers at 1e-2, about 3.8 h of the remaining 4.2 h. Those are true degeneracy cases and need a different lever (crossover basis, barrier convergence tolerance or presolve level), which was not tested.
- The run's reputation for a 258 GB peak had nothing to do with solving. Every sample above 150 GB came from the report-writing phase. Solving peaked at about 100 GB with either tolerance.
- Tooling: on Windows, open log files showed a length of 0 although they were being written, and the harness needed a timestamp file the production path normally writes.

**What was found.**
- The reproduced year went from 1,706 s barrier + 4,296 s crossover to 1,112 s + 31 s, with the same objective (3.6086e3).
- Over 15 annual solves: 29.4 h to 8.6 h in total (3.4× faster), and crossover 24.0 h to 4.2 h. In one year crossover dropped from 16,629 s to 24 s.
- The solutions are economically the same. The mean per-cell difference was about 1e-5, with no drift across 15 myopic years, and ag totals within 5e-6. The only differences were isolated degenerate cell swaps and a reshuffle of nearly indifferent management options (≤1 % typical).

**What changed.**
- No code change. The run had used `OPTIMALITY_TOLERANCE` = 1e-4. The model's setting is 1e-2 with crossover on (needed for vertex duals), and this study is the evidence that 1e-2 is safe for annual runs.

**Lesson.** Before tuning crossover itself, rebuild one pathological year from the run's own archive and try the optimality tolerance; then confirm on the full trajectory that the solutions differ only by degeneracy.

---

### 2026-07-21 — Tiny coefficients leaking past the coefficient floor through sliver re-expression

**Question.** A run with regional species targets failed in barrier, and the Gurobi log showed a matrix range of [1e-08, 2e+03] (a ratio of about 2e11). Every term was supposed to be filtered at `SOLVER_COEFF_MIN` (1e-4), so where did a 1e-8 coefficient come from?

**What was tried.**
- We wrote down the accounting design explicitly. A folded cell is a fixed-composition bundle: one solver variable for the dominant land use, with every true land use a constant ratio of it (`X_acct[lu] = frac_lu * X_ag[dominant]`). This works only because the model is linear, and it keeps the input coefficient matrices pure per land use (the composition lives on the variable side only, so the fractions are never applied twice).
- We instrumented the build to list the smallest matrix coefficients and trace them back to their rows and variables.
- We tried a coarser water-region definition.

**What went wrong or surprised us.**
- The smallest 40 coefficients were all in water-yield rows, on the "Unallocated - natural land" variable, whose net water yield is close to zero.
- `_qsum` floors the raw coefficient when a term is built. For a folded cell, the accounting expression then multiplies that coefficient by a sliver fraction (about 1/RESFACTOR², for example 1/24). A kept coefficient of 1.9e-3 became a product of -7.8e-5 on the dominant's variable. The floor checked the multiplier, but the tiny value only appeared in the product. In one water region, 65 direct sub-floor coefficients were dropped correctly, while 2,106 sub-floor products slipped through.
- Changing the water-region definition only moved the minimum from 1e-8 to 4e-8. Region granularity was not the lever.
- The biodiversity target rows were not involved: they are rescaled per constraint.

**What was found.**
- The only place that sees the finished coefficients is the assembled model, so any robust floor has to run there.

**What changed.**
- A post-`formulate()` sweep sets matrix coefficients (and objective coefficients) with `|coeff| < SOLVER_COEFF_MIN` to zero, gated by `FLOOR_ASSEMBLED_MATRIX`. This collapses the range floor from 1e-8 to 1e-4. `_qsum` is kept as the first filter, so millions of negligible terms are never built.
- (Later, the fold itself was removed; see the 2026-09-08 entry.)

**Lesson.** A threshold applied to inputs does not bound the products formed downstream; to enforce a magnitude floor, check the assembled coefficients.

---

### 2026-07-18 — Two different barrier failures behind "infeasible" species-target runs

**Question.** Runs with tiered regional species targets kept failing with "Numerical trouble" or "Infeasible". Was one species to blame, for example because its habitat overlapped almost exactly with another's?

**What was tried.**
- We audited which runs of a nested (cumulative) species build-up failed, and read each failing run's Gurobi coefficient statistics.
- A collinearity test: cosine similarity between every pair of species' per-cell habitat vectors.
- For the most similar pair, we measured the angle, the orthogonal fraction and a 2-row condition number.
- We re-solved a failing year from its checkpoint with exactly the same solver settings.
- We re-ran with `NumericFocus=3`, and with coarser water regions.
- We dumped the assembled matrix (`getA()`) and traced the smallest coefficients to their rows.

**What went wrong or surprised us.**
- Two failure modes looked alike in the logs but had different causes:
  - Nested-ladder runs with a healthy matrix range `[1e-4, 2e3]`: the same model and the same configuration returned OPTIMAL on re-solve. The original "infeasible" was a fragile, non-deterministic barrier outcome (thread ordering), not a property of the model.
  - A tiered run with range `[1e-8, 2e3]` (ratio about 2e11): `NumericFocus=3` failed too, because better linear algebra cannot fix a matrix that spans 11 orders of magnitude.
- Collinearity was a false lead. A cluster of wide-ranging bird species had cosine similarity up to 0.98, but that pair's condition number was only about 90, with 21 % of each vector orthogonal. Those species were also present in runs that solved.
- The 1e-8 coefficients were not in any species row. All of them were in water-yield rows (see the 2026-07-21 entry on the post-build coefficient floor). Coarser water regions only improved the minimum about fourfold.
- Once the scaling was fixed, the aggressive tiered targets still failed, this time honestly: primal infeasibility stalled, on a clean matrix. The same configuration at lower targets solved with the default barrier.

**What was found.**
- Read the matrix range before choosing a remedy. A healthy range with a flaky verdict means conditioning or degeneracy (retry, `NumericFocus`). An extreme range means scaling (trace the coefficient).
- Some targets really were infeasible, but that only became visible after the scaling artefact was removed.

**What changed.**
- A per-species cap margin below `ATTAINABLE_LEVEL` (`GBF4_SNES_CAP_MARGIN`), so no target is pinned exactly at its ceiling.
- The post-build coefficient floor, which fixed the scaling mode.

**Lesson.** "Infeasible" from a barrier solve is a symptom. Classify it by the matrix range and by re-solving before blaming the data or the targets.

---

### 2026-07-09 — Finding which species targets are really infeasible, by isolation and cumulative build-up

**Question.** A regional scenario with GBF4 SNES species targets (50 % by 2030, 70 % by 2050) was infeasible. Earlier fixes had excluded species by hand, one at a time. Starting again from no exclusions, which species targets are actually impossible?

**What was tried.**
- We recorded how `data.get_SNES_targets_df` selects species and read the per-species area columns. `IN_LUTO_HA` (habitat inside the modelled area) and `ATTAINABLE_LEVEL` (the achievable ceiling) turned out to be the right feasibility metrics, not total habitat.
- We permanently excluded only the species with `IN_LUTO_HA == 0`. A species with no modelled habitat can never be met.
- We tested the small-area species on their own at a high target.
- We ran one job per species (the other species excluded), each at two target ladders, 30→50 and 50→70.
- We then built the set up cumulatively, adding three species at a time in ascending habitat order. Borderline species were capped at the easier ladder through a new per-species override, `GBF4_SNES_TARGETS_OVERRIDE`.

**What went wrong or surprised us.**
- Tiny-habitat species were not the problem. They solved comfortably even at 90 %.
- No single species was infeasible at 30→50, and only a handful failed at 50→70, all in the final 2045→2050 step.
- In the cumulative ladder, two middle runs failed at 2050 while every larger superset solved. Adding constraints can only shrink a feasible set, so these were numerical false infeasibilities. The log showed the signature: "Infeasible or unbounded" after a single barrier attempt, then a crash on reading `X`. The retry ladder never ran.

**What was found.**
- The original infeasibility was combinatorial (species competing for the same restorable cells) plus numerical fragility. No one species was structurally impossible, so the full species set was deployable.
- Non-monotonic feasibility across a nested ladder is a clean, cheap proof that a failure is numerical.

**What changed.**
- Added `GBF4_SNES_TARGETS_OVERRIDE` (per region-and-species targets on top of a uniform preset).
- Hand-written exclusion lists were later replaced by an automatic minimum-area threshold (`GBF4_SNES_MIN_AREA_HA`).

**Lesson.** Test targets one at a time and then as a nested build-up. If a subset fails while its supersets solve, the failure is numerical, not a real conflict.

---

### 2026-06-24 — Capping destocking at the livestock-natural share left some coarse cells with no feasible allocation

**Question.** After capping the upper bound of "Destocked - natural land" at the cell's livestock-natural share (you can only destock land that carries livestock on natural land), the first solve at RESFACTOR 5 failed twice: first with a Gurobi error while building a constraint, then as infeasible in presolve. Why?

**What was tried.**
- Scanned the model inputs with small numpy scripts: NaN/Inf in the ag mask and non-ag bounds, lb > ub, and cells with no variables at all.
- Compared each cell's maximum possible allocation (sum of its upper bounds) with its ag share, which the cell-usage row required to be filled exactly.
- Compared ag options before and after land-use culling to see which step removed them.

**What went wrong or surprised us.**
- The Gurobi error ("Invalid value for Model.addConstr") was not a numerical problem. For 35 cells every variable array entry was the Python integer 0, so `0 == ub` evaluated to a plain `bool` instead of a constraint object.
- A further 8 cells had variables, but their only option was destocking, whose new cap (4–16 % of the cell) was below the cell's ag share (8–36 %). The cell-usage equality could not be met, and presolve stopped after 0 iterations.
- Our first suspect, land-use culling, was innocent. All 43 cells already had zero ag options before culling ran. The transition matrix bans every move from natural-land livestock to modified land, so destocking was their only exit.

**What was found.**
- The cap was right in principle. A coarse cell can be partly livestock-natural and partly something with no legal future, and a strict per-cell equality turns that into a structural infeasibility.
- Rounding noise from earlier solves also left tiny non-zero eligible fractions that needed a floor.
- There were no lb > ub cases and no NaN/Inf. About 188 cells had an ag mask of 1.0000001 from float32 rounding, which was harmless.

**What changed.**
- The eligible destocking fraction is floored at `FEASIBILITY_TOLERANCE`.
- The cell-usage builder skips (and counts, with a warning) cells whose maximum allocation is below their ag share: 43 of 186,648 cells at RES5.

**Lesson.** When a new bound makes a model infeasible, compute each cell's maximum possible allocation before blaming the step you touched most recently; the cause may be an older rule you had not connected to it.

---

### 2026-06-23 — Three runtime failures from non-ag upper bounds on coarsened edge cells

**Question.** Running with blended transition costs at RES5 failed three times in a row, each time with a different error. All three traced back to `get_non_ag_ub_matrices`. What was going on?

**What was tried.**
- Fix 1: an `UnboundLocalError` came from an earlier refactor that had moved the irreversibility override loop before `no_go_x_rk` was initialised. We restored the original order.
- Fix 2: `GurobiError: Invalid value for Model.addConstr` came from 5 edge cells with a Destocked upper bound of 0 and no ag variables. Their cell-usage expression was the integer `0`, not a Gurobi expression. A fallback raised the eligible fraction when it was below `FEASIBILITY_TOLERANCE`.
- Fix 3: the model was then declared INFEASIBLE in presolve after 0 iterations. We replaced the narrow fallback with a general floor.

**What went wrong or surprised us.**
- The root cause was a mismatch between two coarse representations of the same cell. At RES5, `get_resfactored_lumap` assigns each coarse cell one plurality land use (by quota fill plus nearest neighbour). Some edge cells were labelled Beef on natural land in the map, while the fractional base (`AG_L_MRJ`) showed only 0.04 of unallocated natural land. The Destocked cap used the fractional livestock-natural share as its eligible fraction, which was 0 or tiny.
- Fix 2 was too narrow. It caught only cells where the eligible fraction was exactly 0. Cells with a small positive fraction (for example 0.01), still below the cell's `AG_MASK_PROPORTION_R` (for example 0.04), capped Destocked below what the cell-usage constraint required. Where Destocked was the only option, presolve found the contradiction at once.

**What was found.**
- For any cell labelled as livestock-natural, the Destocked upper bound must be at least `AG_MASK_PROPORTION_R`, the minimum the cell-usage constraint needs.

**What changed.**
- `eligible_frac_r = np.maximum(eligible_frac_r, AG_MASK_PROPORTION_R * lumap_is_lvstk_nat)` replaced the tolerance-based fallback. The Riparian Planting cap was moved to the end, so it is always applied last.

**Lesson.** A fix aimed at the exact-zero case of a bound-versus-requirement mismatch will miss the small-positive cases; state the requirement as an inequality and enforce the floor directly.

---

### 2026-06-13 — Finding infeasible species targets by adding them one at a time to a model without them

**Question.** A regional scenario ran cleanly until the 2040 → 2045 step and then went infeasible. The step carried 69 (region, species or community) GBF4 SNES/ECNES targets. Which ones could not be met?

**What was tried.**
- Loaded the 2040 checkpoint and built the 2040 → 2045 inputs with GBF4 on, so that every target and scale factor was available.
- For each target, as its own job: turned GBF4 off, built the base model (every other constraint), added only that one target row, and solved with barrier and a 15-minute limit. Jobs ran six at a time on one workstation, and the results were collected into one table.
- Recorded simple diagnostics beside each status: cells with habitat, the target, the habitat area available at full coefficient, and the coefficient range of the row.
- Re-solved the full step with the failing pairs excluded.

**What went wrong or surprised us.**
- 24 of the 69 targets had a negative remaining target: the habitat already present exceeded the target, so these rows could never bind. They made up over a third of the list we had been worrying about.
- The simple "available habitat ÷ target" ratio did not predict failure. The 6 targets that were infeasible alone, and the 7 that hit the time limit, all had 1.5–2.3× the habitat they needed on paper. Feasible targets had 1.5–6.1×, so the failing ones sat at the low end of that range but fully overlapped with feasible ones. Area counts land the step cannot actually deliver (transition rules, irreversibility, what the other constraints already claim), so it is only a first screen.
- A time limit is not a verdict. The 7 time-outs had to be treated as suspect, not as feasible.

**What was found.**
- 32 targets were feasible alone, 6 were infeasible alone, and 7 timed out. With those pairs excluded, the full step solved optimally in about 5 minutes (305 s).
- Testing each target against the base model finds every target that fails on its own. It cannot find a set of targets that are feasible one by one but infeasible together.

**What changed.**
- The failing pairs were added to the exclusion lists for the 2040–2050 steps (`4f4a9fc4`), and the per-target workflow was written up as a repository skill guide. The hand-kept lists were later replaced by the automatic `*_MIN_AREA_HA` rule, and single-row impossibility is now proven before solving by `row_bounds.py`.

**Lesson.** To find which of many targets breaks a model, add each one alone to the model without any of them and solve with a time limit; filter out targets that are already met first, and do not trust an area ratio as the verdict.

---

### 2026-06-10 — A species target on nine cells that barrier could neither satisfy nor prove infeasible

**Question.** An NRM-level biodiversity scenario returned `NUMERIC` at one late time step. Which GBF4 SNES target caused it, and was the cause structural or numerical?

**What was tried.**
- We set up a per-species debugging workflow on the HPC cluster. A launcher loads the year's checkpoint. One job per (region, species, presence) target builds the full model without GBF4, adds that single target, and solves with barrier. A collector then gathers status, tightness, coefficient ratio and solve time. (Written up in `docs/CLAUDE_SKILL/debug_species_infeasibility.md`.)
- We corrected the tightness formula to `avail / lb_rescale`, with both sides in rescaled units. The old formula mixed raw and rescaled units and was inverted.
- We tested three competing-constraint hypotheses at the cell level: water-region yield, GBF3 NVIS groups, and lack of habitat.

**What went wrong or surprised us.**
- Of 59 targets tested, one was flagged: *Pomaderris subplicata*, a plant with habitat on only 9 cells and a within-row coefficient spread of 62:1 (one cell held 27 % of the score). It was structurally feasible: maximum score 2,053 against a target of 1,580. It returned INFEASIBLE alone and NUMERIC in the full model.
- All three competing-constraint hypotheses were ruled out. Switching the free share to riparian planting changed regional water yield by only 3 ML, and the cells were at most 5 % of any NVIS group. The obstacle was diffuse: 7 of the 9 cells were already 56–96 % locked into earlier irreversible plantings, leaving thin free shares that every other constraint was also competing for.

**What was found.**
- The mechanism was a signal too small for the solver's tolerances. Meeting the target needed an economically negligible reallocation, so its dual was close to 0. That is far below what `OPTIMALITY_TOLERANCE` = 0.01 on an objective of about 1.1e4 can resolve, so barrier's complementarity condition became indistinguishable from zero. Species with hundreds of cells have much larger duals and are unaffected.

**What changed.**
- At the time, the species was added to an exclude list, after which the step solved to optimal. (Hand-written exclude lists were later replaced by the automatic `*_MIN_AREA_HA` threshold.) We proposed flagging rows with few cells, a large coefficient ratio and low tightness, and making them soft instead of hard constraints.

**Lesson.** A constraint on a handful of cells can be feasible and still break barrier, because its dual is too small for the solver's tolerances to resolve; screen for small, lumpy rows before the solve.

---

### 2026-06-06 — Retrying runs that barrier wrongly declared infeasible, from their last checkpoint

**Question.** In a six-run renewable-energy batch at RES5, several runs stopped part-way with INFEASIBLE. An IIS computation found the models feasible. How could those runs be finished without starting from 2010 again, and was the biodiversity constraint to blame?

**What was tried.**
- A classifier script that labels each run directory as finished (it has an archive), running (it is the working directory of a live job), checkpoint (it has a saved `data_<year>.lz4`) or incomplete. For checkpoint runs it writes new job parameters and resubmits. The entry script sees the checkpoint, skips `load_data()` and resumes from the saved year.
- A retry batch that unzips each failed run's archive instead of copying a fresh source tree, then overwrites `settings.py` with a patch dict. The first patch changed crossover from off to automatic, so that the barrier solution is converted to a vertex. The final patch set `RETRY_PARAMS` to a single retry with dual simplex and presolve on.
- A control batch: the first two scenarios re-run with `GBF2_TARGET = 'off'`, to see whether the biodiversity constraint caused the failure.

**What went wrong or surprised us.**
- INFEASIBLE from barrier without crossover was not proof of infeasibility. It is a known Gurobi failure mode in which barrier ends in a badly conditioned region. The IIS disagreed with the status.
- Unzipping the archive brings back the run's own frozen `luto/` and settings. A retry therefore has to overwrite `settings.py` deliberately. A fresh copy of the source would have lost the checkpoint.
- The resubmission step has to use the run's own job parameters by default. Overriding memory or CPUs on the command line is an explicit exception, not a default.

**What was found.**
- Resuming from checkpoints with a different algorithm and crossover settings is a cheap way to tell a numerical failure apart from a structural one. Later investigation traced the barrier failures to an earlier non-ag lock-in change, and they were fixed at the source.

**What changed.**
- Checkpoint-and-resubmit became the standard retry path (`redo_checkpoint.py`, `RETRY_PARAMS`), later documented as a skill for retrying task runs.

**Lesson.** Treat INFEASIBLE from barrier without crossover as a hypothesis. Confirm it with an IIS or a different algorithm before changing the scenario.

---

### 2026-06-06 — Barrier NUMERIC failures traced to a units bug in a transition cost, after weeks of workarounds

**Question.** A RES5 run kept failing with barrier `NUMERIC` (status 12). The dual blew up partway through the solve, and the dual-simplex fallback ran for more than 800 s before being killed. What was destabilising the solve?

**What was tried.**
- First theory: 2035 was a degenerate vertex, the first year where a tighter GHG target and a large jump in demand coincided. But after code changes the failure moved to 2030.
- Second theory: lock-in of irreversible land uses creates near-fixed variables. We added bound "snipping" to address it: tolerances for bounds that are too close, snapping ub to lb, floor-truncating lb, skipping tiny variables, and subtracting fixed contributions from the cell-usage RHS.
- We deleted 148 "saturated" cells whose cell-usage RHS had become numerical dust (about 6e-8).
- A solver configuration sweep (`ScaleFlag=1`, `BarHomogeneous=1`, relaxed tolerances, crossover) reached OPTIMAL.
- We decomposed the objective to find where the 1e5 coefficient outlier came from.
- An isolation matrix at the original tight tolerances, flipping one setting at a time.

**What went wrong or surprised us.**
- The snipping created a new problem. Equalities with a near-zero RHS forced whole rows of variables towards 0 while the log-barrier pushed them away. Deleting the saturated cells only delayed the blow-up (from iteration 91 to 102).
- The configuration recipe treated the symptom.
- In the isolation matrix almost every configuration converged, even with the bug re-introduced. That looked as if the matrix was simply healthy now. It was a trap: every "buggy" configuration had Gurobi auto-scaling on, which silently rescaled the bad coefficients. The faithful reproduction (bug present, scaling off) needed 357 iterations, with the primal residual jumping to about 30.

**What was found.**
- `get_env_plantings_to_ag` multiplied the sum of a per-hectare cost and a per-cell water-licence delta by `REAL_AREA`, counting area twice on the water term (about 2,500x). Reversion costs reached 1.5e6–1.16e8 AUD/ha, against a normal value of about 1.5e3.
- The model also charged a non-ag → ag cost on cells holding irreversible plantings, a transition that is impossible there.
- With both fixed, the step solved to OPTIMAL in 124 barrier iterations at the original tight tolerances. The matrix range was [1e-04, 9e+01] and the primal residual fell steadily. In production, with `Presolve=0`, one transient dual spike to -1.5e11 still happened, but the solve now recovered from it.

**What changed.**
- Two fixes: drop the second `REAL_AREA`, and zero the non-ag → ag cost on irreversible cells (`get_crisp_irreversible_nonag_cell_mask`). `solver.py` was restored to its pre-snipping state and the tolerance workarounds were reverted (`a684ec3f`).

**Lesson.** Before tuning the solver around an ill-conditioned model, find the largest coefficients and check their units; automatic scaling can hide a real bug in the test that was meant to isolate it.

---

### 2026-06-05 — Near-degenerate variable bounds and how one locked renewable cell spreads through the model

**Question.** After each solved year, irreversible shares are truncated to 6 decimal places and become next year's lower bounds. A share of 0.9999997 therefore becomes lb = 0.999999 against ub = 1.0, leaving a window 1e-6 wide (a "crack"). Were these cracks why barrier failed from 2025 onward in a run with renewables switched on?

**What was tried.**
- A systematic census of cracks, for non-ag and ag-management variables, taken from a saved checkpoint.
- We checked whether stored decision variables are raw solver output or already clamped.
- We counted how far each ag-management crack spreads through linking and cell-usage rows.
- An absolute snap rule (lb = ub when the window is below 1e-5) for non-reversible ag-management variables, followed by a barrier rebuild of the failing step.

**What went wrong or surprised us.**
- Stored ag-management shares are raw. After one barrier solve, 1,346 cells per option had an ag-management share above its host ag share by up to 9e-3, which is within the feasibility tolerance. Clamping happened only when lower bounds were derived.
- Existing non-ag cracks were fully handled, and 94–96 % of active non-ag cells finished exactly at their lower bound. But ag-management had no snap at all. Solar PV and Onshore Wind are non-reversible, and their crack counts grew over time, to 256 active wind cells by 2030 → 2035.
- Each crack spreads. `X_am ≥ lb ≈ 1` and `X_am ≤ X_ag` push the host ag variable to its upper bound. The cell-usage equality then pushes every other variable in the cell to 0. 106 direct cracks became 1,518 near-degenerate variables, touching 29 global constraints about 44,000 times.
- After the snap fix, barrier still failed. The dual jumped from -1.9e16 to -4.6e24 at iteration 21.

**What was found.**
- We concluded that the optimum sat at a degenerate vertex (GHG and demand rows binding together), which barrier handles badly and dual simplex handles well. We listed `BarHomogeneous`, objective noise and RHS relaxation as ways to help. This diagnosis was later superseded: the real destabiliser was an inflated transition cost (see the 2026-06-06 entry).
- The spreading of locked shares through linking and cell-usage rows was a real mechanism worth knowing, whatever the root cause.

**What changed.**
- A crack snap at `10**(1 - ROUND_DECIMALS)` for non-reversible ag-management variables, and the non-ag snap switched to the same absolute form. All of this was removed later with the rest of the snipping.

**Lesson.** A bound on one variable reaches others through equality rows, so count the full footprint of a near-degenerate bound, not just the variables it is applied to.

---

### 2026-06-05 — A lower bound above its upper bound, a relative snap rule, and a wrong root cause

**Question.** While chasing barrier `NUMERIC` failures on a 2020 → 2025 step rebuilt from a later checkpoint, we asked three things. Was any variable given lb > ub? Would a relative snap threshold fix barrier? Were the lock-in lower bounds of irreversible non-ag land the root cause?

**What was tried.**
- A lb/ub validity check on every non-ag and ag-management variable.
- Snap rules: an lb > ub guard, plus a relative rule that sets lb = ub when (ub − lb)/lb < 1 %, replacing an absolute threshold of 1e-5.
- A three-way controlled experiment: the current lock-in bounds, the older eviction logic, and all lock-in bounds removed.

**What went wrong or surprised us.**
- One Riparian Planting cell had lb > ub. With `FEASIBILITY_TOLERANCE` at 0.01, Gurobi could return a planting share up to 0.002 above `RP_PROPORTION`. That value became next year's lower bound, above the upper bound. A cap that used to prevent this had been removed in an earlier change.
- A further 30 cells had lower bounds within 0.1–0.9 % of their upper bound, which the absolute rule missed.
- The relative snap fixed those, but barrier still failed in the same way: the dual went from 4e7 to -2.5e39 by iteration 42.
- Only removing every lock-in lower bound gave OPTIMAL (213 iterations). The original run had solved this step as its first step, with no lock-in yet. So the rebuilt problem was harder than the original.

**What was found.**
- We concluded that lock-in was a structural cause: thousands of variables whose optimal values sit at their lower bounds make barrier's normal equations near-singular. We proposed dual simplex or presolve for rebuilt runs.
- This conclusion was wrong. The next day the real cause turned out to be an inflated non-ag → ag transition cost (see the 2026-06-06 entry). With that fixed, barrier solved with the lock-in bounds intact and no snapping.

**What changed.**
- The lb > ub guard and the relative snap were added to `_setup_non_ag_vars` and `_setup_ag_management_variables`. They were later removed along with all other snipping.

**Lesson.** A controlled experiment that removes a whole class of constraints shows that those constraints make the problem harder, not that they are the defect; keep looking for what makes them hard.

---

### 2026-06-04 — An irreversibility regression in non-ag upper bounds and 889 near-fixed riparian variables

**Question.** Non-ag land uses are irreversible, so their area should never decrease. After a recent bound refactor, some runs showed about 22 ha of non-ag land disappearing for one period and reappearing in the next. Separately, barrier kept failing from 2030 onwards. Were the two related?

**What was tried.**
- We compared runs with and without the refactor, checking non-ag area for decreases.
- We restored the removed override (`existing_dvars_rk`) in the upper-bound function only.
- We simplified the ag-management lower bound to a single `min(am_dvar, ag_dvar)` clamp before truncation.
- We counted exactly which cells' upper bounds changed with and without the override.
- A thin-window collapse rule in `_setup_non_ag_vars` (lb = ub when (ub − lb)/lb < 1 %). We compared Gurobi model fingerprints and the barrier iteration at which each variant blew up.

**What went wrong or surprised us.**
- The refactor had removed the override that keeps an existing irreversible cell open when the transition matrix blocks new allocation there. A cell with a previous share of 0 then got an effective upper bound of 0 and dropped out. Identical 22 ha dips in three runs gave it away.
- The ag-management simplification did not change the model at all (same fingerprint). The violations were about 6e-8, below the truncation unit of 1e-6.
- The fix changed barrier's behaviour, but not for the better at first. 889 Riparian Planting cells went from fixed to having a window of about 1e-7 (ub = `RP_PROPORTION` in float32, lb = the truncated previous share). Barrier now blew up at iteration 53 instead of 132.
- Collapsing thin windows pushed the blow-up to iteration 92. A second singularity remained, which we attributed to renewable, GHG and GBF2 rows binding at once.

**What was found.**
- An upper-bound function has to answer "how high may this go", and for an existing irreversible allocation the answer is 1 (or its cap), not the transition-matrix gate. That gate applies only to new allocations.
- Many near-fixed variables at once each put a near-zero slack into barrier's normal equations. (The remaining failure was later traced to a transition-cost units bug; see the 2026-06-06 entry.)

**What changed.**
- `existing_dvars_rk` was restored in `get_non_ag_ub_matrices`. Functions were renamed (`get_non_ag_ub_matrices`, `get_non_ag_lb_matrices`, `non_ag_ub_rk`), the ag-management lower-bound clamp was simplified, and the thin-window collapse was added to the solver.

**Lesson.** Check irreversible quantities for monotonicity after any bound refactor; a small dip that recovers the next period points to a bound that forgot existing allocations.

---

### 2026-06-03 — Barrier reports infeasible on feasible models after the non-ag lock-in fix

**Question.** After a fix that locked irreversible non-agricultural land in place (commit `94971ea`), a batch of eight RES5 runs saw the Gurobi barrier method return INFEASIBLE (status 3) or NUMERIC (status 12) from about 2030 onward, while dual simplex always found an optimum. Why was barrier wrong?

**What was tried.**
- Read the barrier logs for the failing years.
- Ran IIS on the same model objects.
- Raised `NumericFocus` to 3.
- Considered tightening `BarConvTol` from 1e-5 to 1e-8.
- Re-examined the lock-in fix itself, then tested whether our refactor of it actually reached the problem cells.

**What went wrong or surprised us.**
- In the final iterations the dual residuals grew (2.9e2 to 1.7e4 over four iterations) instead of shrinking, and then the log said "Infeasible model".
- IIS found no infeasible subsystem, so the model was feasible.
- `NumericFocus=3` did not help, so floating-point precision was not the cause.
- Tightening `BarConvTol` would only push barrier further into the ill-conditioned region.
- The first refactor had dead code. `non_ag_lu2cells` only listed cells with UB > 0, so the locked-in cells with UB = 0, the very cells the fix was for, never got a variable. Riparian plantings were still being quietly removed.

**What was found.**
- `BarHomogeneous=1` (homogeneous self-dual embedding) tracks an extra variable, tau. On highly degenerate LPs tau can drift toward zero along a numerical artefact, and the algorithm then issues a false infeasibility certificate.
- Scaling mismatch: constraint coefficients were rescaled to about 1e3, but the non-ag lower bounds stayed as raw 0–1 shares. To meet the convergence test, about 1000 variables had to sit within about 1e-8 of their lower bounds, which makes the Newton system nearly singular. Dual simplex sits exactly on its bounds, so it does not have this problem.
- The lock-in fix had mixed two concerns. It put lower-bound logic into a function that should only compute upper bounds.

**What changed.**
- `BARHOMOGENOUS = 0` in `settings.py`.
- `get_to_non_ag_exclude_matrices` now returns only the transition-matrix UB. `get_lower_bound_non_agricultural_matrices` returns only the lock-in LB. The solver sets `x_ub = max(ub, lb)`, and `non_ag_lu2cells` uses `max(non_ag_x_rk, non_ag_lb_rk)` so that locked cells get a variable.
- We made no change for the lb scaling issue. Dual simplex remains the fallback.

**Lesson.** If barrier says infeasible and IIS finds nothing, suspect the algorithm path (homogeneous barrier, degeneracy, bound scaling) before the model, and check that a bound fix actually reaches the variables it is meant for.

---

### 2026-06-03 — Barrier failures traced to degenerate optimal vertices, not coefficient scaling

**Question.** Two batches kept failing under barrier (Method=2), and dual simplex (Method=1) could rescue many of the same years. One batch had per-region threatened-species targets and the other had renewable-energy targets. Was there a common cause?

**What was tried.**
- Compared barrier logs across both batches.
- Checked whether better row scaling could help. Per-row, per-region geometric-mean rescaling was already in place.
- In the species batch, removed one species at a time whose habitat inside a region barely covered its target, then re-ran.
- Added dual simplex as a third fallback after barrier and `NumericFocus=3`.
- In the renewable batch, tracked which years barrier failed and simplex rescued.

**What went wrong or surprised us.**
- Primal values diverged to about 1e33, and some runs sat for hours without progress. Several runs got stuck for 7–20 hours even under dual simplex.
- Rescaling could not help. The problem was the shape of the feasible region near the optimum, not the size of the coefficients.
- Removing one near-infeasible species (a tortoise with very little habitat inside one region) moved the failure of every affected run forward by exactly one 5-year step. Another species then took its place as the binding degenerate row.
- A run with national (not per-region) species targets completed every time.

**What was found.**
- At a degenerate vertex many constraints are nearly binding at once, so their slacks go to zero and barrier's KKT system becomes singular. Dual simplex uses anti-degeneracy pivoting and is not affected.
- Species runs: the degeneracy is static. It comes from data where a species' habitat within a region is about the same size as its target.
- Renewable runs: the degeneracy is dynamic. Irreversible installations take the best cells early, later targets rise, and by 2030–2035 the target row, the lock-in bounds and the adoption limits all bind together.
- Dual simplex rescued 4 of 6 renewable runs through to 2050. Species removal and the simplex fallback helped independently of each other.

**What changed.**
- Dual simplex was kept as the standard fallback after barrier.
- Next steps planned: a per-species maximisation check to find targets that cannot be reached (later written up as the species-infeasibility skill), soft penalties for targets that are close to infeasible, and possibly smoothing the adoption rate.

**Lesson.** When barrier fails but simplex succeeds, look for many constraints binding together at the optimum. Row scaling will not fix it, but removing or softening the near-infeasible rows will.

---

### 2026-05-19 — Hard demand constraints and co-produced sheep commodities

**Question.** With the default `DEMAND_CONSTRAINT_TYPE = 'soft'`, the objective adds penalties for missing demand on top of profit, which could distort land-use choices in ways that are hard to see. Would hard bounds on each commodity (`DEMAND_BOUNDS = [lb, ub]`) give a cleaner, purely profit-driven model?

**What was tried.**
- Set every commodity to exact demand, `[1.0, 1.0]`, and read the IIS when the model became infeasible.
- Worked out how much sheep meat is over-produced over time from a soft-demand run, and set sheep bounds from it.
- Changed the hard path so that `lb == ub` gives one equality row instead of a `>=` / `<=` pair.
- Compared hard and soft runs at RES5, 2010–2050, for solve time, iterations and key indicators.

**What went wrong or surprised us.**
- Exact bounds were infeasible from 2040. The IIS had exactly three rows: sheep live-export upper bound, sheep meat upper bound and sheep wool lower bound.
- Sheep is one land use that produces meat, wool and live exports in fixed ratios. The biological meat-to-wool ratio (about 1.86) moves further from the demand ratio (1.75 falling to 1.60) over time, so meeting wool demand forces extra meat: about 1.18 times demand in 2020, rising to 2.23 times in 2050.
- The equality rows sped barrier up 1.5–1.8 times on the years that solved, but then 2050 was infeasible with sheep meat at `[1.0, 1.0]`. The earlier inequality pair had hidden this behind a sliver of slack left by presolve. The failed year also crashed the writer.

**What was found.**
- Only sheep meat cannot be met on its own. Wool fixes the total sheep area, and live exports can be tuned by mixing cells (their distribution is bimodal), which leaves meat as the residual.
- For the years that solved, hard and soft runs agreed within 1 % on profit, GHG, biodiversity and water. Soft total barrier time was 2.26 times hard.

**What changed.**
- Equality rows for commodities with `lb == ub`.
- Recommended sheep bounds: meat `[0.90, 2.34]` (the maximum overshoot plus 5 %), live exports `[0.90, 1.10]`, wool `[1.0, 1.0]`. Otherwise stay with `'soft'`.

**Lesson.** Before making demand targets hard, check which outputs are jointly produced. A commodity that is a by-product of another cannot be pinned exactly, and switching to equality rows can expose an infeasibility that an inequality pair was hiding.
