# Research log: Biodiversity targets and data

GBF2/3/4/8 targets and their data: masks, habitat layers, target setting, what binds and why.

18 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-16 | How the GBF2 target responds across mask cut and target level, and a first reading that was wrong |
| 2026-09-11 | Which infeasible biodiversity targets single-row bounds can prove, and which they cannot |
| 2026-09-10 | Rechunking the GBF8 species cache so random subsets read fast |
| 2026-09-03 | About one in nine GBF8 species is not native to Australia |
| 2026-08-26 | Overlap between the GBF2 priority mask and the EPBC renewable-exclusion mask |
| 2026-08-21 | What LUTO's input layers look like when mapped for a region |
| 2026-08-13 | National-scope species and GBF8 constraints were never built because of a case-sensitive region name |
| 2026-08-05 | Comparing two biodiversity-quality layers as the basis of the GBF2 target |
| 2026-07-28 | Explaining a planting map layer by layer, and why correlations understate the drivers |
| 2026-07-26 | Why some species targets never bind, and a raised target that changed nothing |
| 2026-07-13 | Simple predictors of where species targets place Environmental Plantings |
| 2026-07-10 | Shadow prices, not leave-one-out objective differences, measure what a species target costs |
| 2026-06-15 | One wide-ranging species target filled a region with plantings, and the solver and report used different habitat layers |
| 2026-05-30 | Sparse habitat layers inflated about eightfold when coarsened, plus four report bugs |
| 2026-05-23 | Precomputing regional habitat scores 67 times faster by leaving xarray groupby |
| 2026-05-22 | Moving biodiversity target coarsening upstream into precomputed CSVs |
| 2026-05-18 | A national GBF2 priority cut masks almost all of Tasmania and Victoria |
| 2026-05-02 | Sorting regional species targets that can never be met from targets that fail only at coarse resolution |

---

### 2026-09-16 — How the GBF2 target responds across mask cut and target level, and a first reading that was wrong

**Question.** GBF2 has two knobs: the mask cut (`GBF2_PRIORITY_DEGRADED_AREAS_PERCENTAGE_CUT`, how much priority area is in the mask) and the target (the fraction of the degraded gap inside the mask to restore). How do land use, cost and shadow price respond across both?

**What was tried.**
- A grid of 15 cuts x 22 targets plus one no-target origin (331 runs), with GBF2 alone, seven steps to 2050. A 2.5-point step was used only where the curves turn.
- Reading non-agricultural land, profit, and the GBF2 dual in 2030 and 2050 per cell of the grid.

**What went wrong or surprised us.**
- First reading: "below about 20 % of the gap nothing is planted, so the base-year landscape already meets it." That was wrong. The low tranche is met by agricultural management on land that is already natural: HIR on natural grazing land, and early-dry-season savanna burning. Both raise the habitat contribution inside the mask at a real cost. Non-ag land alone understated the land under action.
- Second reading: planted land falls at wide cuts because a wide mask "dilutes" the target. Also wrong. A wide mask holds much more cheap ag-management headroom, and the model spends that before planting anything.
- 19 runs failed with `Numerical trouble encountered` in the barrier. This is a conditioning failure, not a proof of infeasibility. They form a clean diagonal frontier: the wider the mask, the lower the target at which it breaks. The frontier sits where the shadow price reaches about $100 k per habitat hectare, and most failures came in the first target year, which must build the whole restored estate at once.

**What was found.**
- Above the ag-management tranche, land responds linearly to the target, with a slope set by the cut.
- 2030 and 2050 hold the same land once a flat target is built. The years differ in price, not area: the dual is high while the estate is being built and falls sharply once it is only held.
- Cost per unit of priority benefit is set by the cut, not the target, because the mask is binary and the model restores wherever it is cheapest inside it.

**What changed.**
- No model change. The failed runs are recorded and marked; the bound report is the next check for whether any row is provably impossible.

**Lesson.** When a target is met "for free", look at every lever that contributes to it (ag management, not just land-use change) before explaining the result.

---

### 2026-09-11 — Which infeasible biodiversity targets single-row bounds can prove, and which they cannot

**Question.** With a sound pre-solve bound pass in place, how many real infeasibilities does it actually explain, and when is a biodiversity row redundant?

**What was tried.**
- Censuses under several target stacks: 100 random SNES species at 70 % with every other target on (RES5, 2020/2030/2050); GBF8 'high' for all species (RES50); a regional GBF3 + SNES + ECNES 'medium' stack that Gurobi had returned as INF_OR_UNBD; and a GHG-'high' first step that also failed.
- A lock-in census: solve 2010 → 2030 so that plantings accumulate, then classify the 2030 → 2050 rows.

**What went wrong or surprised us.**
- Several models that Gurobi said were infeasible had no single impossible row, over the box or under implied bounds. These were the regional biodiversity stack, the GHG-'high' step, and a GBF8-'medium' first step. The cause lay in rows competing for the same cells, which single-row bounds cannot see.
- A planned census source, a late-year checkpoint from an older batch, would not load: its settings used a GBF4 mode the code no longer had. The lock-ins had to come from a freshly solved step instead.
- A study config asked for a GHG 'medium' level that `GHG_TARGETS_DICT` does not have, although a code comment and a doc listed it.

