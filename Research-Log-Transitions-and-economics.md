# Research log: Transitions and economics

How land changes and what it costs: transition costs, blended vs exact models, the fold, GHG of transitions.

33 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-15 | What changed when transition costs stopped assuming one land use per cell |
| 2026-09-08 | Removing the sliver fold and keeping only the exact per-source transition model |
| 2026-07-30 | The crisp model never charged irrigation setup when the land use also changed |
| 2026-07-16 | Large ag-management lower-bound clamps come from sliver folding, not solver tolerance |
| 2026-07-10 | Sweeping the sliver-fold threshold θ, and removing a confounder before comparing |
| 2026-07-10 | Folded slivers were scored at the wrong land use's coefficients, fixed with a second accounting stream |
| 2026-07-09 | The fold threshold θ traded solve time for systematic transition-cost bias |
| 2026-07-06 | Folding small land-use fractions into the dominant instead of pinning them in place |
| 2026-07-06 | A bound-clamp warning traced back to an eligibility input that banned land uses already present |
| 2026-07-02 | Pricing transitions at the dominant land use distorts the optimum, not just the report |
| 2026-07-02 | Per-source flow transition model finalised and transition reporting rebuilt on its flows |
| 2026-07-01 | Layer-by-layer validation of transition costs found a free exit from destocked land |
| 2026-07-01 | Layer-by-layer validation of transition costs before wiring the flow solver |
| 2026-06-29 | Validating and profiling non-ag to ag transition costs across three modes |
| 2026-06-29 | Validating and profiling ag to non-ag transition costs across three modes |
| 2026-06-29 | Auditing the refactored non-ag to ag transition costs against the old code |
| 2026-06-26 | Self-consistency tests that found dead cost terms in the non-ag to ag transition functions |
| 2026-06-26 | Exact-mode transition GHG for livestock agroforestry and a three-mode Destocked refactor |
| 2026-06-25 | Introducing exact per-source ag to ag transition costs, and an irrigation cost that depended on land use |
| 2026-06-25 | Exact per-source costs for all ag to non-ag transitions, and a key-type lookup bug |
| 2026-06-24 | Irrigation setup cost was charged only when the target land use matched the old one |
| 2026-06-23 | Why blended transition costs grew some crops by 200–300 % against crisp costs |
| 2026-06-23 | Blended transition costs exposed a cost discount on destocking mixed grazing cells |
| 2026-06-23 | Blended ag to ag transition costs were discounted by sources that could not make the transition |
| 2026-06-19 | Ag-management abatement exceeded the emissions of the land it was applied to |
| 2026-06-18 | Blended transition costs made standing still expensive and caused a first-year surge of land-use change |
| 2026-06-17 | Rebuilding ag to non-ag transition costs from shared cost helpers and fractional land-use weights |
| 2026-06-17 | Looking cell by cell at why blended ag to ag transition costs differ from crisp ones |
| 2026-06-17 | Charging transition cost on the increase in a land use instead of its whole area |
| 2026-06-17 | Blended transition costs were under-charged on cells that are partly non-agricultural |
| 2026-06-09 | Irreversible riparian plantings were shrinking because the solver forgot sub-dominant fractions |
| 2026-06-02 | A correct lock-in fix made scenarios infeasible by removing hidden land flexibility |
| 2026-06-01 | Irreversible riparian plantings were shrinking because the transition matrix evicted them |

---

### 2026-09-15 — What changed when transition costs stopped assuming one land use per cell

**Question.** LUTO used to integerise the base map: each cell was treated as its single dominant land use, and everything leaving the cell was charged at that land use's transition rate. The exact model splits each cell into one source per (land management, land use), each with its own arcs, cap and rate. Did that change the answers, and was the old model wrong or just approximate?

**What was tried.**
- A controlled comparison: 27 cluster runs at RESFACTOR 5, six confounding differences held fixed, two code differences back-ported so the two arms differed only in the transition model, and a second random seed per arm to measure the noise floor.
- Unit tests of the non-agricultural upper bound on 18 hand-computed cells.
- A cost-basis test: the exact model solved twice, changing only whether ag transition costs used the dominant land use's rate.

**What went wrong or surprised us.**
- All three defects found were in the old path, not the new one. Irrigation transitions were never charged when both land management and land use changed (58,622 of 61,950 entries); fixing this alone moved the old objective by 16 %. The base map's edge fill used the nearest index in a flattened vector instead of the nearest cell. A full-resolution masking bug kept cells that should have been excluded.
- The old eligibility rule failed in both directions on mixed cells: it could forbid a conversion that only the minority land use was allowed to make, or allow a whole cell to convert when only the majority could. It was wrong on 10 of 18 test cells; the exact rule was wrong on none.
- At RESFACTOR 5 a cell holds 2.02 land uses on average, and 50.9 % hold two or more, so "one land use per cell" is a resolution artefact.

**What was found.**
- Integerised pricing is a distortion, not just a reporting error. Most cells are dominated by land that is cheap to convert, so expensive minority fractions are under-priced, and the solver churned about five times more agricultural land.
- The exact model charges more transition cost, because the old one never billed some movement. Operating margins barely differ; 98.8 % of the objective gap is transition cost.
- The cost of exactness: 2.1x rows, 2.3x columns and about 3.4x total solve time over seven steps. At full resolution the old model never finished its first solve in 24 hours.

**What changed.**
- The exact per-source model is the only transition model. Arcs, `source cap` and `node balance` rows carry the flows, and reporting reads those flows.

**Lesson.** Before trusting a simplifying assumption about the base state, check how often the data violates it at the resolution you actually run.

---

### 2026-09-08 — Removing the sliver fold and keeping only the exact per-source transition model

**Question.** The transition model merged every land-use fraction of a cell below a threshold θ (`EXACT_REACHABILITY_MIN_FRACTION`, default 0.01) into the cell's dominant land use, and then needed a whole accounting layer (a fold block, `X_acct_*` columns, `acct_link_*` rows, term aliasing) to undo that merge for policy rows. Was the fold still earning its complexity?

**What was tried.**
- A census of a solved 2020–2050 trajectory at RES5, counting how many nonzero (lm, lu, cell) entries the fold actually touched each year.
- A check of what a fully "crisp" mode (θ = 1) would imply, using the 2010 input map.
- Removing the fold, then gating the new model against the old: a bitwise build comparison at the first step, a by-name comparison at a step where folding occurs, and a three-step trajectory comparison.

**What went wrong or surprised us.**
- The fold touched only 12–69 of about 350,000 nonzero entries per year (at most 0.02 %). The exact model was already, to within about 1,000 of 2.5 million arcs, the model being solved.
- Crisp mode would not have been simpler: half of all cells hold two or more land uses in the 2010 input, so crisp folding would have merged about 190,000 entries and still needed the accounting layer.
- The first by-name comparison showed about 134,000 arcs "only on one side" and 4.2 million entries "different". That was an artefact: arc and source-cap names carry a source-local cell index, which shifts whenever a source gains a cell. Renaming them to the global cell before aligning removed the noise.

**What was found.**
- The first step was bitwise identical (6.0 M rows x 8.3 M columns, 40 M coefficients).
- At a folding step, everything outside the 45 folded cells was bitwise identical; the solve differed by a 5.5e-6 relative objective gap and 5 of 186,648 cells, which is within the sliver land plus alternative optima allowed by `OPTIMALITY_TOLERANCE`.
- Over three steps, formulate time fell from 176 s to 153 s and peak memory from 21.5 GB to 19.9 GB.

**What changed.**
- `_fold_ag_dvar`, `get_folded_base_ag_dvar`, `get_ag_dvar_fold_map`, the fold block, the linking rows and the `EXACT_REACHABILITY_MIN_FRACTION` setting were deleted; every caller reads `data.ag_dvars[base_year]` directly.
- Every nonzero base fraction above the `ROUND_DECIMALS` noise floor is now its own transition source.

**Lesson.** Before keeping an approximation that needs its own correction layer, measure how often it actually fires; it may be approximating almost nothing.

---

### 2026-07-30 — The crisp model never charged irrigation setup when the land use also changed

**Question.** With inputs aligned, the crisp and flow models still charged different transition costs. The flow model charged about 6 % more, and all of the extra was on transitions that change land management (dryland ↔ irrigated). Was flow over-charging, or crisp under-charging?

**What was tried.**
- We reduced the comparison to one transition array and diffed crisp against flow entry by entry, grouped by whether land use and land management changed.
- We read how each path adds the irrigation setup cost to the transition matrix.
- We patched the crisp arm and re-diffed.

**What went wrong or surprised us.**
- An earlier decomposition had the sign backwards. It assumed crisp charged more. Once the reported components were reconciled against the objective, flow was the one charging more.
- The crisp code added the irrigation charge through a mask that is one-hot at the cell's own base land use:

  ```python
  w_delta_mrj[1] = np.where(l_mrj[0], w_delta_mrj[1] + new_irrig, w_delta_mrj[1])
  ```

  The intended condition was per cell ("this cell changes from dry to irrigated"). The mask encoded per cell and land use, so the charge fired only when irrigation changed and the land use stayed the same. Dry apples → irrigated apples was charged. Dry apples → irrigated cotton was charged nothing.

