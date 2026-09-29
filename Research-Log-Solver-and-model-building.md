# Research log: Solver and model building

How the optimisation model is formulated and built: the array path, the column and row tables, gates.

15 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-30 | Three engines on one step: a GPU barrier that is three times faster, until the species targets arrive |
| 2026-09-22 | Constraints as a matrix plus a row table, and every reader as a query on that table |
| 2026-09-22 | A full-trajectory profile after the row-table work: faster build, but the memory peak moved |
| 2026-09-17 | A readability pass on the model builder: one mask per block, and a pair of handles for every subset |
| 2026-09-15 | What Gurobi's presolve throws away, and the same model file on a second engine |
| 2026-09-11 | Keeping constraint families as plain sections instead of shared abstractions |
| 2026-09-08 | Turning seven column blocks into one long table without changing a single coefficient |
| 2026-09-08 | A census and three gates before deleting the transition fold |
| 2026-09-03 | Variables, transition flows and the objective moved to the array path |
| 2026-09-02 | Moving constraint families to array-built rows, one family at a time, with bitwise gates |
| 2026-08-10 | Why we decided to build the Gurobi model as one sparse matrix, and which numerical fears did not hold up |
| 2026-07-31 | Decomposing the objective gap between the crisp and transition-flow models |
| 2026-07-30 | The coarse-resolution land-use map over-labelled every land use through its gap fill |
| 2026-07-10 | Choosing how to correct policy accounting for folded land-use fractions |
| 2026-07-02 | Three formulations before the flow-based transition model held: infeasible, unbounded, then min-cost flow |

---

### 2026-09-30 — Three engines on one step: a GPU barrier that is three times faster, until the species targets arrive

**Question.** LUTO solves every year with Gurobi's CPU barrier followed by crossover. Would another engine be faster on the same model: IBM CPLEX on the CPU, NVIDIA cuOpt's barrier on a GPU, or Gurobi's own GPU method (PDHG)? And does the answer change as biodiversity targets are added?

**What was tried.**
- One RESFACTOR 5 step, 2010 to 2050, built by LUTO and solved by each engine at LUTO's tolerances (feasibility 1e-6, optimality 1e-2, barrier convergence 1e-5) on 32 CPU threads and an NVIDIA L40S (46 GB).
- Five target sets: the defaults (demand, GHG, GBF2, water); then GBF3 and GBF4; then 20 GBF8 species; then renewables; then 100 GBF8 species.
- cuOpt fed from the saved model file and, separately, straight from LUTO's arrays (the active rows of `A`, the row table's right-hand sides and senses, the column bounds and the objective), with its solution read back through LUTO's own `post_solve`.
- Two hybrids: cuOpt's barrier point handed to Gurobi as a start, so that only Gurobi's crossover would run.

**What went wrong or surprised us.**
- Gurobi's GPU method (PDHG) never converged on any model in 30 minutes, although it kept the GPU at 100 %.
- cuOpt's own crossover was projected to take about a day; Gurobi's takes minutes.
- cuOpt's row duals are wrong when its presolve is on (signs flipped, or lost for rows it turns into bounds). With the presolve off the duals are right, but its barrier stalls on LUTO's model. This blocked both hybrids, and would give wrong shadow prices.
- A start set on a Gurobi model with pending changes is silently ignored; `update()` must come first.
- Adding biodiversity targets made Gurobi *faster*. Binding GBF3 and GBF4 targets break the ties in a very degenerate optimum, and crossover fell from 204 s to 25 s. 20 GBF8 species cut the barrier from 167 to 105 iterations, for reasons not yet pinned down.
- Turning renewables on crashed the row builder: xarray stores `None` as NaN in an object array, so a "no state" cell slipped through as a float.

**What was found.**

| Targets | Gurobi CPU | CPLEX CPU | cuOpt GPU barrier |
|---|---|---|---|
| Defaults | 768 s | 704 s | 215 s |
| + GBF3 and GBF4 | 592 s | 886 s | 221 s |
| + 20 GBF8 species | 491 s | 932 s | fails |
| + 100 GBF8 species and renewables | numerical trouble | not run | does not fit the GPU |

- Without GBF8, cuOpt's barrier is 2.7 to 3.6 times faster than Gurobi and needs about 14 GB of GPU memory. Its point is feasible to about 1e-6 and within 0.03 % of the optimum. The land-use map matched Gurobi's in 99.4 % of cells, but about 133 thousand cell shares were left below 1 %, against 51 with Gurobi, because no crossover tidies the solution to a vertex.
- Only cuOpt's barrier point is usable without crossover: Gurobi's and CPLEX's barrier end points still violate rows by 0.01 to 0.3.
- Every GBF8 species adds about 1.4 M nonzeros in dense rows, and with any GBF8 rows every cuOpt linear system failed (numerical error, no convergence, or out of memory).
- Handing the model to cuOpt from LUTO's arrays took 0.5 s, against 28 s to build it in Gurobi.
- CPLEX was 8 % faster than Gurobi without biodiversity targets, and 1.5 to 1.9 times slower with them.