**What was found.**
- Proved before any model existed: GBF8 'medium' in 2050 is infeasible (15 species impossible over the box, 24 under implied bounds, at RES5), and GBF8 'high' in 2050 has 34 (box) and 110 (implied) impossible species rows out of 8,206 (RES50). Each comes with its shortfall in hectares. Climate-shifted 2050 habitat is what pushes targets past the reachable area. At that size (5.3 B nonzeros) Gurobi could not even load the model.
- Redundancy needs lock-ins. From a solved 2030 base (252 non-ag and 663 ag-management columns locked in), 483 of 4,172 GBF8 rows were redundant for 2050: the locked-in plantings alone met them.
- The SNES rows straddled in every year. The tightest was 1.06× its target under implied bounds, so whether they fit together is a joint question.

**What changed.**
- The report lists every impossible and redundant row; `BOUND_PROP_ON_IMPOSSIBLE = 'stop'` ends a year whose infeasibility is proven. Open items include bounding ag-management columns by their host share, and an elastic/slack diagnosis for competing targets.

**Lesson.** "No single row is impossible" does not mean feasible; treat a bound pass as a fast proof for one-row failures and keep a joint (slack-based) diagnosis for targets that compete for the same land.

---

### 2026-09-10 — Rechunking the GBF8 species cache so random subsets read fast

**Question.** Loading GBF8 species layers raised a dask `PerformanceWarning` ("35 times more chunks"). Selecting a user-defined subset of species was slow. Why, and what cache layout fits random subsets?

**What was tried.**
- Diagnosed two causes. The cache (year × species × cell) was chunked 128 species per chunk, so reading one species decompressed a ~95 MB slab per year at RES5. And the reader selected species in the target CSV's alphabetical order while the file kept taxonomic order, which split 21 read chunks into 727.
- Round 1: rewrote the cache as a single file with one species per chunk.
- Round 2: split the cache into a directory of files of 512 species each (one species per chunk), plus a `manifest.csv` mapping species to file and position. Files are built in parallel with joblib, each via a temp file and atomic rename.
- Gate: old caches moved aside (not overwritten). New files compared bitwise with the old; the new reader compared bitwise with the old reader for a random 500-species subset and for all 10,597 species.

**What went wrong or surprised us.**
- Round 1 was correct but took 711 s to build at RES5 with only ~3 cores busy: one HDF5 file behind one write lock serialises compression.
- At RES20 the rechunk showed no read gain at all, because a 128-species slab there is only 6.7 MB. The problem only shows at fine resolution.
- Reading all species through 21 files is ~20 % slower than through one file (21 opens plus a concatenate).

**What was found.**
- Split cache at RES5: build 184 s (vs 711 s single file), 10.3 GB. A random 500-species read took 5.6 s vs 75.7 s (13× faster); a full read took 111 s vs 89 s. Values bitwise identical.
- The manifest is written last, so its presence marks a complete cache. This is safe when several task runs race to build it.

**What changed.**
- `luto/data.py`: `match_GBF8_bio_layers` builds the split cache (`_match_gbf8_block` per file), and `get_GBF8_bio_layers_by_yr` reads by manifest and restores the selection order.

**Lesson.** Chunk a cache along the axis users subset by, sort the selection into file order before reading, and parallelise compression across files, not within one.

---

### 2026-09-03 — About one in nine GBF8 species is not native to Australia

**Question.** The GBF8 constraint protects habitat suitability for 10,597 species (`BIODIVERSITY_GBF8_TARGET.csv`). Are any of them introduced to Australia? Protecting habitat for an introduced or invasive species would be a perverse outcome of a biodiversity target.

**What was tried.**
- Resolved every name against the GBIF backbone, keeping the accepted name for synonyms so that a species stored under an old name still matches.
- Looked each species up in GRIIS Australia (the national register of introduced and invasive species) and, for plants, in the Australian Plant Census (APC). The APC gives a native or naturalised status per state.
- Classified each species with explicit rules, then corrected them with two small hand-curated tables: 7 synonyms the backbone could not resolve, and 15 status overrides, each with a written reason.

**What went wrong or surprised us.**
- GRIIS over-flags. It lists Australian natives that were translocated within Australia (emu, koala, platypus and the superb lyrebird in Tasmania; several lorikeets and finches elsewhere) as "introduced". The rule had to be that a documented native range anywhere in Australia wins.
- Animals have no APC equivalent. Native animals can only be "presumed native", which is a low risk because GRIIS covers established introduced vertebrates.
- The input list had its own errors: the Cabbage White butterfly (*Pieris rapae*) filed as a plant, the European Greenfinch listed under two names, and 7 bryophyte/charophyte names found in no reference.
- 18 plants are native only to external territories (Christmas, Cocos, Norfolk, Lord Howe) and not to the mainland study area. Whether they count as native there is a judgement call.

**What was found.**
- 1,212 of 10,597 species (11.4 %) are not native: 1,193 plants, 18 birds and the cane toad. GRIIS flags 321 of them as invasive, the largest families being Asteraceae, Poaceae, Fabaceae and Cactaceae. All mammals are native.
- The two plant references agree well: 1,172 species are introduced in both.
- 532 species are native to part of Australia and naturalised elsewhere. They stay in the set.