**What was found.**
- 58,622 of 61,950 (94.6 %) land-management-changing transitions were uncharged in the crisp path.
- After patching, the crisp and flow transition arrays matched 100 %.
- This explained about 45 % of the objective gap between the two models. The rest came from the fold (see the previous entry).

**What changed.**
- The crisp arm was patched for the comparison. The flow path already applied the charge per source, across all targets. Results produced before the flow rewrite under-charged dryland ↔ irrigated conversions wherever the land use also changed, and were flagged for re-examination.

**Lesson.** A boolean mask carries a granularity (per cell, or per cell and category), so check that it matches the condition in the rule it is meant to encode.

---

### 2026-07-16 — Large ag-management lower-bound clamps come from sliver folding, not solver tolerance

**Question.** Default runs printed console lines such as `Ag man lb clamped [AgTech EI]: ... max gap=4.4e-01`. The clamp had been added to absorb feasibility-tolerance slack, which should give gaps of about 1e-6. Were gaps of 0.4 a bug?

**What was tried.**
- We read `get_lower_bound_agricultural_management_matrices` and `tools.clamp_dvar_bound` to see which host land-use map the ag-management lower bound is clamped against.
- We traced a worked example for a single cell.
- We checked which ag-management options appeared in the clamp logs and whether they are reversible.

**What went wrong or surprised us.**
- The clamp reports only gaps above `10^-ROUND_DECIMALS` = 1e-6. Pure tolerance slack would never print, so the fact that any lines appeared at all showed another mechanism was involved.
- The host map was the folded base (`get_folded_base_ag_dvar`). With θ = 1.0, the fold keeps only each cell's dominant land use. Example: a cell has Beef 0.55 and Winter cereals 0.45, with AgTech EI at 0.44 on the Winter cereals. Folding moves all Winter cereals into Beef, the host becomes 0, and the ag-management lower bound is clamped from 0.44 to 0. That matches the logs: 2–15 cells, with gaps up to about 0.49.

**What was found.**
- In the default runs this was harmless. The options being clamped (Precision Agriculture, AgTech EI, Biochar) are reversible, and for reversible options the solver sets the model lower bound to 0 regardless. No land or adoption was lost, because the true composition was kept for accounting.
- There was one real risk. If a non-reversible option (HIR, Utility Solar PV, Onshore Wind) sat on a folded-away host, its lock-in lower bound would silently drop to 0 and the solver could abandon it. None appeared in the inspected logs.

**What changed.**
- No code change at the time. The behaviour was documented, and non-reversible options were flagged as the thing to watch. (Folding was later removed entirely.)

**Lesson.** When a diagnostic message's magnitude does not match the mechanism it was written for, trace which input it is actually comparing against before you dismiss it or "fix" it.

---

### 2026-07-10 — Sweeping the sliver-fold threshold θ, and removing a confounder before comparing

**Question.** For a while, the transition model folded every land-use fraction of a cell below θ (`EXACT_REACHABILITY_MIN_FRACTION`) into the cell's dominant land use. θ close to 0 is the exact per-source model, and θ = 1 is crisp. What does θ cost in solve time and in solution quality?

**What was tried.**
- A 21-run sweep, θ ∈ {0.01, 0.05, …, 1.00}, at RES5 from 2020 to 2050. It recorded barrier time, model size and the objective components.
- A second 11-run sweep, θ ∈ {0.01, 0.05, …, 0.50}. It re-ran the scenario that had been used as the "no transition variables" baseline, and wrote only the data object (`WRITE_OUTPUTS = False`) to keep the batch cheap.

**What went wrong or surprised us.**
- The first sweep had renewables switched on, and the baseline it was to be compared with had them off. Differences between θ values and the baseline could not be separated from the renewable build-out. The second batch existed only to remove that confounder.
- A settings flag in the old baseline (`BLENDED_AG_TRANSITION_COSTS`) no longer existed in the code. Adding it to the batch would have been meaningless, so it was left out on purpose and the reason written down.
- The comparison then showed an accounting leak. Because the folded base was also used to score every policy row, a folded sliver was scored with its dominant land use's coefficients. Total area could not reveal this, because folding keeps cell totals. The 2050 GHG sink grew by about 16 % from low to high θ.

**What was found.**
- Adding an accounting stream cut the θ-driven GHG drift by about a quarter. Binding constraints held the area results flat. At θ = 0.01 almost nothing folds, so the before and after runs matched.

**What changed.**
- The two-stream accounting fix was added (July 2026). The fold was removed altogether in September 2026, once a census showed that θ = 0.01 touched ≤ 0.02 % of entries.

**Lesson.** In a sensitivity sweep, hold everything except the swept parameter to the reference run's settings. A second switched-on module can hide the effect you are trying to measure.

---

### 2026-07-10 — Folded slivers were scored at the wrong land use's coefficients, fixed with a second accounting stream

**Question.** Folding small land-use fractions into each cell's dominant land use shrank the transition problem. But the folded array had also become the base composition behind every policy row. Was a natural-land remnant folded into grazing being scored as grazing for GHG, water, biodiversity and profit?

**What was tried.**
- A worked decomposition predicted that folding the 2010 map would understate GBF2-relevant area and lead the solver to overstate the 2050 GHG sink by about 16 %.
- We tried a first fix that gave the dominant variable an area-weighted blended coefficient. We then replaced it with a readable equivalent: an accounting expression `X_acct` (a Gurobi LinExpr, with no new variables) that transfers each sliver's share off the dominant variable.
- We built a minimal Gurobi model of one cell to confirm that the matrix coefficients actually changed.
- We ran a θ sweep (0.01 to 0.50) before and after the fix at RES5 with GHG and GBF2 binding.

**What went wrong or surprised us.**
- Total ag and non-ag area is unchanged by folding, because folding preserves cell totals. So the coarse area check could not see the bug. The error was only in the per-land-use scoring.
- A binding GBF2 constraint showed a flat achieved value either way. A binding target cannot reveal a scoring error, because the fix changes how the target is met, not the number.
- Profit moved the opposite way from the prediction and did not converge. We reported this but did not claim it as an effect of the fix.
- In accounting builders, sliver cells had to be added to the set of cells visited, because a folded sliver has base 0. Otherwise its term was silently dropped.

**What was found.**
- In the single-cell probe, the GHG coefficient on the dominant variable went from +2.00 (folded) to +0.85 (the true area-weighted value).
- The GHG sink's drift with θ fell from 17.4 Mt (16 %) to 13.3 Mt (12 %). Before and after were identical at θ = 0.01 and diverged steadily as more land was folded, which a no-op could not produce. The rest of the drift comes from the transition approximation itself: slivers still move through their dominant's reachability rules.

**What changed.**
- `_setup_ag_accounting_vars` builds `X_acct`. The objective, GHG, GBF2, water, biodiversity and demand builders read raw coefficients against `X_acct`, while the structural rows keep `X_ag`. This was validated equal to the blend form to about 1e-15.

**Lesson.** Aggregate totals that a simplification preserves by construction cannot detect errors it introduces in how each part is scored; test at the level where the distortion lives.

---

### 2026-07-09 — The fold threshold θ traded solve time for systematic transition-cost bias

**Question.** The exact transition model gave every land-use fraction in a cell its own transition variables. The setting `EXACT_REACHABILITY_MIN_FRACTION` (θ) folded any fraction at or below θ into the cell's dominant land use to cut the number of variables. How much speed did θ buy, and what did it cost in accuracy?

**What was tried.**
- We ran a θ sweep at RESFACTOR 5 from 0.01 (the reference) to 1.0, recording solve time, total transition cost and national outcomes.
- We decomposed the cost drift into price × area moved, by transition family.
- We looked up the transition-cost matrix by category to explain the direction of the bias.

**What went wrong or surprised us.**
- The speed-up levelled off at θ ≈ 0.4–0.5. Beyond that every cell has already collapsed to one land use, so every run is identical. The fastest exact setting (about 40 % of the reference solve time) was still slower than the old crisp model.
- Folding lowered the cost per hectare (−1.2 %) but raised the total transition bill (+9 %), because about 10 % more land moved. A cheaper price led to a bigger bill.
- The cost matrix is roughly "exit cost of the source + establishment cost of the target". Horticulture and intensive cropping carry an exit premium of about $3,700/ha, and natural land one of about $16,700/ha. The land uses that get folded are mostly small horticulture and intensive-crop slivers, whose dominant is cheap-to-leave grazing or broadacre. Folding therefore erased the premium, always in the same direction.
- The bias spread beyond cost. Profit rose by about 4 % and the GHG sink by about 16 %, because more Environmental Plantings were planted. That turned out to be a separate accounting leak (see the 2026-07-10 entry), not a cost effect.