**What changed.**
- No engine setting yet. The array build proved to plug into a second engine with no change to `col_builder`, `row_builder` or `post_solve`. The renewable row builder now keeps only state names that are strings.

**Lesson.** A faster engine is only faster on the models it can solve: benchmark it across the target sets a study will actually use, and check the parts of its answer LUTO reads besides the objective (shares, duals), not the solve time alone.

---

### 2026-09-22 — Constraints as a matrix plus a row table, and every reader as a query on that table

**Question.** Each constraint family returned its rows in its own shape, and each reader (shadow prices, bound report, post-solve) had its own lookup code. Could every family return one pair, (sparse block of `A`, row table), stacked into one matrix and one table, so that readers just filter the table?

**What was tried.**
- `row_table.make_part` for every family, stacked with `sparse.vstack` and `xr.concat` onto an empty `ROW_SCHEMA` template.
- Shadow prices as one batched `getAttr('Pi')`, written onto the table and read off it, replacing ten per-family reader functions.
- Row labels (region, target, commodity) stored as strings, and the family as a string column filtered by mask, instead of integer codes and slice ranges.

**What went wrong or surprised us.**
- `xr.concat` fills missing variables with NaN by default, which silently turns int32 and bool fields into float64. A per-field `fill_value` plus the zero-row schema first in the list kept every dtype.
- A dropped row's price came out as `-0.0` wherever its right-hand side was negative (`0.0 * 1e6 * rhs`), and the CSV printed it. It is now set to 0.0 explicitly.
- One gate "failed" against stale references: a reference built from a dirty checkout and a solution archived before the last commit. Rebuilt from a clean worktree, it passed.
- A change moving the GHG total to after the solve was pushed on a build gate alone. The build gate never runs that code, and two defects surfaced in the first stored year (a non-contracting `einsum`, and a loop over disabled ag-management options). Both were fixed the same afternoon.

**What was found.**
- The model was identical by name on every configuration, and the shadow-price CSV was byte-identical.
- String labels cost about 35 bytes per row (0.25 GB at RESFACTOR 5, about 6 GB at RESFACTOR 1). A string mask takes 0.07 s at RESFACTOR 5 against 0.001 s for integers, about 5 s per year in total. This was accepted for readability.
- About 34 rows per cell, 99.99 % of them structural.

**What changed.**
- `get_rows` returns `(A, rows)`; `tools.record_shadow_prices` is a table query; `LutoSolver(cols, rows, A, obj)`. Commits 9c8f964f, 318807a1, 488ac29b–90514028.

**Lesson.** A gate only covers the code it executes; when a change moves logic to a later stage, extend the gate to reach that stage before shipping.

---

### 2026-09-22 — A full-trajectory profile after the row-table work: faster build, but the memory peak moved

**Question.** After the array-path migration and several readability passes, what does a full RESFACTOR 5 run from 2020 to 2050 cost now, compared with the solver before the migration and with the previous row-table version?

**What was tried.**
- One full default run on the current code, alone on the machine, with per-section timings and memory samples.
- Comparison with an archived pre-migration trajectory (six common years) and with an earlier row-table version (seven years).

**What went wrong or surprised us.**
- Peak memory did not fall along with the build time. Both references peaked inside a Gurobi solve (crossover). The new code peaks at the end of each year's build, when every constraint family's part, the stacked matrix and the stacked row table are all alive together, and the bound-propagation pass then adds float64 intervals and a per-cell conservation matrix. The peak climbed over the years (21.4 to 23.1 GB).
- The run's own metadata dump crashed on a scalar objective value. Results and checkpoints were complete, and the dump was patched afterwards.

**What was found.**
- Against the pre-migration solver: formulate 1,231 s to 198 s over six years, solve 3,298 s to 2,814 s, total 5,733 s to 3,944 s (-31 %). Peak memory went from 23.4 to 23.1 GB, and 0.06–0.14 % of cells differ.
- Against the previous row-table version: total time about the same (4,822 s to 4,682 s). Data preparation took 15 s longer per year (the bound pass) and post-processing 5 s longer per year (production and GHG are now computed from the stored decision variables). The objective agreed within 7e-5 every year, and 9–187 of 186,648 cells differ (alternative optima).
- Removing the redundant cell-usage family cut the row count by 13 % (4.05 M x 7.37 M, 31.4 M nonzeros).