**What changed.**
- No model code changed in this study. It produced a per-species status table with all evidence columns and a short list of non-native species to act on.

**Lesson.** Before using a large species list as conservation targets, check it against an introduced-species register, and let a documented native range override "introduced" records, because registers also list translocated natives.

---

### 2026-08-26 — Overlap between the GBF2 priority mask and the EPBC renewable-exclusion mask

**Question.** Renewables can be excluded from GBF2 priority degraded areas and from EPBC MNES priority areas. How much do the two masks overlap, and what did a given run actually use?

**What was tried.**
- Read the thresholds from the run's archived `settings.py` rather than from the current defaults.
- Rebuilt both masks with the same logic as `luto/data.py`. GBF2: Zonation rank ≥ the performance-curve value at `GBF2_PRIORITY_DEGRADED_AREAS_PERCENTAGE_CUT`, read from the sheet of the active `BIO_QUALITY_LAYER`. EPBC: rank ≥ the curve value at `RENEWABLE_EPBC_MNES_CUT_*`.
- Wrote one classified GeoTIFF (neither / GBF2 only / EPBC only / both / outside LUTO).

**What went wrong or surprised us.**
- The run did not use the EPBC exclusion at all: `EXCLUDE_RENEWABLES_IN_EPBC_MNES_MASK = False` and cut 0, and cut 0 gives an empty mask. The map needed an explicitly chosen cut.
- The GBF2 mask depends on `BIO_QUALITY_LAYER`: the rank layer and its performance-curve sheet are selected by it, so the same cut percentage gives a different threshold under another quality layer.
- The EPBC prioritisation layer covered only one state (NaN elsewhere). An "intersection" is really an intersection within that state.
- Renewables have their own GBF2 cut (`RENEWABLE_GBF2_CUT_*`), separate from the GBF2 target's cut, so there are two different "GBF2 masks".

**What was found.**
- At full resolution, GBF2 cut 15 and EPBC cut 25: the intersection was about a quarter of the GBF2 cells and about two thirds of the EPBC cells. The EPBC mask sits largely inside the GBF2 priority area where both exist.

**What changed.**
- Nothing in `luto/`; a reusable script with the cut values and quality layer as parameters.

**Lesson.** Before comparing exclusion masks, read the run's own archived settings: a cut of 0 or a disabled flag means the mask was never active, and the quality layer silently changes the threshold.

---

### 2026-08-21 — What LUTO's input layers look like when mapped for a region

**Question.** For supplementary figures on a regional scenario, several input layers (planting carbon rate, planting establishment cost, water regions, base-year land use) were mapped directly from `input/`. What should such maps use so that they match what the model actually sees?

**What was tried.**
- Rebuilt each layer the way `luto.data.Data` does. The 1-D cell vectors are placed into the NLUM mask grid, so there is no reprojection or resampling. Region intersections are cell-wise crosstabs, with no vector overlay.
- Computed the planting carbon rate with the model's formula: (trees + debris) × fire-risk survival × (1 − `RISK_OF_REVERSAL`) + soil, divided by `CARBON_EFFECTS_WINDOW`. The settings are read from `luto.settings` and stamped into the GeoTIFF tags.
- Took colours for land use from the report's own palette dictionaries, so the maps match the report pixel for pixel.

**What went wrong or surprised us.**
- The planting establishment cost looked continuous but takes only four values across the region, and one covers ~70 % of the land. The first map used a continuous ramp clipped at the 98th percentile, which saturated most of the area and implied a gradient that does not exist. It was redrawn as discrete classes.
- Public land (parks, reserves, water) has high carbon potential but can never be planted in LUTO. Including it inflates the regional mean, so it is reported separately.
- The mapped cost is the raw establishment cost: not amortised, and not the full cost of switching, which also includes transition terms. The caption has to say so.
- River regions are almost perfectly nested in drainage divisions (216 of 218 lie within a single division), so one colour hierarchy serves both water-region definitions.
- For a region's water constraints, "% of the river region inside the region" and "% of the region covered by the river region" answer different questions. A small catchment can lie entirely inside a region and still cover only a sliver of it.

**What changed.**
- No change in `luto/`; figure scripts and notes.

**Lesson.** Map an input from the model's own rebuild of it (same grid, formula and settings), and check its value distribution before choosing a continuous colour ramp.

---

### 2026-08-13 — National-scope species and GBF8 constraints were never built because of a case-sensitive region name

**Question.** In a scenario grid, the national-scope runs came out almost identical to the no-target baseline: "national targets are free". The result looked too clean. Was it real?

**What was tried.**
- A shadow-price audit: count the rows of each constraint family in the national runs' dual files and compare with their regional twins.
- We compared profit and production across the national rungs.
- We tested the obvious hypotheses one by one: the targets had been dropped by the infeasibility flow; a write-stage filter; the targets were already met; the data layer produced no targets.
- We read the constraint builders in `solver.py`, from the code version the runs had actually executed.

