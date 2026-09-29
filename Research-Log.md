# Research Log

LUTO2 is the result of a lot of trial and error. This log records it: the questions we asked while building and running the model, what we tried, what went wrong or surprised us, what we found, and what changed in the code as a result. It is meant for anyone who wants to understand *why* LUTO2 works the way it does, not just what the code does today.

It covers 131 investigations from 2026-05-02 to 2026-09-30, drawn from our internal investigation notes and study projects. Client- and project-specific details (names, regions, run labels, scenario results) are left out; what remains is the method, the model behaviour and the lessons.

## How to read an entry

- **Question**: what started the investigation.
- **What was tried**: the experiments and checks, in order.
- **What went wrong or surprised us**: dead ends and wrong hypotheses. Often the most useful part.
- **What was found**: the answer, with the evidence.
- **What changed**: the fix or design change in `luto/` (with the commit, where recorded).
- **Lesson**: one sentence to take away.

Some entries record conclusions that a later entry overturned; they say so. Read a theme page newest first for where things stand, or oldest first for how we got there.

## Themes

| Theme | Entries | About |
|---|---|---|
| [[Solver and model building\|Research-Log-Solver-and-model-building]] | 15 | How the optimisation model is formulated and built: the array path, the column and row tables, gates. |
| [[Transitions and economics\|Research-Log-Transitions-and-economics]] | 33 | How land changes and what it costs: transition costs, blended vs exact models, the fold, GHG of transitions. |
| [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | 23 | Why solves failed or stalled, false infeasibility, bounds, scaling, and how infeasibility was diagnosed. |
| [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | 18 | GBF2/3/4/8 targets and their data: masks, habitat layers, target setting, what binds and why. |
| [[Renewable energy\|Research-Log-Renewable-energy]] | 6 | Solar and wind: inputs, economics, capacity, maps. |
| [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | 18 | Writing outputs and building the report: memory, speed, and reporting correctness. |
| [[Scenario design\|Research-Log-Scenario-design]] | 10 | Designing scenario grids and sweeps so the results can be read cleanly. |
| [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | 8 | Running, resuming, re-writing and comparing runs, locally and on a cluster. |

## All entries, newest first

| Date | Theme | Entry |
|---|---|---|
| 2026-09-30 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Three engines on one step: a GPU barrier that is three times faster, until the species targets arrive |
| 2026-09-22 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Reported production quietly excluded small land-use shares that the solver counted |
| 2026-09-22 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Constraints as a matrix plus a row table, and every reader as a query on that table |
| 2026-09-22 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | A full-trajectory profile after the row-table work: faster build, but the memory peak moved |
| 2026-09-18 | [[Scenario design\|Research-Log-Scenario-design]] | Stacking biodiversity targets by a pivot rule, and how much of a difference is noise |
| 2026-09-17 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | A readability pass on the model builder: one mask per block, and a pair of handles for every subset |
| 2026-09-16 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | How the GBF2 target responds across mask cut and target level, and a first reading that was wrong |
| 2026-09-16 | [[Renewable energy\|Research-Log-Renewable-energy]] | An audit of every renewable energy input, and five things it turned up |
| 2026-09-15 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | What changed when transition costs stopped assuming one land use per cell |
| 2026-09-15 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | What Gurobi's presolve throws away, and the same model file on a second engine |
| 2026-09-15 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | Solving and evaluating on the cluster, and bringing back only small artefacts |
| 2026-09-15 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | Keeping an explainer deck honest with a register that fails when its sources change |
| 2026-09-11 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Which infeasible biodiversity targets single-row bounds can prove, and which they cannot |
| 2026-09-11 | [[Renewable energy\|Research-Log-Renewable-energy]] | Solar and wind kept their host's full farm margin on land that no longer produced |
| 2026-09-11 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Keeping constraint families as plain sections instead of shared abstractions |
| 2026-09-11 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Classifying every constraint row before the solver runs, using bound arithmetic alone |
| 2026-09-10 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Rechunking the GBF8 species cache so random subsets read fast |
| 2026-09-08 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Turning seven column blocks into one long table without changing a single coefficient |
| 2026-09-08 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Removing the sliver fold and keeping only the exact per-source transition model |
| 2026-09-08 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | A census and three gates before deleting the transition fold |
| 2026-09-03 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Variables, transition flows and the objective moved to the array path |
| 2026-09-03 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | About one in nine GBF8 species is not native to Australia |
| 2026-09-02 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Moving constraint families to array-built rows, one family at a time, with bitwise gates |
| 2026-08-27 | [[Scenario design\|Research-Log-Scenario-design]] | Changing the climate while holding demand fixed, and the water floors that made it infeasible |
| 2026-08-27 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | A regional non-agricultural cap ladder: the wrong area base, then numerical breakdown |
| 2026-08-26 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Overlap between the GBF2 priority mask and the EPBC renewable-exclusion mask |
| 2026-08-26 | [[Scenario design\|Research-Log-Scenario-design]] | From a factorial grid to response curves around one key run |
| 2026-08-26 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | Everything that went wrong submitting a few hundred runs in one day |
| 2026-08-21 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | What LUTO's input layers look like when mapped for a region |
| 2026-08-17 | [[Scenario design\|Research-Log-Scenario-design]] | Building historical and future FullCAM inputs for tree-planting carbon |
| 2026-08-14 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | The pre-solve IIS diagnosis did not scale to national-scope runs |
| 2026-08-14 | [[Renewable energy\|Research-Log-Renewable-energy]] | Auditing the renewable-energy inputs from raw data to solver |
| 2026-08-13 | [[Renewable energy\|Research-Log-Renewable-energy]] | Reading the renewable output layers, and why a small MWh cutoff is needed for maps |
| 2026-08-13 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | National-scope species and GBF8 constraints were never built because of a case-sensitive region name |
| 2026-08-13 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Every SSP5 run stopped at 2045 because the input demand went negative |
| 2026-08-12 | [[Scenario design\|Research-Log-Scenario-design]] | Redesigning a growing scenario grid as a full factorial, and the settings traps that came with it |
| 2026-08-10 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Why we decided to build the Gurobi model as one sparse matrix, and which numerical fears did not hold up |
| 2026-08-10 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Triage of failures in a land-budget scenario grid, with one-difference probe runs |
| 2026-08-10 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Stalled solves fixed by including transition-flow rows in the infeasibility diagnosis |
| 2026-08-10 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | A model "reduction" that built a different model, and the convincing IIS it produced |
| 2026-08-09 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Extending the dust cut to every output layer, and a regression the summary statistics hid |
| 2026-08-09 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Barrier dust made renewables appear on a third of the map |
| 2026-08-06 | [[Renewable energy\|Research-Log-Renewable-energy]] | What the renewable capex input contains and what a run actually pays per MW |
| 2026-08-06 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Irreversible land use makes a biodiversity target unreachable, and Gurobi stalls instead of saying so |
| 2026-08-05 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Comparing two biodiversity-quality layers as the basis of the GBF2 target |
| 2026-08-05 | [[Scenario design\|Research-Log-Scenario-design]] | A constraint-ladder grid for testing regional land budgets on biodiversity plans |
| 2026-07-31 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Decomposing the objective gap between the crisp and transition-flow models |
| 2026-07-30 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | The crisp model never charged irrigation setup when the land use also changed |
| 2026-07-30 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | The coarse-resolution land-use map over-labelled every land use through its gap fill |
| 2026-07-28 | [[Renewable energy\|Research-Log-Renewable-energy]] | Recovering installed MW from reported MWh without an aggregation bias |
| 2026-07-28 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Explaining a planting map layer by layer, and why correlations understate the drivers |
| 2026-07-26 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Why some species targets never bind, and a raised target that changed nothing |
| 2026-07-23 | [[Scenario design\|Research-Log-Scenario-design]] | Adding biodiversity targets one at a time to read each one's pure effect |
| 2026-07-22 | [[Scenario design\|Research-Log-Scenario-design]] | Setting regional species targets by habitat tier, coordinate ascent and a max-min inversion |
| 2026-07-22 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Output writing peaked at 258 GB because of uncapped workers, not copies of the data |
| 2026-07-22 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | Output writing memory scaled with worker count, not with copies of the data object |
| 2026-07-22 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Hours-long Gurobi crossovers in annual runs were mostly fixed by a looser optimality tolerance |
| 2026-07-21 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Tiny coefficients leaking past the coefficient floor through sliver re-expression |
| 2026-07-18 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Two different barrier failures behind "infeasible" species-target runs |
| 2026-07-16 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Large ag-management lower-bound clamps come from sliver folding, not solver tolerance |
| 2026-07-15 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Exporting option-level values to explain why the optimiser chose a land use |
| 2026-07-13 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Simple predictors of where species targets place Environmental Plantings |
| 2026-07-10 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Sweeping the sliver-fold threshold θ, and removing a confounder before comparing |
| 2026-07-10 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Shadow prices, not leave-one-out objective differences, measure what a species target costs |
| 2026-07-10 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Folded slivers were scored at the wrong land use's coefficients, fixed with a second accounting stream |
| 2026-07-10 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Choosing how to correct policy accounting for folded land-use fractions |
| 2026-07-09 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | The fold threshold θ traded solve time for systematic transition-cost bias |
| 2026-07-09 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Finding which species targets are really infeasible, by isolation and cumulative build-up |
| 2026-07-06 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Folding small land-use fractions into the dominant instead of pinning them in place |
| 2026-07-06 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | A bound-clamp warning traced back to an eligibility input that banned land uses already present |
| 2026-07-02 | [[Solver and model building\|Research-Log-Solver-and-model-building]] | Three formulations before the flow-based transition model held: infeasible, unbounded, then min-cost flow |
| 2026-07-02 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Rebuilding transition reports from the solved from-to flows |
| 2026-07-02 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Pricing transitions at the dominant land use distorts the optimum, not just the report |
| 2026-07-02 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Per-source flow transition model finalised and transition reporting rebuilt on its flows |
| 2026-07-01 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Layer-by-layer validation of transition costs found a free exit from destocked land |
| 2026-07-01 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Layer-by-layer validation of transition costs before wiring the flow solver |
| 2026-06-29 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Validating and profiling non-ag to ag transition costs across three modes |
| 2026-06-29 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Validating and profiling ag to non-ag transition costs across three modes |
| 2026-06-29 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Auditing the refactored non-ag to ag transition costs against the old code |
| 2026-06-26 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Self-consistency tests that found dead cost terms in the non-ag to ag transition functions |
| 2026-06-26 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Exact-mode transition GHG for livestock agroforestry and a three-mode Destocked refactor |
| 2026-06-25 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Introducing exact per-source ag to ag transition costs, and an irrigation cost that depended on land use |
| 2026-06-25 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Exact per-source costs for all ag to non-ag transitions, and a key-type lookup bug |
| 2026-06-24 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Irrigation setup cost was charged only when the target land use matched the old one |
| 2026-06-24 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Capping destocking at the livestock-natural share left some coarse cells with no feasible allocation |
| 2026-06-23 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Why blended transition costs grew some crops by 200–300 % against crisp costs |
| 2026-06-23 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Three runtime failures from non-ag upper bounds on coarsened edge cells |
| 2026-06-23 | [[Scenario design\|Research-Log-Scenario-design]] | Regional species targets and regional caps on non-agricultural land conflict only when both are on |
| 2026-06-23 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Blended transition costs exposed a cost discount on destocking mixed grazing cells |
| 2026-06-23 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Blended ag to ag transition costs were discounted by sources that could not make the transition |
| 2026-06-22 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | Regenerating outputs and dashboards for archived runs with newer writer code |
| 2026-06-19 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Ag-management abatement exceeded the emissions of the land it was applied to |
| 2026-06-18 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Blended transition costs made standing still expensive and caused a first-year surge of land-use change |
| 2026-06-18 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Annual and 5-yearly runs report different one-off costs per year but agree over each window |
| 2026-06-17 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Rebuilding ag to non-ag transition costs from shared cost helpers and fractional land-use weights |
| 2026-06-17 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Looking cell by cell at why blended ag to ag transition costs differ from crisp ones |
| 2026-06-17 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Charging transition cost on the increase in a land use instead of its whole area |
| 2026-06-17 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Blended transition costs were under-charged on cells that are partly non-agricultural |
| 2026-06-15 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | One wide-ranging species target filled a region with plantings, and the solver and report used different habitat layers |
| 2026-06-13 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Finding infeasible species targets by adding them one at a time to a model without them |
| 2026-06-12 | [[Scenario design\|Research-Log-Scenario-design]] | Reproducing an older run's settings after the settings themselves had changed |
| 2026-06-12 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | Explaining a changed result by diffing the settings archived with each run |
| 2026-06-12 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Annual-rate outputs were divided by the year gap a second time |
| 2026-06-10 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | A species target on nine cells that barrier could neither satisfy nor prove infeasible |
| 2026-06-09 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Irreversible riparian plantings were shrinking because the solver forgot sub-dominant fractions |
| 2026-06-06 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Retrying runs that barrier wrongly declared infeasible, from their last checkpoint |
| 2026-06-06 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Barrier NUMERIC failures traced to a units bug in a transition cost, after weeks of workarounds |
| 2026-06-05 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Near-degenerate variable bounds and how one locked renewable cell spreads through the model |
| 2026-06-05 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | A lower bound above its upper bound, a relative snap rule, and a wrong root cause |
| 2026-06-04 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | An irreversibility regression in non-ag upper bounds and 889 near-fixed riparian variables |
| 2026-06-03 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Barrier reports infeasible on feasible models after the non-ag lock-in fix |
| 2026-06-03 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Barrier failures traced to degenerate optimal vertices, not coefficient scaling |
| 2026-06-02 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | A correct lock-in fix made scenarios infeasible by removing hidden land flexibility |
| 2026-06-01 | [[Transitions and economics\|Research-Log-Transitions-and-economics]] | Irreversible riparian plantings were shrinking because the transition matrix evicted them |
| 2026-05-30 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Sparse habitat layers inflated about eightfold when coarsened, plus four report bugs |
| 2026-05-30 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Profiling each output writer on its own, and what a 100-species test run hides |
| 2026-05-30 | [[Workflows and HPC\|Research-Log-Workflows-and-HPC]] | Per-year checkpoints so wall-time-killed cluster runs can resume |
| 2026-05-29 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | SNES score writer used about 200 GB at full resolution because of a dense intermediate array |
| 2026-05-29 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Report data build sped up 166 times by replacing many small to_dict calls |
| 2026-05-29 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Chunked biodiversity map layers were invisible to the report pipeline |
| 2026-05-28 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Re-profiling biodiversity writers to set write-stage parallelism |
| 2026-05-27 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | SNES writing took three quarters of an eight-hour run because of 1,552 dask recomputations |
| 2026-05-27 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | A sparse SNES score writer, and the silent axis-order bug in going from xarray to numpy |
| 2026-05-25 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Threading the biodiversity writers is limited by NetCDF, and SNES needs sparse inputs first |
| 2026-05-23 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Precomputing regional habitat scores 67 times faster by leaving xarray groupby |
| 2026-05-22 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Moving biodiversity target coarsening upstream into precomputed CSVs |
| 2026-05-21 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | A memory-budget tier scheduler for the output write phase |
| 2026-05-20 | [[Output writing and reporting\|Research-Log-Output-writing-and-reporting]] | Transition writers 5–6.5 times faster by swapping to_dataframe for a matrix product |
| 2026-05-19 | [[Numerics and infeasibility\|Research-Log-Numerics-and-infeasibility]] | Hard demand constraints and co-produced sheep commodities |
| 2026-05-18 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | A national GBF2 priority cut masks almost all of Tasmania and Victoria |
| 2026-05-02 | [[Biodiversity targets and data\|Research-Log-Biodiversity-targets-and-data]] | Sorting regional species targets that can never be met from targets that fail only at coarse resolution |