**What changed.**
- Nothing yet. The note records that the new peak is at the end of the build; it has not been split.

**Lesson.** When you speed up one phase, profile the whole run again; the memory high-water mark can move to a different phase instead of going down.

---

### 2026-09-17 — A readability pass on the model builder: one mask per block, and a pair of handles for every subset

**Question.** The array-built solver worked, but a row family still had to work out which index of a dense input matched which column. Could the builder be rewritten so that no row ever computes an index, without changing the model?

**What was tried.**
- One design idea throughout: every subset of the model comes as a pair of handles, one that slices the dense input and a twin that slices the column table. A block's mask (`valid_ag_mrj`, `valid_nonag_rk`, `valid_am`, the arc masks) sits beside its column range; a region's `region2cell` mask sits beside `region2col`. A constraint is then `input[handle] · x[twin]`.
- Sixteen small steps, each gated: rebuild the model on a few configurations and compare it by name with the reference (g2). A solve comparison was added only when the model was meant to change.
- One step tried the water family "block by block", passed the gate, and was reverted because it was twice the length.

**What went wrong or surprised us.**
- Reordering rows (for example, moving the renewable ceiling rows) keeps the model identical by name, but Gurobi then lands on another vertex of the same optimal face (objective rel 3e-7, a couple of cells differ). Solve archives made before and after a reorder are not byte-comparable.
- Giving every feasible non-ag entry a column (fixed at zero for a disabled land use) turned 60,148 special "guard" rows into ordinary node-balance rows with the sign flipped. We needed a checker that allowed exactly that difference.
- A second read found that 419,767 of 4.65 M ag-management link rows (9 %) said only `X_ag >= 0`, which the bounds already say. That was exactly the bound-propagation pass's "near redundant" count.
- In IBRA mode every bioregion row had been skipped silently, because the bioregion layer was never loaded. After the fix, 633 rows were built.

**What was found.**
- Every step gated bitwise by name (row order included, where the order was unchanged), with solutions byte-identical where solved.
- A lazy boolean selection on a zlib-9 compressed NetCDF variable ran for more than 10 minutes; reading the whole array and then masking it was fast.

**What changed.**
- `ColSupport` holds the masks, region layers and the `cell2col` / `ag_mrj2col` / `nonag_rk2col` grids. The vacuous link rows were dropped. IBRA regions load in `IBRA_REG` mode, and an unknown target region now raises.

**Lesson.** A refactor that is meant to be bit-identical needs only a build-and-compare gate; save solves for changes that are supposed to move the model.

---

### 2026-09-15 — What Gurobi's presolve throws away, and the same model file on a second engine

**Question.** Once the model was a column table, a row table and one sparse matrix, we could ask two new things. What does the solver's presolve remove from what we hand it? And is the model really engine-independent?

**What was tried.**
- Comparing the model we build with Gurobi's presolved model on a 2045 to 2050 step, using the preserved variable and constraint names to see exactly which columns and rows went.
- Handing the same model file to Gurobi and to CPLEX at matched tolerances on 32 threads, plus one Gurobi GPU barrier run.
- Bound propagation on the row table (`luto/solvers/row_bounds.py`) as a pre-solve check, on a biodiversity target known to be unreachable at 2050.

**What went wrong or surprised us.**
- 78 % of the columns presolve drops are transition arcs (about 400 k ag-to-ag, 320 k ag-to-non-ag, 47 k non-ag-to-ag) that the bounds already forbid. The build creates them only for presolve to remove them.
- We expected presolve to substitute the node-balance identity into the arcs. It did not: no presolved column is new, and the nonzero count falls.
- The Gurobi GPU barrier did not converge on the file.
- A planned change of the column space was stopped part-way, at the step where solves at folding years no longer matched the reference (relative objective 2.3e-5). A replacement for explicit Gurobi naming was built, gated bitwise, and reverted, because post-mortems read identifiers off the names.

**What was found.**
- Presolve took 28 s and reduced 4.59 M x 6.96 M to 3.21 M x 5.97 M.
- Gurobi and CPLEX both reached optimal, with objectives agreeing to 9e-8 and a 0.998 Jaccard overlap of used columns. Gurobi took 687 s and 7.1 GB; CPLEX took 859 s and 10.6 GB.
- Bound propagation named 15 impossible rows against the column bounds alone, and 24 with the bounds implied by the rows, in seconds and in hectares, on a model Gurobi could not even load.