**What went wrong or surprised us.**
- The national runs had no GBF4 rows at all: zero SNES and zero ECNES, against dozens in the regional twins. Three national rungs (vegetation only, + species, + communities) were the same solved model, identical to the cent.
- Every upstream check passed. The targets existed (68 species, 29 of them short of target). The spatial layers resolved. The solver logged "Adding constraints for biodiversity GBF 4 SNES". Nothing was dropped, and nothing was infeasible.
- The cause was one word. The builders skip the per-cell region mask when the region is the whole country. GBF3 NVIS tested `region == "AUSTRALIA"`, but GBF4 SNES, GBF4 ECNES and GBF8 tested `"Australia"`. The data value is `'AUSTRALIA'`, so those branches were unreachable. Every species fell through to a comparison against NRM names, matched no cell, and was skipped by `ind.size == 0`.
- The run log had said so the whole time: `0 constraint(s) added, 68 skipped`, every year. A docstring in `data.py` repeated the wrong spelling.
- A related trap: region-keyed exclusion lists written with NRM region names match nothing at national scope. So the national run carried more vegetation rows than the regional one, not fewer.

**What was found.**
- Any national-scope run with GBF4 or GBF8 targets had silently carried no such constraints. Regional-scope runs were unaffected, which we confirmed from their own logs.

**What changed.**
- `bd423573`: all four builders use the upper-case sentinel. The fix was checked on the next wave's logs, which showed a non-zero count of added constraints. Region matching was later reworked so that regional masks are compared on the cells.

**Lesson.** When a result is suspiciously clean, count the constraint rows that actually reached the solver, and treat "N skipped" in a log as a possible failure, not bookkeeping.

---

### 2026-08-05 — Comparing two biodiversity-quality layers as the basis of the GBF2 target

**Question.** GBF2 (restore priority degraded areas) ranks cells with a biodiversity-quality layer and takes the top X % as the priority mask. Does changing the layer (`BIO_QUALITY_LAYER` = `SNES_likely` or `RHI`) change the cost of meeting the target, or only which cells are chosen?

**What was tried.**
- A 6-run grid: two layers × `GBF2_PRIORITY_DEGRADED_AREAS_PERCENTAGE_CUT` ∈ {10, 15, 20}, at RES5 from 2020 to 2050, with GBF2 high and hard, and GBF3/4/8 off.
- The write step had been stopped part-way, so all statistics were taken from each run's saved data object (dvars, areas, production, objective split) and stored as small files.
- Compared the two masks (area, overlap, north/south split), then plotted cost against the restoration area actually achieved rather than against the cut label.

**What went wrong or surprised us.**
- The same cut does not mean the same target. Each layer's threshold comes from its own performance curve, so cut 10 selects about 94 Mha under one layer and 67 Mha under the other. A "cut 10 against cut 10" comparison compares two different targets.
- Raw quality scores are on different scales (0–1 and 0–100), so any raw score reads about 100× higher in one arm. Only areas and money can be compared.
- A plotting trap: masking the 2D canvas with `LUMAP_2D_RESFACTORED >= 0` gives about 169 k cells, while `data.MASK` has about 187 k. About 10 % of the model would be silently misaligned. `COORD_ROW_COL_RESFACTORED` is the correct mapping.

**What was found.**
- The two masks agree on only half to two-thirds of the area (Jaccard 0.50–0.66). The disagreement is mostly in the northern savanna.
- At a matched restoration area, the two cost curves nearly coincide: economic value differs by −0.07 % to +0.26 %, and GHG and land conversion overlap. The choice of layer mostly changes what the target is called rather than what it costs. The one consistent shift in land use was less savanna burning under the layer that selects fewer savanna cells.

**What changed.**
- No model change.

**Lesson.** When comparing inputs that set a target through a percentile cut, put the achieved quantity on the axis, not the cut label.

---

### 2026-07-28 — Explaining a planting map layer by layer, and why correlations understate the drivers

**Question.** What decides where the model places Environmental Plantings (EP) when several constraints (a GHG target, species and community targets, the national priority-restoration target) act together?

**What was tried.**
- We correlated candidate drivers with the EP level map: carbon sequestration rate, species richness, convertible land share, biodiversity gain, transition cost, opportunity cost and water.
- A redesign after weak first results:
  - Add the missing drivers.
  - Score each constraint layer's increment against a common baseline (no-biodiversity run → + species → + GBF2), not the combined level.
  - Use partial correlations and a Shapley variance split, so collinear drivers can be separated.
- A saturation check: the share of each cell's available room for EP that is actually used.
- Close-ups of the baseline layer: carbon and transition cost on cells with EP against cells without.

**What went wrong or surprised us.**
- Correlating the EP level mixed the layers. The species signal was real but diluted, because the level map includes the GHG-driven baseline.
- One driver surface was built from the duals of constraints that did not exist in the run being explained (an anachronism). It produced a spurious "carbon versus species" trade-off, which was withdrawn.
- Two drivers were duplicates: the EP upper bound is exactly the non-natural ag fraction, because natural land has no ag-to-EP transition (NaN cost). In the partial correlations they cancelled each other out.
- The carbon relationship was a threshold, not a gradient. Every baseline EP cell was above the median carbon rate, with a hard floor, yet the rank correlation was only +0.41. About 93 % of cells had zero EP, which caps any rank correlation well below 1. The correlation even reversed among the chosen cells, because they were filled to their room ceiling.