**What was found.**
- Water, production and biodiversity quality stayed within about 1 % across θ. Profit, GHG and transition cost drifted smoothly and monotonically, which rules out noise.
- The efficient range for exploratory sweeps was θ ≈ 0.2–0.35, which roughly halved solve time. Published numbers needed θ ≤ 0.05.

**What changed.**
- The recommendation was to keep θ low for results. The fold was later removed altogether in favour of an exact-only transition model.

**Lesson.** An approximation that always removes cost in the same direction produces bias, not noise, and it can raise a total while lowering the unit price.

---

### 2026-07-06 — Folding small land-use fractions into the dominant instead of pinning them in place

**Question.** The per-source transition model had been simplified by pinning every small ("sliver") land-use fraction below θ in place. That locked land that could never move, and needed its own support fixes. Was there a way to shrink the problem without freezing land?

**What was tried.**
- `get_folded_base_ag_dvar` (cached) merges every non-dominant fraction at or below θ into the cell's dominant source before the solver's view of the base year is built. The receiver is the same-lm dominant if it is above θ, otherwise the overall dominant. Cell totals are preserved.
- The source map, the ag→ag upper bounds and the ag-management lower bounds were all rebuilt from the folded base, so the solver's view is self-consistent. The true map `data.ag_dvars` is left untouched for reporting.
- θ became a dial: θ → 0 gives the exact per-source model, θ → 1 the crisp dominant-source model. The default was changed from 0.01 to 1.0.
- Non-ag transitions were kept exact. Folding there would fake-delete permanent commitments, or allow free Destocked → ag reversion.

**What went wrong or surprised us.**
- The old stay-pin had a hidden failure mode. Capping a pin at the ag→ag upper bound zeroed it exactly where an exclusion or no-go rule banned a held sliver. That deleted the sliver's variable and made cell-usage saturation infeasible.
- Precipitation and irrigation overlays in data preparation could ban a cell's own observed 2010 (lm, lu) in about 360 cells. That forced the land to convert in the first step.
- The fold quietly became the accounting base as well, which led to the scoring leak fixed on 2026-07-10.

**What was found.**
- Folding keeps every remaining source mobile through its dominant's flow variables. No land is pinned, and the stay-pin support logic is no longer needed.

**What changed.**
- Fold-into-dominant (`8adf9b2f`), and `get_ag2ag_lb` reduced to zeros.
- `tools.clamp_dvar_bound` unified all dvar-bound cleaning under one logger (`b9a5b576`).
- In data preparation, each cell's observed (lm, lu) is OR-ed back into `x_mrj` (`86e6fff8`).

**Lesson.** Pinning land to simplify a transition model creates infeasibilities wherever other rules ban the pinned land; merging it into a mobile neighbour avoids this, but check which downstream consumers inherit the merged view.

---

### 2026-07-06 — A bound-clamp warning traced back to an eligibility input that banned land uses already present

**Question.** Two things were being worked on together: the per-source transition model's small-fraction threshold θ (`EXACT_REACHABILITY_MIN_FRACTION`), which set how finely the base year was split into sources, and a recurring log line, "Ag ub raised to base", from the bound cleaner. Where did the clamp come from, and what did θ cost or save?

**What was tried.**
- Attributed every clamped (lm, cell, land use) entry at the 2010 base to its cause: exclusion matrix, no-go zone, or reach fraction below the base.
- Checked whether the conflict existed at full resolution or only after coarsening.
- Followed the worst cells into the solved 2020 map.
- Tested fold-into-dominant at θ = 0.01, 0.10 and 0.99, and benchmarked the first solve step at θ = 1.0 (crisp) against a θ = 0.01 run.

**What went wrong or surprised us.**
- All 161 clamped entries at RES5 had a single cause: the eligibility input (`x_mrj`) was 0 for a land use the cell actually held in 2010. The worst case was 52 % of a cell in dryland hay.
- It was not a coarsening artefact. At full resolution, 360 cells held a land use their own eligibility entry banned, because the precipitation and irrigation overlays in data preparation had overridden the observed land use.
- The consequence was silent. With no variable for its current use, the solver was forced to convert that land in the first step. The example cell went from 0.52 hay to 0.52 unallocated-modified land, a change nobody chose.