**What changed.**
- The dropped arcs are recorded as a list of things the build need not create. CPLEX is not wired in, but `col_builder`, `row_builder` and `post_solve` are kept solver-agnostic so that a second engine would touch `solvers/solver.py` only.

**Lesson.** Keep names on the model you hand the solver; they make presolve, cross-engine and infeasibility comparisons readable instead of index arithmetic.

---

### 2026-09-11 — Keeping constraint families as plain sections instead of shared abstractions

**Question.** A code review of `luto/solvers/row_builder.py` suggested five refactors: group parallel lists into a `Row` record, move each skip rule into a named row function, move logging out of the families, split the growing node-balance function, and merge the near-identical SNES / ECNES / GBF8 families. Which of them make the constraint builder easier to read?

**What was tried.**
- Checked each suggestion against the code first: an `ast` pass for function lengths, prints and `continue`s, and a grep for who reads the family names and log lines.
- Drafted a design: each family keeps only its row selection, and one shared constructor (`weighted_part`) with per-family row rules builds the rows.
- Before implementation, the design was revised: every family stays one self-contained section, read top to bottom. Only two changes were kept: node balance split by node kind (`get_node_balance_ag` / `_nonag`), and one mask path for the renewable rows.
- Gate: the whole Gurobi model archived by variable and constraint name and compared (names, order, bounds, objective, rhs, sense, every matrix entry) on five configurations that between them build every family, plus one solve and every output compared byte for byte.

**What went wrong or surprised us.**
- The skip rules really did differ by one character (`target < 0` in GBF3 keeps a zero-target row; the GBF4 and GBF8 families use `<= 0`). A merged rule would have hidden that.
- The renewable family applied the same exclusion masks twice. Building `allowed = (state − GBF2) − MNES` once gives the same row set, because intersection distributes over union.
- The gate scripts had been deleted with an older study folder and had to be recovered from a session transcript; one was rewritten.
- One memory comparison showed the new code 0.9 GB higher; re-running the pair alone showed it was noise from 12 concurrent processes.

**What was found.**
- Both changes were exact no-ops: all five model comparisons passed, and the solve's 124 arrays and the shadow-price CSV were byte-identical. Build time and memory were unchanged.
- The file grew by 14 lines, but its longest flow function dropped from 75 to 49 lines.

**What changed.**
- Node balance became two families and the renewable rows use one mask path (commit 77959cf0). Shared constructors and row-rule helpers were not added.

**Lesson.** For model-building code that people read section by section, prefer a little repetition over helpers they must jump into, and gate every refactor by comparing the built model entry by entry.

---

### 2026-09-08 — Turning seven column blocks into one long table without changing a single coefficient

**Question.** The solver's unknowns lived in seven differently shaped structures: wide id grids for the ag, non-ag and ag-management blocks, and separate tables for the three kinds of transition arc and for the cell-usage slack. Could they become one table with one row per variable, so that every constraint family reads them the same way?

**What was tried.**
- A shared design: every block is a long table (one row per variable, one field per attribute). The destination fields (`m, j, k`) have the same names on land-use columns and on arcs. With that naming, node balance is a group-by on (m, j, cell) and the source cap is a group-by on (from_m, from_j, cell).
- Four phases, with a gate after each: build the table beside the old structures, have the solver create one `addMVar` over it, have the row families read it, then add ag-management index fields so nothing reads the wide grids for ag management any more.
- The gate: build one RES5 step (about 4.65 M rows × 7.5 M columns, 33.5 M non-zeros) with the reference code and with the new code. Match variables and constraints by name, and require identical bounds, objective, right-hand sides, senses and every matrix entry. A third script solved a small RES50 step and checked every value read back against its variable name.

**What went wrong or surprised us.**
- The plan assumed only the id grids would still be needed in wide form. That was wrong in one place: the source-cap row needs the base share of sources that have no variable of their own, so the wide `base` grid stayed.
- Staying bitwise meant copying fussy details exactly: the float32 → float64 upcast of bounds, the float64 slack-bound expression, the order of the coefficient drop and the multiply, and the order in which variables are created.
- The non-ag → ag arcs had no entries at the base year, so the read-back test could not cover them. They were checked only by reading the code.

**What was found.**
- Every phase passed the gate bitwise. The read-back test passed too, with cell usage within 1.8e-7 of the target share.
- A per-block `terms` view, the layout dict, a helper for the cell-usage band and the separate arc datasets all turned out to be unnecessary and were deleted.

**What changed.**
- `cols` became one `xr.Dataset` on `col` in block order, with per-block ranges (commits `711cb233`, `d1af9e21`, `6665ab67`, `94cea0cb`).

**Lesson.** For a refactor that should not change the model, compare the whole built model by name before any solve. It is fast, exact and catches ordering mistakes that an objective value would hide.