**What was found.**
- Each layer passes control to a different driver: carbon (and cheap conversion) for the GHG-only baseline, species richness for the species increment, available convertible room once the national target drains capacity.
- Room use rose from under 10 % to nearly half of the regional capacity. Capacity is a hard ceiling, not a preference.
- For threshold-like drivers, report selection statistics (AUC, the floor, the share of the attainable correlation) instead of the raw correlation.

**What changed.**
- Nothing in `luto/`. The per-cell driver cache and the per-layer method were reused in later scenario analyses.

**Lesson.** Explain each constraint's increment rather than the combined map, only use drivers that exist in the run you are explaining, and do not read a low rank correlation on zero-inflated data as a weak effect.

---

### 2026-07-26 — Why some species targets never bind, and a raised target that changed nothing

**Question.** In a regional scenario batch, raising small-habitat species targets to 95 % left the solution byte-identical. The same targets applied nationally rather than per region produced no extra restoration at all. Why?

**What was tried.**
- We compared each raised-target run with its lower-target twin at 2050, cell by cell.
- We checked the settings each run was actually launched with, and which constraint rows appear in the per-year shadow-price files.
- We compared a no-biodiversity baseline with the national-scope run across the whole country.
- We computed each species' base-year achievement against the target, per region.
- We counted binding species before and after the national priority-restoration target (GBF2) was added.

**What went wrong or surprised us.**
- The 95 % override was present in the settings, but no constraint row existed for those species. At RESFACTOR 5 (about 2,500 ha cells), a species with under 100 ha of modelled habitat was dropped by the constraint build, so the target had nothing to act on.
- Base-year achievement did not explain the national slack. Many national species started below target.
- The explanation was the baseline trajectory. The GHG target alone already planted millions of hectares of EP nationally. A national species target counts habitat gains anywhere in the country, so that GHG-driven planting met the species targets as a by-product. At regional scope the same targets had to be met inside a small region, where baseline planting was far too low, so many of them bound.
- Adding GBF2 made most species targets slack. GBF2 carried by far the largest dual, and its priority-degraded cells overlapped the species' habitat, so the species became free-riders. A couple of species newly bound as GBF2 competed for land.

**What was found.**
- Whether a target binds depends on its scope and on what other constraints already deliver, not only on its level.
- At a given resolution, species whose habitat is smaller than a cell cannot be targeted. Resolution, not target level, is the limit.
- Settings for an archived run must be read from that run's own saved settings file, not from the current repository, whose defaults drift.

**What changed.**
- Nothing in `luto/` from this study. The later automatic minimum-area drop (`GBF4_SNES_MIN_AREA_HA` and its ECNES and NVIS counterparts) now makes the small-habitat exclusion explicit, instead of leaving it to happen silently.

**Lesson.** If raising a target changes nothing, check whether a constraint row was built for it and whether another constraint already satisfies it, before concluding the target is cheap.

---

### 2026-07-13 — Simple predictors of where species targets place Environmental Plantings

**Question.** Can a simple rule, with no LP, reproduce where the model puts Environmental Plantings (EP) to meet regional species targets? And which inputs actually drive the placement?

**What was tried.**
- A greedy set-cover: repeatedly convert the cell that adds the most restoration towards the remaining species deficits, until the model's EP area is used up. We tried it with and without a transition-cost term.
- A one-shot rank-sum of contribution and cost.
- A contribution-only ranking, with no cost term and no iteration.
- Correlating every input layer with the model's 2050 EP map (Pearson and Spearman), then a standardised regression, with the land-use classes split out.

**What went wrong or surprised us.**
- Adding transition cost made the spatial prediction worse. With equal weight in a rank-sum, the correlation fell from about 0.5 to 0.07. Inside the region most candidate cells were cheap modified grazing, so the cost ranking was close to spatially random.
- The iterative greedy (updating deficits after each pick) was worse than a static contribution ranking. Iteration pushed EP out of the dense core where species footprints overlap, which is where the LP keeps it.
- Raw covariance was useless for ranking layers because of their different units. It had to be normalised, and rank correlation was needed to stop outliers dominating.
- Transition-cost layers correlated with EP only because they are functions of land type. They are not independent drivers.

**What was found.**
- Ranking cells by total species contribution alone matched about 80–85 % of the model's EP cells.
- Land type was the dominant spatial driver. EP goes on convertible land (modified grazing, broadacre) and avoids natural land, which cannot become EP. A two-feature score, about 0.65 × convertible land share + 0.35 × species overlap, reached about 90 % precision. Operating margin had almost no spatial signal.
- Cost decides how much a target costs, not which cells get planted, when candidate cells are economically similar.

**What changed.**
- Nothing in `luto/`. The predictor became a quick screening tool for choosing targets before solving.

**Lesson.** Use regression to separate spatial drivers, because correlation alone mixes cause with collinear proxies. Do not assume the cost layer that sets a constraint's price also sets its location.

---

### 2026-07-10 — Shadow prices, not leave-one-out objective differences, measure what a species target costs

**Question.** In a regional scenario with about 80 species targets, which targets actually drive the land-use change (mainly new Environmental Plantings), and what does each one cost?