**What was found.**
- Reconciling with a per-cell OR (keep each cell's own observed (lm, lu) eligible, and change nothing else) removed all 360 conflicts, covered every clamped entry, and flipped 161 coarse entries.
- At θ = 0.01 the fold changed nothing, because the smallest block fraction at RES5 is 0.04. At θ = 0.99 every ag cell collapsed to one source.
- The crisp step (θ = 1) took 521 s for build and solve against about 14 min at θ = 0.01. Its objective differed substantially, so θ changes the economics, not just the model size.

**What changed.**
- The data preparation step ORs each cell's observed 2010 (lm, lu) back into `x_mrj` (`86e6fff8`). The fold-into-dominant θ model was adopted, and in September it was removed in favour of the exact model only.

**Lesson.** A bound-cleaning warning that fires on a fixed set of entries is usually a symptom of an input contradiction; attribute every clamped entry to a cause before accepting the clamp as noise.

---

### 2026-07-02 — Pricing transitions at the dominant land use distorts the optimum, not just the report

**Question.** LUTO used to price every transition out of a cell at the rate of the cell's dominant land use. Once exact per-source transition costs existed, was the difference only a reporting correction, or did the approximation change what the optimiser chose?

**What was tried.**
- First hypothesis: exact costs are lower, so the solver should transition more land.
- A controlled re-solve of one step (2010 → 2020, RES5): the same exact flow model twice, with only the ag-to-ag transition cost coefficients swapped between exact per-source values and the dominant-land-use values.
- Compared model size and solve time of the old and new formulations over a full 2020–2050 run.

**What went wrong or surprised us.**
- The hypothesis was wrong. With dominant-land-use pricing, the solver moved about 5× more agricultural land between ag uses and converted about half as much to non-agricultural uses.
- Why: most cells are dominated by land uses that are cheap to convert, so an expensive minority share in the cell is priced at the cheap rate. The solver moves land it would not move if the minority share paid its own cost.
- An earlier comparison run had not been a clean control; two unrelated settings differed from the baseline. It had to be repeated with matched settings before any difference could be read.

**What was found.**
- The approximation got the per-source structure of the cost wrong, not just its level, and that changed the optimum.
- Against a matched baseline, demand-anchored results barely moved (ag area within ~1 %). The differences were in discretionary non-ag land (about 15–17 % less planting) and so in net sequestration.
- Cost of exactness at RES5: 2.1× rows, 2.3× columns, 1.9× nonzeros; the 2020–2050 run took 3.4× as long (21 → 74 min), more than the size ratio because barrier iteration counts grow with the problem.

**What changed.**
- The per-source flow transition model became the only transition model in the solver (the dominant-land-use mode was removed).

**Lesson.** Before calling an approximation "only a reporting issue", re-solve with just that coefficient swapped; mis-priced minority shares can change the optimum by several times.

---

### 2026-07-02 — Per-source flow transition model finalised and transition reporting rebuilt on its flows

**Question.** Transition costs had been approximated from each cell's dominant land use (the "lumap"). How different is exact per-source accounting, and can the reporting read the solver's own flows instead of re-modelling transitions after the solve?

**What was tried.**
- `TRANSITION_MODE` was removed and the model made exact. One flow variable D ≥ 0 per (source, cell, target). A source cap (Σ out ≤ base) and a node balance (X = base + Σ in − Σ out) link D to X. About 60 crisp, blend and lumap functions were deleted.
- `write.py` transition outputs were rebuilt as Σ leaf · D. The start→end area matrix was rebuilt as a per-cell Markov chain, so a multi-hop path (Beef → Sheep → EP) resolves to a single Beef → EP row.
- A method-versus-solution decomposition, and a controlled re-solve where only the ag→ag cost coefficients differed (true per-source vs dominant-lumap).

**What went wrong or surprised us.**
- The old composition cross-product charges a mixed cell that stays exactly as it is. It evaluates to the cell's Gini–Simpson diversity (about 0.83 for six land uses), not its change.
- The historical lumap method over-charged ag→ag cost by about 58 % on the same solution (true / lumap ≈ 0.634).
- Using the lumap cost inside the solver made it transition 5x more ag land (31.8 M ha vs 6.3 M ha) and convert less to non-ag. Most cells are dominated by cheap-to-convert land uses, so expensive minority sources (natural land, high-value crops) were under-priced. The approximation distorted the optimum, not just the reported cost level.
- Several old bugs surfaced. The nonag→ag cost dropped the plantings portion on ag-dominant cells. `write_transition_ag2nonag` double-weighted by the target dvar. Water transitions reported a dollar value under an "ML" label. The report generation crashed with "No objects to concatenate" whenever a category was empty in every year.

**What was found.**
- The rebuilt writes reconcile with the solver to about 1e-7. The −19 % change in reported ag→ag cost splits into −37 % from the method and +27 % more transitioned land in the solution.
- Cost: the model grew to 4.65 M rows x 7.3 M columns (about 2x). Solve time was about 4.9x on the heaviest step and 3.4x over a 7-step run.

**What changed.**
- Source-keyed flow dictionaries are stored per year (`data.delta_dvars_*`). The transition write functions are rebuilt. `_read_concat` was added in `create_report_data.py`.

**Lesson.** A cost approximation that looks like only a level shift in reporting can reshape the optimum when the solver uses it, because it misprices exactly the minority options the optimiser is choosing between.

---

### 2026-07-01 — Layer-by-layer validation of transition costs found a free exit from destocked land

**Question.** Before the solver was switched to per-source transition flows, were the cost builders underneath it right? Checking only the final solve would hide which layer was wrong.

**What was tried.**
- A bottom-up trace in levels, each with its own script, run in all three modes (crisp, blend, exact): L0 source maps, L1 ag → ag cost, L2 ag → non-ag, L3 non-ag → ag, L4 solver input assembly, L5 bound views, L6 cross-mode checks (exact results scattered back to crisp must match bit for bit, and land must be conserved).

**What went wrong or surprised us.**
- The largest bug was in destocked → ag. It was modelled as ag → ag from "Unallocated - natural land". But the transition matrix allows Destocked → Unallocated-modified while it bans Unallocated-natural → Unallocated-modified. The proxy's exclusion zeroed the whole cost column, so about 3,700–4,100 cells could leave destocking for free, releasing their carbon uncharged. Destocking is the only reversible non-ag land use, so this was a live loophole.
- The GHG transition functions sliced cells at a 1e-6 floor while the source map used a 0.01 threshold. Any source with a small fraction crashed on a shape mismatch.
- An assembler called `.astype()` on what had become a dict, which crashed input building in every mode.
- "Blend equals crisp for ag → non-ag" was only true for dryland, single-source cells. It diverged on irrigated cells, on cells mixing two establishment-cost tiers, and on non-ag-dominant cells with some ag.

**What was found.**
- Exact and crisp agree exactly on shared cells, crisp collapses back to the flat array with zero error, and every source above the threshold can stay, so land is conserved.
- The economy scaling factor was identical across modes, so transition costs did not shift the coefficient range.
- Negative base-year shares were barrier round-off (|x| ≤ 6e-8), not a bug.

**What changed.**
- A shared `get_destocked_to_ag_base` uses destocked land's own transition-matrix row, water licence and unmasked carbon release.
- One threshold is used everywhere (the `threshold` parameter was removed from `get_base_dvar_mj_cell_map`), and the stale `.astype` call was removed.

**Lesson.** Validating a cost pipeline one layer at a time, in every mode, catches proxy shortcuts, such as treating one land use as another, that a final "the solve is optimal" check never will.

---

### 2026-07-01 — Layer-by-layer validation of transition costs before wiring the flow solver

**Question.** Before connecting the new per-source flow solver, was the transition-cost data layer correct in all three modes that then existed (crisp, blend, exact)?

**What was tried.**
- A bottom-up validation in seven layers on a saved 2030→2035 checkpoint at RES5, with solver-gate checks at the end of each layer.
- Cross-mode identities: the crisp collapse-back must equal the flat base bit for bit, exact must equal crisp on shared cells, and exact must be close to blend on pure cells.
- A source-keyed transition-emissions dictionary, `flow_ghg_ag2ag`, as the physical twin of the transition cost dictionary.

**What went wrong or surprised us.**
- Threshold mismatch (F1, F3). The exact GHG helpers sliced cells at 1e-6, while the source map used θ = 0.01. Any source with a fraction between the two produced arrays of different lengths (for example 20,931 vs 20,935 cells) and a crash.
- Free exit from Destocked (F2). Destocked → ag was modelled as a transition from unallocated natural land. That transition is prohibited in the transition matrix while Destocked → unallocated modified land is allowed, so the whole cost column (establishment, water and carbon) was zeroed. The move cost $0 on about 4,000 cells, most of which held carbon stock. Destocked is the only reversible non-ag land use, so this was a real way to avoid both the transition cost and the carbon penalty.
- A stale `.astype(np.float32)` on what was now a dictionary crashed `get_input_data` in every mode (F4).
- The exact-mode GHG dispatchers raised an error by design, which blocked the whole input build (F5).

**What was found.**
- With the five fixes, all layers and all solver-gate checks passed, and `get_input_data` completed in exact mode.
- `flow_ghg_ag2ag` reproduced the old target-based account bit for bit in crisp mode. Multiplied by the carbon price and amortised, it matched the GHG component of the flow cost in all three modes.
- Several apparent anomalies were confirmed as benign: base-year negatives of at most 6e-8 are barrier round-off, and the ag → planting transition costs come in two tiers (broadacre vs horticulture).

**What changed.**
- One θ threshold for every cell slice (the `threshold` parameter was removed from `get_base_dvar_mj_cell_map`). A new `get_destocked_to_ag_base` uses Destocked's own transition row and unmasked carbon release. The stale cast was removed. `flow_ghg_ag2ag` was added.

**Lesson.** When one quantity is sliced by a threshold in several places, define the threshold once; two nearly equal cut-offs will eventually disagree on some cell.

---

### 2026-06-29 — Validating and profiling non-ag to ag transition costs across three modes

**Question.** Did the exact (per-source) mode of `get_transition_matrix_nonag2ag` reproduce crisp costs on the cells both modes cover, and did it actually save memory?

**What was tried.**
- 10 tests on a RES5 checkpoint (2045 → 2050): separated vs summed outputs, crisp zero at ag cells, and exact equal to crisp for each non-ag land type.
- Time and memory profiling of the full call in each mode, and of each land use in exact mode.

**What went wrong or surprised us.**
- Blend and crisp totals differed by about 27 %. This looked like a bug but is by design: crisp identifies cells by the integer dominant land use, while blend uses the fractional non-ag shares.
- The exact results for the two carbon-planting belt types differed from crisp by up to 4.0 (in a tolerance of several hundred). This is float32 rounding from scattering into a 3-D array, not a logic error.
- The exact mode helped much less than expected for most land uses. Agroforestry and belt types saved only about 10 % memory with the same wall time, and Destocked saved nothing. Their sub-functions still build full-size intermediate arrays before scattering, even when only 1–5 cells are active.

**What was found.**
- All 10 tests passed.
- The real gain is in the Environmental Plantings family: 0.4 s and +48 MB in exact mode against 8.7 s and +841 MB for the full crisp call (22x faster, 94 % less memory), because it allocates only for its 3,919 active cells.

**What changed.**
- No code change. The remaining full-size intermediates in the agroforestry, belt and Destocked paths were identified as the next optimisation target.

**Lesson.** A sparse interface does not make a function sparse; if it builds full-size intermediates inside, the savings do not appear.

---

### 2026-06-29 — Validating and profiling ag to non-ag transition costs across three modes

**Question.** Did the exact (per-source) mode of `get_transition_matrix_ag2nonag` give the same costs as the crisp mode where they should agree, and which mode was expensive in time and memory?

**What was tried.**
- 13 tests on a RES5 checkpoint (2045 → 2050, 186,648 cells). Separated and summed outputs must agree. Crisp costs must be zero at existing non-ag cells. BECCS must equal Environmental Plantings. For each of the 8 non-ag land types, exact must equal crisp on every active cell.
- Time and peak-memory profiling of every mode and sub-function.

**What went wrong or surprised us.**
- The top-level function failed in exact mode with `separate=False`, because it called `np.array` on a list of dictionaries. The exact return type (a dictionary keyed by source) does not fit the dense array interface.
- Blend totals were about 1.7 % above crisp. This was expected, since the two modes identify cells differently, and it is reported for information only.

**What was found.**
- All 13 tests passed with a maximum difference of exactly 0.0 across 49 active source combinations and 141,494 cells. Unlike the non-ag → ag direction, there were no float32 rounding differences, because each exact result is a 1-D array per source with no scatter into a 3-D array.
- The ag → non-ag direction is already cheap: crisp takes 0.7 s and +12 MB for all 9 land uses, against 8.7 s and +841 MB for non-ag → ag. Blend was the slowest (2.3 s, +121 MB), because it forms a transition-matrix-weighted average over 28 ag land uses into a full-size array. Each exact sub-function allocated almost no memory.
- No cell had two competing dominant sources at that checkpoint, so the exact-vs-crisp comparison was clean.

**What changed.**
- No code change. This established the baseline and flagged the `separate=False` exact path as unsupported.

**Lesson.** Profile each direction separately before optimising, because the same refactor can matter a great deal in one direction and hardly at all in the other.

---

### 2026-06-29 — Auditing the refactored non-ag to ag transition costs against the old code

**Question.** The non-agricultural → agricultural transition costs had been refactored. Did the new crisp version agree with the old implementation, and where it disagreed, which one was right?

**What was tried.**
- The old implementation was inlined into a comparison script, and both versions were run on the same checkpoint (RES5, 2045 → 2050).
- Eight targeted tests, each checking one expected difference or one expected identity (for example, Destocked must be unchanged, and a livestock cost must be zero outside cells that actually hold that livestock agroforestry).
- A per-land-use comparison of total cost.

**What went wrong or surprised us.**
- The old code had three silent errors.
  - Environmental-planting-type land uses returning to irrigated ag were never charged the new irrigation cost.
  - Sheep agroforestry → ag applied sheep livestock costs to every non-ag cell, not only those identified as sheep agroforestry: 391,967 cells carried a spurious cost.
  - The sheep establishment cost was always zero. A mask of the form `(all_sheep_lumap == 0)` was always False because that map was always non-zero.
- The beef path in the old code was already correct, which made the sheep errors easy to miss by comparing the two paths.

**What was found.**
- All 8 tests passed. The new implementation is more correct on each point. Costs rose by about 10.6 % for the planting family (entirely the missing irrigation cost) and by 43–59 % for the agroforestry and carbon-planting belt types (mostly the restored establishment cost). The changes were in direction, not order of magnitude. Destocked was identical (max difference 0.0).

**What changed.**
- The refactored crisp non-ag → ag functions were kept. The livestock component is restricted with a cell mask, sheep establishment goes through the standard ag → ag transition matrices, and irrigated targets are charged `NEW_IRRIG_COST`.

**Lesson.** When you refactor, inline the old code next to the new and write one test per expected difference; a mask that is always False looks just like a working mask until you check that it can ever be true.

---

### 2026-06-26 — Self-consistency tests that found dead cost terms in the non-ag to ag transition functions

**Question.** While adding exact per-source transition costs, we needed to show that the new functions gave the same numbers as the old crisp ones wherever the two should agree. Most of the non-ag to ag functions never ran under the default settings, because those land uses are irreversible. How could we test them at all?

**What was tried.**
- Exact against crisp: for each (from_m, from_j) source, built a synthetic land-use map with every cell set to that source, ran crisp, sliced it at the source's cells and compared component by component.
- Blend against crisp on "pure" cells only, where the two must agree because the weighted average has a single weight.
- For non-ag to ag, wrote a synthetic population (a few hundred plantings and agroforestry cells written over agricultural cells) and loaded a 2050 checkpoint that really held agroforestry. Then ran fixed tests: per-component sum = total, ag cells = 0, a manual formula at chosen cells, and the irrigation set-up cost present only where it should be.

**What went wrong or surprised us.**
- `nan_to_num(a + b + c)` quietly zeroed the water and GHG costs wherever the establishment term was NaN (no cost data for that target). Only the "separate" path, which cleaned each component on its own, kept them.
- Two functions filled an array for agricultural cells and then zeroed those same cells. The establishment cost was always 0.
- One composite zeroed the cells it did not own only in its total path, so separate and total disagreed by about 9e7.
- Putting `lru_cache` on the shared plantings function failed: numpy arrays are not hashable. The function had been called eight times with identical arguments.
- Irrigation set-up cost was never added for non-ag to irrigated ag, because the dryland/irrigated flag was derived from an ag map in which non-ag cells are all False.
- A habitat lookup keyed by integer code was queried by land-use name, so it always returned 0.

**What was found.**
- Once fixed, exact matched crisp exactly (max diff 0) for every source and component, and the non-ag to ag suites passed 19/19. The remaining differences were float32 rounding (about 8 AUD at 1e8).

**What changed.**
- `nan_to_num` is applied to each component before summing. The redundant delegators were removed. The shared result is computed once and reused. Mode dispatchers raise an error on an unknown `TRANSITION_MODE` instead of falling through to blend.

**Lesson.** Code that never runs under the default settings still needs tests. Build a synthetic population that makes it run, and check that separate and total outputs agree.

---

### 2026-06-26 — Exact-mode transition GHG for livestock agroforestry and a three-mode Destocked refactor

**Question.** The non-ag → ag transition costs were being extended to support exact (per-source) mode. How should transition GHG, Destocked reversion and the zeroing of irreversible cells behave in that mode?

**What was tried.**
- `get_sheep_to_ag_base` and `get_beef_to_ag_base` were changed to call the three exact GHG helpers directly in exact mode, instead of building a synthetic land-use map, and to scatter the results into a full (lm, cell, lu) array. Both gained a `base_year` argument, and eight callers were updated.
- `get_destocked_to_ag` was split into `_crisp`, `_blend` and `_exact` variants behind a dispatcher. The variants differ only in how cells are identified: the dominant land-use map, normalised fractional shares, or shares above a threshold.
- We reviewed whether zeroing irreversible non-ag cells (`irrev_mask_r`) was still correct outside crisp mode.
- An 11-test verification harness on a 2050 checkpoint.

**What went wrong or surprised us.**
- In blend and exact modes, zeroing irreversible cells was redundant. The solver charges cost on a flow variable, and the non-ag lower-bound lock already prevents the irreversible share from moving. In crisp mode, the integerised map can assign cost to the free share of an irreversible cell, so the zeroing is still needed there.
- The sheep and beef GHG tests returned zero in both modes. This was correct, not a failure: at that checkpoint those land uses were not in `LU_LVSTK_NATURAL`, so no natural-to-modified emissions applied. A passing zero like this needs its own explanation, or it could hide a broken path.

**What was found.**
- All 11 tests passed.

**What changed.**
- In `luto/economics/non_agricultural/transitions.py`: exact GHG in the sheep and beef base functions, the Destocked three-variant refactor, a consistent five-step comment layout in the blend functions, and `irrev_mask_r` zeroing gated to crisp mode only.

**Lesson.** When a test passes because the value is zero, confirm why it is zero; otherwise a correct result and a path that never ran look the same.

---

### 2026-06-25 — Introducing exact per-source ag to ag transition costs, and an irrigation cost that depended on land use

**Question.** Both existing transition modes lost track of which base-year land use a fraction of a cell came from. Crisp collapsed each cell to its dominant land use, and blend to a weighted average. Could we keep every (from_m, from_j) source separate so the solver could price each one individually?

**What was tried.**
- `get_transition_matrices_ag2ag_exact` returns `{(from_m, from_j): array(lm, source cells, target lu)}`. The cost components are establishment (from the transition matrix), water licence change, new irrigation or de-irrigation, and three transition-GHG terms multiplied by the carbon price.
- A cached helper, `get_base_dvar_mj_cell_map`, provides each source's cells. It is shared by the ag → ag and ag → non-ag code.
- Exact variants of the three GHG transition functions.
- The boolean `BLENDED_TRANSITION_COSTS` was renamed to `TRANSITION_MODE` ('crisp' / 'blend' / 'exact') across settings, solver, input and write code.
- Validation against crisp, using synthetic single-source maps for all 49 source combinations.

**What went wrong or surprised us.**
- The water-licence component matched crisp on only 34–97 % of cells. The cause was an old bug in `get_ag_to_ag_water_delta_matrix`: irrigation setup cost was applied only to the target column equal to the source land use. So dryland wheat → irrigated wheat paid the setup cost, but dryland wheat → irrigated rice did not. Infrastructure cost should not depend on which crop follows. This affected the crisp and blend modes too.
- `get_ghg_lvstk_natural_to_modified_exact` allocated its result with the number of ag-management options (about 10) as its first dimension instead of the number of land-management types (2), causing a shape mismatch at the caller.

**What was found.**
- After both fixes, exact matched crisp for every component across all 49 combinations.

**What changed.**
- In `tools/__init__.py`, the irrigation flag is collapsed over land use to a per-cell boolean and then broadcast across all target land uses. The GHG array shape was corrected. The exact functions, the cell-map helper and `TRANSITION_MODE` were added.

**Lesson.** A cost that is physically independent of some dimension should be computed without that dimension and then broadcast; indexing it along the dimension invites the answer to depend on it.

---

### 2026-06-25 — Exact per-source costs for all ag to non-ag transitions, and a key-type lookup bug

**Question.** The exact transition mode keeps every base-year (lm, lu) source separate. Could it be extended to all ag → non-ag transition costs, and would it reproduce the crisp costs source by source?

**What was tried.**
- An `_exact` variant was added for each of the 8 non-ag land types (Environmental Plantings, Riparian Plantings, Sheep and Beef agroforestry, Carbon Plantings block, Sheep and Beef carbon-planting belts, Destocked). Each returns `{(from_m, from_j): array over that source's cells}`, and each `_from_base_year` dispatcher routes to it. BECCS delegates to Environmental Plantings.
- Every exact function reads one shared, cached cell map, `get_base_dvar_mj_cell_map`, so no function derives its own cell indices.
- Suffixes were normalised to `_crisp` / `_blend` / `_exact`.
- Validation: for each of the 49 source combinations, build a synthetic map where every cell is that source, run the crisp function with components separated, slice to the source's cells, and compare component by component.

**What went wrong or surprised us.**
- The Destocked exact function first gave zero habitat-removal (HCAS) cost for every livestock-natural source. It looked up `BIO_HABITAT_CONTRIBUTION_LOOK_UP` by the land-use name string, but the dictionary is keyed by integer codes, so `.get(name, 0.0)` silently returned the default every time.
- The same latent bug was in the existing blend variant, so HCAS removal cost was silently zero in blend mode as well. It was noted and left out of the scope of this change.

**What was found.**
- After the fix, every exact function matched crisp exactly (maximum difference 0.0) across all 8 land types and 49 combinations.
- Some design choices were confirmed: ag → non-ag lookups in the transition matrix do not apply `TRANS_COST_MULTS`, matching crisp. Establishment and transition costs are amortised, while fencing and irrigation-removal costs are not.

**What changed.**
- The 8 exact functions and updated dispatchers in `luto/economics/non_agricultural/transitions.py`, the integer-key HCAS lookup, and a consistent float32 return from `get_ag_to_ag_water_delta_matrix`.

**Lesson.** `dict.get(key, default)` with a key of the wrong type fails silently; when a lookup unexpectedly returns its default everywhere, check the key type before the data.

---

### 2026-06-24 — Irrigation setup cost was charged only when the target land use matched the old one

**Question.** `get_ag_to_ag_water_delta_matrix` adds a one-off cost for installing irrigation when a cell moves from dryland to irrigated management, and a cost for removing it in the other direction. Was that cost applied to every transition that needs it?

**What was tried.**
- Read the masking logic element by element on a three-land-use example, keeping track of what each array index means.

**What went wrong or surprised us.**
- The mask was `np.where(l_mrj[0], ...)`, with shape (cells, land uses). At position (r, j) that asks "was cell r growing land use j under dryland?", not "was cell r dryland?".
- As a result, dryland wheat moving to irrigated wheat paid the setup cost, but dryland wheat moving to irrigated cotton, or any other irrigated land use, paid nothing. The cheapest way into irrigation was therefore to switch crop at the same time, which is the opposite of what the cost is meant to do.
- The same off-by-meaning mask sat on the de-irrigation cost.
- The code ran without errors and gave plausible numbers. Only reading the array dimensions showed the problem.

**What was found.**
- The condition has to be collapsed over land uses to one flag per cell: `l_mrj[0].any(axis=1, keepdims=True)`. That flag, with shape (cells, 1), broadcasts across every target land use.

**What changed.**
- The setup-cost and removal-cost masks in `luto/tools/__init__.py` now use a per-cell `any` over land uses. Soon afterwards the exact per-source transition model made this implicit: the source's own `from_m` decides whether irrigation costs apply.

**Lesson.** When a boolean mask gates a cost, write down in words what element (r, j) of the mask means; a mask with the right shape can still be asking the wrong question.

---

### 2026-06-23 — Why blended transition costs grew some crops by 200–300 % against crisp costs

**Question.** Two otherwise identical runs, one with `BLENDED_AG_TRANSITION_COSTS = False` (crisp) and one with `True` (blended), ended 2050 with Citrus, Cotton and Summer cereals 180–265 % larger in the blended run. Destocked natural land differed by orders of magnitude. Was the blended formula wrong?

**What was tried.**
- We compared land-use, ag-management and non-ag area tables year by year.
- For the land uses that grew, we found the cells where the blended run had more than 1 ha and the crisp run less than 1 ha. We then compared unit transition costs: crisp = `T_MAT[dominant land use, target]`; blended = the area-weighted mean of `T_MAT[i, target]` over the cell's land-use mix.
- We traced example cells back to the first solve step.

**What went wrong or surprised us.**
- The difference did not start in the transition formula. It started in the initial state. The crisp run built its base map with `get_resfactored_lumap()`, which gives each coarse cell a single land use, and that is often not the majority one (rarer land uses fill their quota first). A cell that was 69 % Citrus in the blended base could be "Unallocated - natural land" in the crisp base.
- That gap then compounds. Citrus in such a cell costs about $14k/ha under blending (most of it is already Citrus), against $58k/ha under crisp. The blended solver converts it. From then on staying costs $0 in the blended run, while the crisp cell still pays the full conversion. The gap widens with every step.

**What was found.**
- Three layers: a mismatched initial state, a cheaper first-step conversion, and then lock-in. Per cell, the realised cost is unit cost × the increase in the fraction, so the crisp solver never pays anything there: it simply never converts.
- The blended result is the more faithful one at coarse resolution. The crisp base map misplaces minority land uses.

**What changed.**
- This fed the decision to represent cells as fractional mixtures and to price transitions per source land use (the later flow-based transition model).

**Lesson.** When two formulations diverge over a trajectory, compare their initial states first; a difference in the starting map can masquerade as a difference in the cost rule.

---

### 2026-06-23 — Blended transition costs exposed a cost discount on destocking mixed grazing cells

**Question.** We compared two RES5 runs that differed only in `BLENDED_TRANSITION_COSTS`. With blending on, some land uses grew far more: Citrus, Cotton and Summer cereals by roughly 200–260 %, and Destocked natural land by about 8,700 %. Which of these were real effects and which were bugs?

**What was tried.**
- We compared area across years, traced blend vs crisp unit transition cost for the top cells of each target land use, and ran a three-layer root cause analysis (base-state mismatch → unit cost → realised cost x change) on individual cells.

**What went wrong or surprised us.**
- The crop increases were real consequences of the representation, not bugs. At RES5 the fractional base keeps, for example, 68 % Citrus + 32 % Sugar in a coarse cell. The crisp map's quota fill labels that same cell "Unallocated natural land". Blended cost to Citrus is 0.68 x $0 + 0.32 x $45,000 ≈ $14,400/ha. Crisp cost is the full $58,210/ha from natural land. So the blend run converts the cell, and from then on pays $0, while crisp never does.
- Destocked combined two effects.
  - One was correct: cells with partial livestock-natural land became eligible. The crisp map had labelled them Beef on modified land and so excluded them.
  - The other was a bug: the blended cost divided by the total ag fraction, not by the eligible livestock-natural fraction. A cell that was 40 % natural grazing paid only 40 % of the unit cost, which drew the solver into large, cheap destocking across rangelands.

**What was found.**
- The per-unit discount factor was eligible fraction / total ag fraction.

**What changed.**
- `get_destocked_from_ag_blended` now builds the eligible fraction in the same loop and divides by it. A 40 % cell now pays the full unit cost on its eligible share. A hard cap stopping the Destocked variable from exceeding the eligible fraction was left for later.

**Lesson.** When a representation change moves a result by orders of magnitude, split the change into its separate mechanisms; one may be a legitimate correction and another a pricing bug hiding behind it.

---

### 2026-06-23 — Blended ag to ag transition costs were discounted by sources that could not make the transition

**Question.** Earlier the same day, the blended Destocked cost was found to be discounted by ineligible land in the denominator. Did the general ag → ag blend have the same flaw?

**What was tried.**
- We read the blend path of `get_transition_matrices_ag2ag_from_base_year`. It sums each source fraction times the source → target cost, then divides by the cell's total ag fraction.
- We sorted the sources that add zero to the numerator into two kinds and asked whether each should count in the denominator.

**What went wrong or surprised us.**
- Yes, the same flaw. Disallowed transitions (NaN in the transition matrix) are turned into 0 by `nan_to_num` before accumulation. They added nothing to the numerator but their full fraction to the denominator, so any target with disallowed sources got an unintended per-unit discount.
- Not every zero is a bug. The self-transition (source equals target) costs $0, not NaN. That is an intended "head start": a cell that already holds some of the target pays less. The fix had to remove one kind of zero and keep the other.

**What was found.**
- The correct denominator is per (cell, target): the sum of source fractions whose transition to that target is allowed. It is one matrix product, `ag_frac_per_lu @ ~isnan(t_ij)`. Self-transitions stay in because their cost is $0, not NaN.
- Most ag → ag transitions are permitted, so the effect is smaller than in the Destocked case.

**What changed.**
- In `luto/economics/agricultural/transitions.py`, the single per-cell denominator was replaced by the per-(cell, target) eligible fraction. The cost of the extra matrix product is negligible.

**Lesson.** In a weighted average, the denominator must include only the terms that could contribute to the numerator; a zero that means "not allowed" and a zero that means "free" need different treatment.

---

### 2026-06-19 — Ag-management abatement exceeded the emissions of the land it was applied to

**Question.** The GHG report showed ag-management options (Precision Agriculture, AgTech EI, Biochar) abating more emissions than their host crops emitted. For winter cereals in 2050, abatement was 4.15 Mt against 1.89 Mt of emissions. How can a management practice remove more than the source emits?

**What was tried.**
- Compared the ag and ag-management GHG CSVs for every crop. 17 land uses had abatement larger than emissions.
- Rebuilt the ag-management GHG effect per option, water supply and emission source from a checkpoint, and matched it to the host crop's decision variables.
- Split each effect by emission scope.
- Removed one component at a time (the scope filter, then biochar's soil-carbon term) and re-counted the land uses that still exceeded their host.

**What went wrong or surprised us.**
- The first reconstruction indexed the ag-management arrays with the option's own land-use position instead of the global land-use index. It gave a harmless-looking 0.11 Mt of abatement, and it took a mapping trace (`am_mrj_to_xr` cross-reference) to get the real 4.15 Mt.
- With `USE_GHG_SCOPE_1 = True`, the host crop's emissions counted only direct soil emissions: 1.89 Mt of a 11.1 Mt full-scope total. The ag-management effects counted every scope. About half of the abatement (2.04 Mt) came from upstream sources, such as chemical and pesticide production, that were never in the base.
- The solver therefore saw these reductions as valid credits against a scope-1-only GHG limit, which over-rewarded the options.
- After a scope filter, biochar still pushed five crops over. Its soil-carbon term is carbon added by the biochar itself, not a reduction of an existing emission, so it is not bounded by the host's emissions.

**What was found.**
- Scope filter only: the overall ratio of abatement to emissions went from 1.80 to 0.95. Excluding biochar's soil carbon as well: 0.67, with no land use exceeding its host.

**What changed.**
- A scope-1 filter for the three options, with biochar split into crop-emission and soil-carbon parts, was committed (`c9e08536`). It was rolled back four days later (`32410b19`); the study does not record why. So the scope consistency of ag-management effects remained an open modelling choice.

**Lesson.** A reduction and the baseline it reduces must be counted over the same emission scopes; check it by asserting that no reduction exceeds its host, per land use.

---

### 2026-06-18 — Blended transition costs made standing still expensive and caused a first-year surge of land-use change

**Question.** Two runs differed only in `BLENDED_AG_TRANSITION_COSTS`. With blending on, the first simulated year showed a large surge of ag → ag transitions. Was this a real response or an artefact?

**What was tried.**
- Traced how the base-year decision variables are built. At RESFACTOR 5 each coarse cell holds the fraction of its 25 fine pixels in each land use, for example 0.36 beef and 0.64 crop.
- Worked through the blended cost for such a cell. The cost of target j is the fraction-weighted cost of every other source moving to j, so beef costs 0.64 × cost(crop → beef) and crop costs 0.36 × cost(beef → crop).
- Evaluated the objective at the status quo (x_new = x_old).

**What went wrong or surprised us.**
- The solver charged transition cost as `t[j] × x_new[j]`, on the whole target allocation. At the status quo the charge was 0.36 × 0.64 × (cost(crop → beef) + cost(beef → crop)), which is greater than 0. There was no zero-cost resting point, so moving the cell to pure crop was cheaper than leaving it alone. Mixed cells were consolidated in year one.
- Crisp mode never showed this. With one dominant land use per cell, staying put costs exactly zero.
- An earlier fix had made the reported transition costs correct (charging only on `clip(x_new − x_old, 0)` in write.py), but the solver still optimised against the wrong signal. The output looked right while the decision was still wrong.
- An obvious shortcut, subtracting `t[j] × x_old[j]` as a constant, fails. The term becomes negative when a land use shrinks, which rewards shrinking.

**What was found.**
- The principle: if a land use stays, its transition cost is zero. The cost belongs on the net increase, max(0, x_new − x_old).
- The LP form: a delta variable D ≥ x_new − x_old with D ≥ 0, charged in the objective. Because D is a cost in a maximisation, the solver drives it to the positive part.
- Integerising the base year also fixes year one, but not later years where the solver's own outputs are fractional.
- The same repeated-charge pattern was flagged for ag → non-ag establishment costs in later years (not fixed at the time).

**What changed.**
- Delta variables for blended ag → ag transition costs were added to the solver (`63c638ce`). This was the first step towards the exact per-source flow model that replaced blending.

**Lesson.** Evaluate your objective at "nothing changes": if staying put costs anything, the optimiser will invent change.

---

### 2026-06-17 — Rebuilding ag to non-ag transition costs from shared cost helpers and fractional land-use weights

**Question.** Each non-agricultural land use (environmental and riparian plantings, agroforestry, carbon plantings, BECCS, destocking) had its own ag to non-ag transition-cost function, and each read a crisp land-use map. Could they share one set of cost helpers and accept fractional base-year land use (blend)?

**What was tried.**
- Converted the functions one cost component at a time (establishment, water, transition, then whole land uses), with a map comparison script for each step.
- Wrote a prototype in which each non-ag land use is an argument dict (establishment cost, proportion, target column in `T_MAT`, irrigation removal, fencing, livestock removal) that drives five generic helpers.
- Compared the prototype with the production functions on both the crisp and the blend path. Added a per-cell "microscope" and scatter plots to explain the largest blend-minus-crisp differences.

**What went wrong or surprised us.**
- The prototype and the originals differed by up to 4 AUD (crisp) and 8 AUD (blend) per cell, on cell costs in the tens of millions. That is float32 rounding (one unit in the last place at that scale), not a logic difference. The tests needed a relative tolerance, not an exact-equality check.
- The largest blend premium did not come from the transition-matrix term. It came from the cost of removing irrigation. Crisp read the cell's dominant water status, so a cell that was 52 % dryland beef and 48 % irrigated sugar paid no irrigation removal cost. Blend charged the 48 %.
- Destocking is a special case. It applies only to livestock-on-natural-land sources, and its habitat-contribution lookup is keyed by integer land-use code, not by name.

**What was found.**
- Blend costs differed from crisp costs across every non-ag land use. Mean absolute differences were about 0.4–0.9 M AUD per cell, and the maximum was about 33 M. Nearly all of it came from real minority land-use shares that crisp ignored.
- For Destocked, the three cost keys in the new form summed exactly to the old combined establishment cost.

**What changed.**
- The ag to non-ag functions took fractional (dvar-based) weights on the blend path. This design was later replaced by exact per-source costs.

**Lesson.** Before an equality test between two float32 cost paths, calculate one unit in the last place at the size of the values being compared.

---

### 2026-06-17 — Looking cell by cell at why blended ag to ag transition costs differ from crisp ones

**Question.** A new "blend" option priced ag to ag transitions as a weighted average over a cell's base-year land-use mix, instead of charging the whole cell at its dominant land use (crisp). The maps of blend minus crisp showed blend cheaper in some farming regions and dearer in others. Was that the intended behaviour or an arithmetic slip?

**What was tried.**
- Mapped the mean cost per target land use, crisp against blend, for 2050 at RES5.
- Drew one crisp-against-blend map, and then one scatter, per target land use, coloured by the source land use.
- Wrote a "microscope" script that took the five dearest and five cheapest blend cells for one target (beef on modified land) and printed every term: source fractions, `T_MAT` rate, weighted numerator, denominator and amortised cost.

**What went wrong or surprised us.**
- The first explanation, "blend dilutes an expensive dominant land use", covered only part of the gap. In several of the top cells the transition-matrix term moved by a few percent, while the total cost moved by tens of millions of dollars. The rest came from other cost terms, mainly water licences.
- One cell with a dominant land use but a total ag fraction of only 0.04 got a very high per-hectare rate after normalisation, because the weighted sum was divided by that tiny fraction.
- Some cells had the same `T_MAT` rate under both methods and still differed, because crisp and blend saw different irrigation status for the same cell.

**What was found.**
- The raw weights summed to the cell's agricultural fraction, not to 1. Cells that were partly non-agricultural were therefore under-charged by that fraction. About 30 % of RES5 cells were affected, and the 95th-percentile correction was about 2.8×.
- Once the weights were normalised, the remaining differences came from the real land-use mix. For example, a crisp "natural land" cell that was 13 % cropping really is cheaper to convert.

**What changed.**
- The blended accumulation is now divided by the cell's (zero-guarded) agricultural fraction. Blend was later replaced by the exact per-source transition model.

**Lesson.** When two costing methods disagree, take the few most extreme cells and print every term of the arithmetic. Aggregate maps can show that there is a gap, but not what causes it.

---

### 2026-06-17 — Charging transition cost on the increase in a land use instead of its whole area

**Question.** The reported ag-to-ag transition cost multiplied the unit cost by the new land-use fraction `dvar_new`. The part of a cell that was already in that land use therefore paid again. How much does charging only the increase, `max(0, dvar_new - dvar_old)`, change the bill, under both the crisp and the blended transition-cost formulations?

**What was tried.**
- We loaded a RESFACTOR 5 checkpoint and computed the transition cost matrices with `get_transition_matrices_ag2ag_from_base_year` for 2030→2035 and 2045→2050.
- For each, we compared the total with and without the delta, under `BLENDED_AG_TRANSITION_COSTS = False` (crisp) and `True` (blended).
- We broke the difference down by target land use and mapped the cells that changed.
- Finally, we compared blended with crisp, both under the delta formulation.

**What went wrong or surprised us.**
- The national total barely moved, with reductions of 0.2–0.9 %, but per land use the error was large. Small, mixed land uses were overcharged by 50–100 % (Plantation fruit, Pears, Apples, Rice). The commodities that dominate the total (winter cereals, sugar) were hardly affected.
- About 27 % of cells were mixed (dominant fraction below 0.99), and the 10th percentile of the dominant fraction was 0.6. Mixing was widespread enough that the crisp assumption "delta ≈ dvar_new" was unsafe.
- One land use (Unallocated - modified land) came out slightly more expensive under the delta. A per-land-use comparison is not guaranteed to move in one direction.

**What was found.**
- Once the double counting was removed, blended and crisp totals differed by only about 0.35 %. At the level of individual land uses, however, blended costs were much higher for some horticulture and intensive crops, and in the later period lower for others.

**What changed.**
- The increase-only (delta) form was adopted as the fix for the double counting, and later comparisons of blended and crisp costs were made on that basis. The same principle carried into the later flow-based transition model, where cost is paid only on land that actually moves.

**Lesson.** Aggregate totals can hide large per-category errors, so validate a cost formula on the small categories as well as the national sum.

---

### 2026-06-17 — Blended transition costs were under-charged on cells that are partly non-agricultural

**Question.** The blended ag → ag transition cost weights each source's cost by its fraction of the cell. Were those weights normalised correctly for cells that also hold non-agricultural land?

**What was tried.**
- We reviewed the accumulation in `get_transition_matrices_ag2ag_from_base_year`: `ag_t_mrj += ag_X_mrj[m, :, j] * cost_from_(m, j)`.
- We measured the effect on a RES5 checkpoint (2045 → 2050, 186,648 cells).
- We prototyped a serial, grouped replacement for the 56-task parallel loop.

**What went wrong or surprised us.**
- For a fully agricultural cell the weights sum to 1. For a cell with any non-ag share they sum to the ag fraction (less than 1), so the "average" cost was scaled down by that fraction. The solver uses these as whole-cell cost coefficients, so every mixed cell looked cheaper to convert than it was.
- 30.5 % of cells were affected, and 13.9 % had an ag fraction below 0.5. The 95th-percentile correction factor was 2.78x, and the maximum about 9x. The affected cells lie along planting and mixed-use boundaries, which are the cells the model most wants to transition.
- The grouped prototype first missed cells whose dominant land use in the map is non-ag but which still hold some ag share. That gave an error of 1.44e8. After fixing the loop to cover every map value, it matched the parallel version to float32 accumulation noise, but it was 6x slower. The inner function always allocates full-size arrays, so 127 small calls cost more than 56 full ones.

**What was found.**
- Dividing the accumulated result by the per-cell ag fraction is exactly equivalent to normalising the weights first, because the fraction is constant across the sum for each cell. So the fix needed no re-run of the parallel tasks.

**What changed.**
- `ag_frac_r_safe` (with a zero guard at `10**-ROUND_DECIMALS`) divides the result in both the separated and summed branches. The parallel loop stays in production. A `cell_idx` argument for the inner function was noted as the way to get a real speed-up.

**Lesson.** A weighted average over a subset of a cell must be normalised by that subset's total, not by the cell's total; check the weights on a mixed cell, not only on a pure one.

---

### 2026-06-09 — Irreversible riparian plantings were shrinking because the solver forgot sub-dominant fractions

**Question.** Riparian Plantings are declared irreversible, yet their area went down between some solve years. How can an irreversible land use shrink?

**What was tried.**
- We compared two runs of the same multi-scenario batch, one before and one after a change to `luto/economics/non_agricultural/transitions.py`.
- We compared areas by land use, ag management and non-ag land use, and the profit trajectories.

**What went wrong or surprised us.**
- Riparian Plantings can take up at most about a third of a cell. Under the crisp (one land use per cell) representation of the time, the cell was always labelled with the land use holding the other two-thirds (for example beef grazing). Each period the solver started riparian again from nothing, so if a third was planted last period, it could plant a quarter this period. Irreversibility was never checked against the sub-dominant fraction.
- The knock-on effect was much bigger than the riparian area itself. Riparian land scores highly for biodiversity, so losing it created a deficit that the model filled with cheap ag-management options (savanna burning, Asparagopsis). Other costly options such as AgTech EI and precision agriculture expanded alongside them.
- A counter-intuitive cost signal: after the fix, ag-management cost went up in some years even though the managed area went down. The old run's large area of near-zero-cost savanna burning had been diluting the average.

**What was found.**
- After the fix, riparian area only grows or holds steady, and the compensating expansion of savanna burning and Asparagopsis disappears.
- Profit is lower in every year once irreversibility is enforced properly. The gap narrows over time as the non-ag land builds up.

**What changed.**
- Non-ag transitions: for every non-reversible non-ag land use, any cell that already holds at least `FEASIBILITY_TOLERANCE` of it must keep at least that fraction (`t_rk[existing >= tol, k] = 1`).

**Lesson.** If a model labels each cell by its dominant use, any rule about a minority use (irreversibility, lock-in) has to be enforced on the actual fraction, or the solver will quietly undo it.

---

### 2026-06-02 — A correct lock-in fix made scenarios infeasible by removing hidden land flexibility

**Question.** After the riparian-planting eviction fix (commit `94971ea`), all six runs in a renewable-energy batch and 11 of 13 runs in a regional biodiversity batch became INFEASIBLE in years between 2020 and 2045. Before the fix they had been optimal. Was the fix wrong?

**What was tried.**
- Built a table of every run's settings and failure year, and grouped the runs by likely cause.
- Checked whether the GBF2 constraint still counted the locked-in plantings. It did, through their lower bound.
- Ran locally at RES5 with `GBF2_TARGET` set to high and then to medium, keeping everything else the same.

**What went wrong or surprised us.**
- GBF2 is a national target and renewables were not spatially excluded from GBF2 cells, so the two targets looked compatible. The conflict only appears over time.
- Not every failure came from the fix. Two runs used a water-stress setting (0.7 or 0.8) that was too tight from 2020, a year where the fix never engages. Two others used a regional non-ag adoption cap (5 % or 10 % per period) that was too slow for the GBF2 ramp.
- Runs with renewables excluded from GBF2 cells failed earlier (2035) than runs without the exclusion (2040–2045).

**What was found.**
- Before the fix, riparian cells were returned to the general pool every year, so the optimiser could re-plan GBF2 restoration annually and move it away from the best renewable sites. That was illegal flexibility.
- After the fix, cheap early restoration in the same states that hold the largest renewable targets is locked in permanently. The rolling horizon has no foresight, so by 2040 the state-level hard renewable targets cannot be met. This is a land-budget infeasibility across the whole problem, with no variable having lb > ub.
- Lowering the GBF2 target to medium (a flat 30 %) solved every year to 2050, while the high target (30 % rising to 50 %) failed at 2040. The objectives were identical in 2020 and 2030, so GBF2 did not bind until the ramp.

**What changed.**
- We kept the fix. The infeasibility is correct model behaviour.
- Options for scenarios: soft renewable or GBF2 constraints, a lower GBF2 target, looser water-stress or adoption-cap settings.

**Lesson.** When a bug fix makes runs infeasible, first ask whether the bug was giving the model flexibility it should never have had. In a myopic rolling horizon, irreversible choices build conflicts over time that no single year shows.

---

### 2026-06-01 — Irreversible riparian plantings were shrinking because the transition matrix evicted them

**Question.** Riparian Plantings (RP) area fell between years even though `NON_AG_LAND_USES_REVERSIBLE['Riparian Plantings'] = False`. The log had repeated "NonAg lb capped" messages with gaps up to 0.3, far larger than the feasibility tolerance that the capping code was meant to absorb. Where was the area going?

**What was tried.**
- Traced `get_lower_bound_non_agricultural_matrices`. It sets each lower bound to the previous year's share and then caps it at the upper bound from `get_to_non_ag_exclude_matrices`.
- Exported every capped cell with its UB, its transition flag and the land use that dominates the cell.
- Tried a fix on the lower bound only.
- Checked the other irreversible non-ag land uses for the same effect.

**What went wrong or surprised us.**
- None of the capped cells came from tolerance overrun. In every one the transition flag was 0, so the UB was 0.
- A fix on the lower bound alone did nothing. The UB also decides whether a variable is created at all, so a cell with UB = 0 got no variable and its share quietly became 0.

**What was found.**
- The UB is built from the cell's dominant land use to RP in the transition matrix. `T_MAT[EP -> RP]` is NaN (not allowed), while `T_MAT[RP -> RP]` is allowed.
- `RP_PROPORTION` is at most 0.39 of a cell, so RP can never be a cell's dominant land use. Its lookup therefore always uses another land use and is almost always blocked, and every RP cell was evicted every year.
- The transition matrix is meant to control new allocations, not existing ones.
- Pre-fix losses from 2020 to 2050, in dvar-share units: RP 61.2, Environmental Plantings 1.07, the others below 0.03. RP was hit about 57 times harder than the next land use.

**What changed.**
- `get_to_non_ag_exclude_matrices` gained `existing_dvars_rk`. Cells that already hold an irreversible non-ag share bypass the matrix, which fixes both the UB and the capped LB. This was commit `94971ea`; the next day's refactor separated UB and LB more cleanly.
- A verification script showed RP loss falling from 0.9–24.9 per step to 0. The capped gaps left over were about 3e-8, which is float32 rounding.

**Lesson.** A rule that gates transitions by a cell's dominant land use breaks for land uses that can never dominate a cell. Keep "may this be added" (upper bound) separate from "must this be kept" (lower bound).