---

### 2026-09-08 — A census and three gates before deleting the transition fold

**Question.** Was it safe to delete the θ fold, and all the accounting machinery it needed, from the transition model? How could we show that the model left after the deletion was the one we meant to keep?

**What was tried.**
- A census of a solved RES5 run. For each year: how many non-zero (lm, lu, cell) entries sit below 0.01, 0.05 and 0.10, and how many cells hold two or more land uses.
- An inventory of every file and symbol tied to the fold (five modules, settings, docs), confirmed by a grep over `luto/` for each name.
- Gate 1: build RES5 2010→2020 with the old and the new code, and compare the two whole models by variable and constraint name.
- Gate 2: build a later step (2020→2025) starting from a solved year where folds actually happen, then solve both models.
- Gate 3: a 2020→2030 trajectory compared on objective components, land-use map, build time and peak memory.

**What went wrong or surprised us.**
- The fold affected only 12–69 entries a year out of about 350 k (≤ 0.02 %), and about 1,000 arcs out of 2.5 M. All the fold machinery existed to save that.
- Setting θ = 1 (crisp) would not have simplified anything. Half the cells hold two or more land uses even in the 2010 input, so crisp still needs the accounting layer to score the true mix.
- Gate 1 could not detect anything, because the first step has no folds. Only gate 2 exercised the change.
- A name-by-name comparison failed for a reason unrelated to the change. Arc and source-cap names contain a source-local cell index, which shifts whenever a source gains cells. The comparison had to rewrite names with the global cell before matching.
- Water targets depend on the full `SIM_YEARS` horizon, so a run ending in 2030 has different water targets from one ending in 2050. The trajectory gate compared economy and land use, not water.

**What was found.**
- Gate 1: bitwise identical (about 40 M coefficients).
- Gate 2: outside the 45 folded cells, every row and column identical. Objective relative gap 5.5e-6, and 99.997 % of the land-use map the same.
- Gate 3: objective components within 2.5e-4, land-use map ≥ 99.99 % the same, build time 176 → 153 s, peak memory 21.5 → 19.9 GB.

**What changed.**
- `EXACT_REACHABILITY_MIN_FRACTION`, the fold block, the accounting link rows and the related solver code were removed (commit `d7a0314b`). Callers now read `data.ag_dvars[base_year]` directly.

**Lesson.** A regression gate proves something only if its input exercises the code being changed. Check that first, before trusting a bitwise pass.

---

### 2026-09-03 — Variables, transition flows and the objective moved to the array path

**Question.** With every constraint family array-built, the variables, the transition-flow rows and the objective were still built from Python objects. How much of the build time did they hold, and could they move without changing the model?

**What was tried.**
- Variables as table-backed `addMVar` blocks (ag, non-ag, ag-management, flows); the flow rows (source cap, node balance) as sparse rows; the objective as one coefficient vector. Each step was a separate build, gated bitwise against one reference.
- A per-section time and memory table for three solvers, each built alone on the same machine.
- A full solve comparison with every constraint on, legacy against new, run concurrently.

**What went wrong or surprised us.**
- gurobipy stores `0 == expr` with the expression on the left, so rows written that way carry the opposite sign.
- The rows for disabled land uses existed only as inflow guards, and they had to be reproduced.
- gurobipy's `LinExpr / x` is a reciprocal multiply. Plain division left about 27 % of objective coefficients one ULP off, which a tolerant gate would have hidden.
- A post-build "floor pass" had been silently providing the `model.update()` that later code relied on. Removing the pass needed an explicit call.
- The solved objective came out 1.18 % higher than the legacy solver's. Two candidate causes were left open: about 75 cells transitioning differently, or the legacy's drop of small coefficients (scaled by the economy term) solving a slightly different LP.

**What was found.**
- Formulate fell from 228 s to 62 s (3.7x), and peak memory from 20.4 to 18.5 GB. The gains were exactly where the Python object churn had been: node balance 58 s to 6 s, ag-management link 37 s to 14 s, objective 28 s to 5 s.
- In the full solve both runs were optimal. Land-use maps agreed in 99.96 % of cells, and every physical total agreed within 1e-3. Per-row rescaling needed fewer barrier (116 to 103) and crossover iterations, at the same wall time.
- Caching the loaded `Data` cut the fixed data-load cost of each test build from 135 s to 9 s.

**What changed.**
- `_qsum`, `_floor_assembled_matrix` and the object-array walks were deleted. The objective now uses the same coefficient contract as the rows.

**Lesson.** Make the gate strictly bitwise when you can; a tolerance band hides exactly the small arithmetic differences (reciprocals, sign conventions) that tell you something changed.