**What was tried.**
- Scalar predictors: habitat area, target gap, and a gap counting only cells not shared with other species.
- Reading the duals of the SNES rows from a re-solved final year (barrier plus crossover, so the duals are basic and clean).
- Recording duals inline after every accepted solve, instead of saving multi-GB MPS files to re-solve later.
- A leave-one-out batch: 81 full trajectories, each dropping one species from the start. The model is myopic and path-dependent, so removing a row from a late checkpoint would be wrong.
- Leave-one-out costs computed on a regional economy instead of the national one.

**What went wrong or surprised us.**
- Area and gap did not separate binding from slack species. Footprints were almost perfectly nested (every cell shared by 7–20 species; no species had a cell to itself). The species with the largest gaps were slack: they were covered by plantings placed for others.
- Leave-one-out differences were swamped by solver noise. Each species' effect (tens of millions of AUD) sat beneath a national objective of tens of billions with a 1e-2 optimality tolerance. About a quarter of the per-year "costs" were negative, which is impossible for relaxing a hard constraint.
- Restricting to the regional economy helped only for the top two or three species, because path divergence adds its own noise.
- An earlier cost estimate had multiplied the rescaled composite objective by the economy scale, mixing terms with different scales.

**What was found.**
- Only a few of about 40 regional targets had a non-zero dual. A row sitting exactly at its target can still have a zero dual (degenerate), so "slack ≈ 0" is not a binding test.
- Species can be ranked three ways, and the rankings correlate only weakly: by shadow price (what binds), by change in planted area (land reshaped) and by profit (economic cost). The ag-to-EP transition exit premium was the best single cell-level predictor of shadow price.

**What changed.**
- Inline recording of the SNES duals after each solve. This later became `solvers/tools.record_shadow_prices`, written every year.

**Lesson.** To attribute a cost to one constraint in a large LP, read its dual. A difference between two solves carries the solver's tolerance and path noise, which is often larger than the effect.

---

### 2026-06-15 — One wide-ranging species target filled a region with plantings, and the solver and report used different habitat layers

**Question.** In a regional scenario with per-region GBF4 SNES targets, environmental plantings came to cover most of one region by 2050. An earlier run of the same scenario had not done this. Which constraint was driving it?

**What was tried.**
- Re-evaluated every GBF3/GBF4 constraint of the region at 2050 from the stored decision variables, following the solver's own formula, split into ag, ag-management and non-ag contributions.
- Recomputed the same totals with the reporting (write.py) value layers and compared the two.
- Mapped the suspect species' habitat layer against the planting map, and plotted its score and target over 2020–2050. Repeated the analysis on the older run.
- Screened the region's remaining species for other binding targets.

**What went wrong or surprised us.**
- The binding constraint was the White-throated Needletail (*Hirundapus caudacutus*), an aerial, wide-ranging bird. Its "likely" habitat layer covered 755 of the region's 826 cells, and 83 % of those cells ended up with plantings. A species that needs almost no particular land cover drove land-use change across a whole region.
- Its target was met with zero slack in every year. As the contribution of agricultural land fell, non-ag land (plantings) had to make up the difference, from about 20 % of the score in 2020 to over 90 % in 2050.
- The solver and the report disagreed on the same species by about 13 %. The solver's GBF4 layers had been multiplied by `LUMASK`, which zeroes presence outside current ag cells, while the report used raw pre-1750 presence. So the report's scores did not describe the constraint the solver had enforced.

**What was found.**
- After removing `LUMASK`, the solver and report layers were numerically identical for every species and community in the region.
- For this species the region held under 6 % of its national score. A regional percentage target on a species whose habitat is mostly elsewhere can force heavy local change.

**What changed.**
- `LUMASK` was dropped from the resfactored GBF4 SNES/ECNES averages (`c0c750b5`).
- That (region, species) pair was excluded from GBF4 SNES (`85b4a478`). Hand exclusion lists were later replaced by an automatic minimum-area rule (`GBF4_SNES_MIN_AREA_HA`).

**Lesson.** When one land use suddenly dominates a region, recompute each binding constraint from the stored solution with the solver's own layers; one species with a very broad habitat layer can dominate, and the reporting layer may not be the one the solver used.

---

### 2026-05-30 — Sparse habitat layers inflated about eightfold when coarsened, plus four report bugs

**Question.** Several biodiversity numbers in the report looked wrong: target lines appeared where there was no constraint, contribution percentages did not add up, and the national selection was empty. Did these bugs have a common source?

**What was tried.**
- Traced how the fine-resolution habitat layers are averaged into coarse RESFACTOR blocks (`get_resfactored_average_fraction`).
- Followed `Target_by_Percent` and `Relative_Contribution_Percentage` from `write.py` through `create_report_data.py` into the Vue report.