---

### 2026-09-02 — Moving constraint families to array-built rows, one family at a time, with bitwise gates

**Question.** Could every constraint family be built as sparse rows (gather one coefficient per column, compose the rows, one `addMConstr`) and still produce exactly the model the old per-cell loops produced?

**What was tried.**
- GBF8 first, not GHG as originally planned. With about 10.6 k species it is the one family whose full block cannot be handed to Gurobi, so it forced a factored representation. A row-generation prototype at RESFACTOR 20 evaluated all species in 0.3 s, and one round adding 8 species rows was enough.
- Then GBF4 SNES/ECNES, GBF3 NVIS (including NRM region masking), GBF2, water, GHG and demand. Each was gated against a reference model built from the unmodified solver, compared by name and bitwise.
- A final gate with every family on: the migrated solver against the untouched branch, with both built in parallel.

**What went wrong or surprised us.**
- Right-hand sides differed in the last bit between two builds of the same code, because the geometric-mean scale factor drifts by ULPs from build to build. Exact equality only holds within one build, so the gates needed an "ULP noise" bucket.
- On GBF3 the array path was slower than the old loop (1.6 s vs 0.2 s), because composition cost scales with group size, not with row support. It only wins big on wide families (GBF8, 15–22x).
- GBF3 skips a row on `lb < 0`, not `<= 0`, so zero targets still add rows. The new code had to keep that.
- The unused soft-constraint paths were deleted. Removing the 0.5 objective weight left the solution unchanged, but it doubled every objective value and dual compared with earlier runs.

**What was found.**
- Every family matched bitwise: GBF8 92,441,441 coefficients, water 1.8 M, GHG 4.0 M, demand 4.2 M.
- With everything on (6.0 M x 8.3 M, 177.7 M nonzeros), every coefficient, right-hand side, sense and bound was identical. Formulate went from 885 s to 491 s, and 361 s of the saving came from GBF8 alone (374 s to 13 s).

**What changed.**
- Every hard constraint family is array-built, and LUTO has hard constraints only: the soft paths of `GHG_CONSTRAINT_TYPE` / `WATER_CONSTRAINT_TYPE` and `SOLVE_WEIGHT_BETA` were removed.

**Lesson.** Gate a refactor against a model built by the old code, matched by name, and decide in advance what counts as noise, or last-bit drift will look like a bug.

---

### 2026-08-10 — Why we decided to build the Gurobi model as one sparse matrix, and which numerical fears did not hold up

**Question.** The solver built its model one `addVar` / `addConstr` at a time, looping over cells. After a week of numerically stalled runs, we asked whether building the constraint matrix `A` directly (scipy sparse) and handing it to Gurobi in one call would buy speed, numerical control and easier diagnosis.

**What was tried.**
- A census of a stalled RESFACTOR 5 model read back from its MPS file: size, row families, coefficient ranges per row, right-hand-side spectrum, near-fixed columns.
- Timing `formulate()` alone versus inside a full `solve_timeseries` run.
- Gurobi's own scaling (`ScaleFlag` 2 and -1) on the stalled model, four configurations of 30 minutes each.
- A decade-by-decade count of tiny right-hand sides, checking how many were exact powers of two (the fingerprint of float32 cancellation residue).

**What went wrong or surprised us.**
- Gurobi's scaling did not rescue the model: both settings hit `Numerical trouble`, and the scaled variant died where the unscaled one survived. `ScaleFlag = 1` had earlier tripled solve time. Likely mechanism: row scaling shrinks the small coefficients of wide rows below the absolute `SOLVER_COEFF_MIN` floor, so an absolute floor and a relative scaling work against each other.
- The alarming "right-hand sides span 14 orders of magnitude" came from only 30 rows. The whole residue population was 98 of 4.64 M rows (0.002 %), all node-balance inflow rows. Snapping them to zero is correct, but it would not unstick a stalled solve.
- A suspected "lock-in" from tiny column bounds was refuted: no column had a lower bound in (0, 1e-6).

**What was found.**
- The model was 4.6 M rows x 7.3 M columns with 33 M nonzeros (density about 1e-6). Only 360 rows were policy rows.
- `formulate()` took about 190 s standalone but about 11 minutes inside a run. The gap came from Python object churn and garbage collection, not from Gurobi.
- The conditioning that plausibly matters is the spread within a row: the GHG row runs from 1e-4 to 68 over 4.3 M columns.

**What changed.**
- A design rule: any coefficient floor must be relative to its row and applied after scaling.
- A migration plan: validate one constraint family at a time against a real model's matrix, matching rows and columns by name, not index.