**What went wrong or surprised us.**
- The averaging divided each block's sum by the number of non-zero cells in the block, not by RF². That is harmless for dense layers but badly wrong for sparse ones (NVIS 95 % zero, SNES 99.65 % zero, ECNES 99.6 % zero). A block with 3 habitat cells out of 25 came out about 8 times too high, and the error went into both the solver inputs and the score CSVs.
- `Target_by_Percent` always produced a number, even when no constraint was active, so the report's `.notna()` filter could not tell real targets from empty ones.
- The old contribution percentage divided by the pre-1750 total across all land, so the stacked rows could add up to well above or below 100 %.
- National rows had been dropped to avoid double counting in rankings, which left the national dropdown empty.
- The Vue component checked the SNES metric against a settings key that does not exist, so the SNES metric was always hidden.

**What was found.**
- A sparse layer needs the full block area as its denominator. The fraction of the block that is habitat is what the solver and the scores need.

**What changed.**
- `use_valid_cell_count=False` at all 7 call sites in `data.py` and `write.py` (GBF3 NVIS, GBF4 SNES, GBF4 ECNES).
- `Target_by_Percent` is NaN unless the target score is greater than 0. `Relative_Contribution_Percentage` is now area-weighted score divided by the total regional LUTO area, so Ag + Am + NonAg + Outside adds up to 100 %.
- National rows are kept in the data and excluded only in ranking queries. `Biodiversity.js` now checks `WRITE_SNES`.

**Lesson.** Check every averaging denominator against how sparse the layer is. A choice that is harmless for dense masks can inflate sparse layers several-fold.

---

### 2026-05-23 — Precomputing regional habitat scores 67 times faster by leaving xarray groupby

**Question.** An upstream preprocessing step computes four weighted habitat-area scores for every combination of species or vegetation group, resolution factor (1–10), region level (national, NRM, state, IBRA region, IBRA subregion) and region. That covers about 770 NVIS groups, about 2,055 SNES species and about 400 ECNES communities over 6.96 million cells. Each task took about 5 s however many workers were used. Why?

**What was tried.**
- Synthetic benchmarks of each step: the array multiply, the groupby, the block averaging and the task dispatch.
- Five groupby variants (xarray or pandas, string labels or integer codes).
- Reordering the task loops and changing the parallel backend and thread count.

**What went wrong or surprised us.**
- A single xarray `groupby('region').sum('cell')` took about 3.7 s, even for the national level, which has one group. The cost was fixed overhead, not the aggregation. The original code ran it four times.
- Integer codes barely helped xarray (1.2 times). They only paid off after switching to pandas.
- The NVIS loop recomputed the same coarsened array once per region level, 5 times for each species and resolution factor.
- SNES and ECNES had a sequential first phase of about 42 minutes that coarsened every species before any parallel work started.
- The process backend (loky) pickled hundreds of MB of shared global arrays for every task, which kept tasks at about 5 s.
- More threads were not faster: 8 beat 16, 32 and 128.

**What was found.**
- pandas groupby was 15 times faster than the original, and integer codes via `pd.Categorical` gave another 4.5 times: 13,251 ms down to 197 ms, about 67 times overall.
- Coarsening once per (species, resolution factor) and scoring all region levels in one task gave 19 times.
- A numpy reshape-mean instead of `xr.coarsen` gave 1.2–1.6 times.
- Threads share the globals without copying, and numpy and pandas release the GIL. Memory bandwidth and NUMA effects capped the useful thread count at 8.

**What changed.**
- `compute_region_scores` was rewritten in pandas with categorical region codes.
- Loops were restructured to species, then resolution factor, then all regions. The two-phase SNES/ECNES structure was merged into one parallel loop.
- `get_resfactored_average_fraction` uses a numpy reshape, and the pool uses `prefer='threads'` with 8 workers.

**Lesson.** For millions of cells and many small groupbys, xarray's fixed overhead per call dominates. Use pandas with integer codes, and remember that a process pool pickles every global a task touches.

---

### 2026-05-22 — Moving biodiversity target coarsening upstream into precomputed CSVs

**Question.** LUTO recomputed biodiversity targets (NVIS vegetation groups, SNES species, ECNES communities) at run time in `data.py`, block-averaging full spatial arrays for the current RESFACTOR on every run. That was slow and needed the full-resolution arrays in memory. Could the targets be looked up instead?

**What was tried.**
- The upstream data pipeline was extended to compute every combination of 5 region levels (national, NRM, state, IBRA region, and IBRA subregion for NVIS) and 10 resolution factors (1–10). The results are written straight into the target CSVs with a `resfactor` column.
- Each part of the score is block-averaged at each resolution factor with `get_resfactored_average_fraction`: the species or vegetation fraction, the cell area (multiplied by RF² so the block total is right), the degradation weight inside LUTO, and the natural and non-natural fractions outside LUTO. The work is parallelised with joblib.

**What went wrong or surprised us.**
- Earlier code sampled the centre pixel of each block for some components and averaged others. Mixing the two is inconsistent across resolutions. Averaging every component the same way keeps the pieces consistent at every RF.
- The per-resolution work only paid off once the regional scoring kernel had been made much faster (see the 2026-05-23 entry). Before that, precomputing every combination was too slow to be practical.

**What was found.**
- At run time a target is just a filter, `resfactor == settings.RESFACTOR`. Spatial recomputation such as `_recompute_nvis_targets_at_rf` and the SNES/ECNES NRM loops is no longer needed for targets. The spatial layers are still needed to build constraints.