**Lesson.** Measure a numerical fear before building the fix: a headline statistic (the range of right-hand sides) can come from a few dozen harmless rows.

---

### 2026-07-31 — Decomposing the objective gap between the crisp and transition-flow models

**Question.** The transition-flow rewrite (explicit from→to transition variables per source land use) gave a different answer from the old crisp model (one land use per cell). Was there a defect in the flow implementation, or was every difference explained?

**What was tried.**
- Measured a noise floor per formulation: control runs differing only in random seed, so a treatment effect can be compared against the LP's own degeneracy.
- Built arms that feed crisp and flow the same inputs (same base map, same non-ag bounds), and bit-compared about 230 input fields, the transition arrays, variable sets and bounds.
- A factorial over base map × non-ag bound × fold threshold θ.
- Asked the flow model to get as close as it could to crisp's allocation, to see which way it had to deviate.
- An exact comparison at θ = 0.01, and a full-resolution (RESFACTOR 1) run of each arm within a 24 h walltime.

**What went wrong or surprised us.**
- The flow LP was about 10× more degenerate than crisp (seed-to-seed differences 0.08 % against 0.008 %). A noise floor borrowed from one formulation would have been wrong for the other.
- We twice reported a real model difference as the cause of the gap without testing whether it bound. The non-ag upper bound differed by a lot of capacity, and the ag upper bounds differed on 11 % of variables. Relaxing either moved the objective by about 0.08 (million AUD).
- A bounds check asked "does flow block anything crisp allows?" (is the bound zero?), not "is the bound smaller?". The fractional difference was invisible to that test.
- Summing coefficients over the matrix never sees variable bounds, so bounds have to be read from the built model.
- One transition family agreed only because both sides were zero in the base year, so the agreement proved nothing.

**What was found.**
- Once inputs were aligned at θ = 1, the gap split into two measured causes. About 45 % was a crisp bug (the irrigation charge, see the next entry). About 55 % was the fold's accounting floor: a folded sliver could not be shed while its dominant was kept, and that affected half the map.
- The exact flow model reports lower profit, mostly through higher transition cost. The fold had priced every move out of a cell from its cheap-to-leave dominant. The price arrays were identical; only the attribution differed.
- At RESFACTOR 1, only the flow model at θ = 0.01 finished in 24 h. Crisp did not complete its first solve.

**What changed.**
- The default θ of 1.0 was flagged as the worst configuration. The fold was later removed and the model became exact-only.

**Lesson.** A difference in the model is not a difference in the optimum. Test whether it binds by relaxing it, and judge every effect against a noise floor measured on that same formulation.

---

### 2026-07-30 — The coarse-resolution land-use map over-labelled every land use through its gap fill

**Question.** At coarse resolution, the crisp base map from `get_resfactored_lumap()` gave several small land uses far more cells than their full-resolution area justified. For example, Pears went from 2 to 4 cells and Plantation fruit from 8 to 22. Where did the excess come from?

**What was tried.**
- We checked the rank-based assignment itself: each land use gets `ceil(RES1_count / RESMULT)` cells.
- We looked at the fill step that labels cells the ranking leaves unclaimed.
- We characterised the unclaimed cells.
- We then tested whether fixing the fill also fixed the "starvation" of small land uses seen in the flow model at θ = 1.

**What went wrong or surprised us.**
- The rank assignment was correct. The excess came from the fill, which was wrong in two ways:
  - `distance_transform_edt` ran on a 1-D masked vector, not the 2-D map, so "nearest neighbour" meant nearest in flattened index order. It matched the cell's own dominant land use only 52 % of the time.
  - It applied no quota, so every land use grew past its allotted count.
- The unclaimed cells were partial blocks along the study-area boundary (median agricultural share 0.28). They still held a lot of real agricultural land, so they could not simply be left unlabelled.
- We had expected the fill fix to cure the small-land-use starvation too, but it did not. The θ = 1 flow model folded onto each cell's own argmax, not onto the map. Argmax gives a tiny land use zero cells where the rank rule gives it one. Fixing the fill left the small land uses at about 73 % of crisp's area. Using the rank map as the fold receiver restored them to about 99.7 %.

**What was found.**
- Two separate defects with separate fixes: the fill (a data bug) and argmax as the fold receiver (a design choice).

**What changed.**
- Fixed in `luto/data.py`: unclaimed boundary cells are assigned "Unallocated - natural land". The fold (and its argmax receiver) was later removed with the move to the exact-only transition model.

**Lesson.** When two symptoms look alike, fix one and re-measure the other before assuming a shared cause. And check that a spatial operator is running on the spatial array, not on a flattened copy of it.

---