**What changed.**
- New inputs: `BIODIVERSITY_GBF3_NVIS_SCORES_AND_TARGETS.csv`, `bio_DCCEEW_SNES_target_ALL_REGIONS.csv` and `bio_DCCEEW_ECNES_target_ALL_REGIONS.csv`. The old single-resolution SNES target file is superseded.
- `dataprep.py` and `data.py` were set to read the `_ALL_REGIONS` files and filter by `resfactor`.

**Lesson.** When a derived quantity depends only on configuration values from a small set (resolution factor by region level), precompute every combination once upstream and make run-time code a lookup.

---

### 2026-05-18 — A national GBF2 priority cut masks almost all of Tasmania and Victoria

**Question.** The GBF2 priority-degraded-area mask keeps the top N % of a national Zonation ranking (`GBF2_PRIORITY_DEGRADED_AREAS_PERCENTAGE_CUT`). One threshold applies to the whole country. Does that concentrate the mask in a few states and effectively remove them from productive use, including renewables when `EXCLUDE_RENEWABLES_IN_GBF2_MASKED_CELLS = True`?

**What was tried.**
- Built an exploration tool (layer generator plus an interactive map) that swept the cut from 5 to 50 for two ranking layers (`MNES_likely` and `Suitability`).
- Computed the share of each state's LUTO cells that fall inside the mask at each cut.

**What went wrong or surprised us.**
- Even at a very tight cut of 5, `MNES_likely` masked 80.9 % of Tasmania's cells.
- At the commonly used cut of 30, Tasmania was 99.6 % masked (`MNES_likely`) or 96.9 % (`Suitability`), and Victoria 92.1 %. Queensland and the Northern Territory were only 40–57 % masked.
- Tasmania reached 100 % at cut 40 (`MNES_likely`) or 45 (`Suitability`). All of its roughly 74,000 LUTO cells were then closed to any productive use.
- With renewables excluded from masked cells, Tasmania's whole renewable-feasible area disappears at cut ≥ 40. That is a side-effect of the ranking, not of any renewable target.

**What was found.**
- A national ranking treats all states as one pool. Small states with a dense concentration of highly ranked listed species and communities fill the top of the list, so the mask share differs sharply between states. This is an artefact of ranking nationally rather than a deliberate policy choice.

**What changed.**
- No code change in this entry. The finding documents the behaviour and recommends a per-state cut (the top N % within each state), in the same way GBF3 IBRA targets are applied per bioregion. It also flags that the renewable-exclusion setting amplifies the effect.

**Lesson.** Before applying a national percentile threshold, check how it falls on each region. A single ranking can quietly remove whole jurisdictions from the decision space.

---

### 2026-05-02 — Sorting regional species targets that can never be met from targets that fail only at coarse resolution

**Question.** Runs with per-region targets for vegetation groups (NVIS), threatened species (SNES) and threatened communities (ECNES) in two NRM regions were infeasible at coarse resolution (RESFACTOR 10, about 49,000 cells). Which targets can never be met, and which fail only because of coarsening?

**What was tried.**
- Compared full-resolution and coarsened layers for every (region, item) pair with a target, and checked that coarsening conserves habitat area.
- Flagged a pair as structurally infeasible when it has zero habitat inside the modelled area and the habitat outside that area is below the target share.
- Excluded the one such pair, re-ran, and read the IIS.
- Ran a separate solve for each species and each community at RES5.
- Added an automatic "inside-area habitat ≤ 100 ha" filter, then replaced it with explicit exclusion lists in settings.
- Compared three estimates of the base-year score: the upstream CSV, the coarse solver's own contribution, and the solver's lower bound.

**What went wrong or surprised us.**
- After removing the truly impossible pair, the IIS pointed to a community with plenty of habitat. That target failed only because coarse cells did not provide enough free variables, which is infeasibility caused by resolution rather than by the data.
- An early note said the 100 ha filter excluded no species. That was wrong: 8 species and 1 community fell under it.
- The SNES and ECNES regional loops were missing `* self.LUMASK`, which inflated the coarse layers about 8 times. That made every target look easy to meet and hid genuine infeasibility.
- Even after the LUMASK fix, 41 of 63 constraints (65 %) had a coarse base-year score already below the solver's lower bound. Coarsening conserved total habitat area (ratio within 0.03 %) but smoothed out high-contribution patches, lowering the base-year score by about 17 % on average (ratio range 0.40–1.42).
- Many per-item solves were killed mid-solve, so their feasibility stayed unknown.

**What was found.**
- Three different causes: data (no habitat inside the modelled area, too little outside), resolution (not enough variables once cells are coarsened), and a code bug (missing mask).

**What changed.**
- `luto/data.py`: `* self.LUMASK` added to the SNES and ECNES regional loops.
- Explicit exclusion lists `GBF4_SNES_EXCLUDE_REGION_SPECIES`, `GBF4_ECNES_EXCLUDE_REGION_COMMUNITIES` and `GBF3_NVIS_EXCLUDE_REGION_GROUPS` in settings. These were later replaced by the `*_MIN_AREA_HA` thresholds.

**Lesson.** Before calling a target infeasible, check three things separately: whether the data can support it at all, whether the resolution can support it, and whether the code measures it correctly.