### 2026-07-10 — Choosing how to correct policy accounting for folded land-use fractions

**Question.** The θ fold merged sub-θ fractions into each cell's dominant land use to shrink the transition problem. However, the folded array was also the base composition behind every constraint: water, GHG, production, the biodiversity (GBF) rows and the objective. How should the constraints see the true composition without losing the speed-up?

**What was tried.**
- We separated the two roles of the folded base. Role 1 is the transition structure, which legitimately needs the fold. Role 2 is the base composition used for accounting, which does not.
- We worked through four options:
  - A: pin the slivers so they cannot move.
  - B v1: add a constant correction to each constraint.
  - B v2: scale the correction by the dominant's live retained fraction (a blended coefficient).
  - C: give each sliver its own variables.
- We measured how dominant land uses actually shed area in a near-exact run.

**What went wrong or surprised us.**
- Correcting the report after the solve could not work. The solver had already optimised against the folded constraints: a phantom biodiversity deficit (natural remnants folded into grazing, which scores lower) had already caused extra plantings. The correction had to go inside the constraints.
- The constant correction (v1) looked simple, but it is worst exactly where most change happens. Shedding was almost all-or-nothing: about 99 % of the area a dominant lost was in cells where it flipped completely. A constant would keep crediting slivers on land that had already left.
- A "second stream of exact variables" turned out to be algebraically identical to the blended coefficient when slivers are tied proportionally to their dominant. Otherwise it is option C, which brings back the variables the fold removed.

**What was found.**
- The blended form is exact at the stay point and on full flips. Its only residual is proportional shedding on the roughly 1 % of partially shedding area.

**What changed.**
- A two-stream accounting expression (`X_acct`) was shipped. It is numerically identical to the blended coefficient (checked to about 1e-15), and was chosen because it reads as "true fraction × raw coefficient". Structural rows kept the folded variables. (The fold was later removed entirely.)

**Lesson.** Before choosing a linear correction, measure how the variables actually move; a correction that is exact at the starting point can be worst in the common case.

---

### 2026-07-02 — Three formulations before the flow-based transition model held: infeasible, unbounded, then min-cost flow

**Question.** Could the solver describe transitions as flows ("from each land use a cell holds now, where can that land go, and at what cost?") instead of targets ("what may this cell become?"), so each source pays its own cost and nothing is averaged?

**What was tried.**
- One per-source cost builder serving every mode. Crisp, blend and exact differ only in the source-cell map: dominant land use only, every present land use with a weight, or every land use above a threshold.
- Formulation 1: equality flows, with Σ_to F = x_old and X = ΣF + stay.
- Formulation 2: one-sided relaxation, with source export ≥ and target import ≤.
- Formulation 3: delta variables D ≥ 0 per (source, cell, target), off-diagonal only so staying is free, tied to X by node balance (X = base + Σin − Σout) and bounded by a source cap (Σout ≤ base).

**What went wrong or surprised us.**
- Formulation 1 was infeasible on a gap of about 1e-6 from float truncation, in about 700 cells, mostly riparian plantings. Flow-in used the raw base value while a collapsed variable was fixed at a floored value.
- Formulation 2 was unbounded. It does not conserve land per land use, and some flow costs are negative (water and GHG deltas), so a delta could run to infinity around a cycle.
- Presolve then found empty boxes caused by bound noise: upper bounds of about −1e-8, and upper bounds a hair below the base share. Clipping the base down lost land and broke the cell-usage equality. Presolve turns even a 1e-7 gap into infeasibility.
- A comment in the solver still described the abandoned formulation 2, and a builder mixed a dominant-land-use cost with per-source costs on different cell sets.

**What was found.**
- Node-balance equality (conservation), plus a source cap (boundedness), plus the objective gives a correct min-cost flow. The check passed: optimal, mass error 6e-8, objective within 0.01 % of the previous model.
- The cost: 4.21 M × 6.05 M model vs 3.53 M × 4.43 M, 42 % more nonzeros (2.68 M delta columns, 1.56 M node-balance rows, 0.28 M source-cap rows), and about 1.7× the solve time (403 s vs 237 s for one step at RES5).

**What changed.**
- `TRANSITION_MODE` was removed, and the per-source flow model became the only model. More than 60 crisp/blend functions were deleted.
- `_clamp_dvar_bound` enforces 0 ≤ lb ≤ base ≤ ub on every bound and reports what it moved. Land-use culling was retired because it is incompatible with per-source flows.
- The output writer broke and had to be rebuilt on the solved flows.

**Lesson.** A transition formulation needs both conservation (an equality per node) and a bound on the flows; relaxing either one turns float noise into infeasibility or negative costs into unboundedness.
