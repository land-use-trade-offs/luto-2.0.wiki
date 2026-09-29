# How the Model Works

Each simulation step, from one year in `SIM_YEARS` to the next (annual, 5-yearly or any other spacing), is one linear program: starting from the land use of the previous step, choose the land use of the next step that maximises profit (or minimises cost) while every constraint holds.

```
load_data()                 input/ → Data: spatial layers, economics inputs, targets
  └─ for each step (base year → target year):
       get_cols(...)         the decision variables (columns)
       get_row_inputs(...)   every coefficient and target, from the economics modules
       get_rows(...)         the constraints: one sparse matrix A and a row table
       bound check           every row tested against the variable bounds; can stop the year
       get_obj(...)          the objective coefficient of every variable
       LutoSolver(...)       Gurobi: maximise obj · x subject to A · x (≤ = ≥) rhs
       post_solve / store    the solution back into maps; production and GHG recorded
  └─ write_outputs()        NetCDF, CSV and the HTML report
```

The code is in `luto/simulation.py` (the loop), `luto/data.py` (inputs), `luto/economics/` (costs, revenues, yields, emissions, water, biodiversity per land use), and `luto/solvers/` (the model).

## The decision variables

Every variable is a **share of a cell** between 0 and 1. There are six blocks:

| Block | A variable is … |
|---|---|
| `ag` | the share of a cell under an agricultural land use with dryland or irrigated management |
| `nonag` | the share under a non-agricultural land use |
| `am` | the share of an agricultural land use that also carries a management option (Asparagopsis, biochar, solar, …). It can't exceed its host's share |
| `ag2ag`, `ag2nonag`, `nonag2ag` | a **transition**: land that moves from one land use it held in the base year to another |

All variables are held in one long table, with one row per variable. Its fields say what each variable is: `block`, `m` (dry / irrigated), `j` (agricultural land use), `k` (non-agricultural land use), `am_idx` (the option), `from_m` / `from_j` / `from_k` (where a transition comes from), `cell`, and the bounds. A variable is created only where its upper bound is above zero. A land use that's infeasible in a cell, or can't be reached from what the cell holds, gets no variable there.

## How land moves: the exact transition model

Every nonzero share a cell held in the base year is a **source**. Land can leave a source only along the transitions allowed from it (the transition matrix, no-go areas, irreversibility), and each unit that moves pays its transition cost and emissions. Two families of rows tie this together:

- **Node balance.** A land use's new share = what it held + what flows in − what flows out.
- **Source cap.** What flows out of a source can't exceed what it held.

Summed over a cell, the node-balance rows keep the cell's total fixed, so land is neither created nor lost. Because every source has its own transition variables, only land that actually moves is charged; land that stays pays nothing.

Irreversible land uses (the plantings, solar, wind) get a lower bound equal to what they held, so they can grow but not shrink.

## The constraints

| Family | One row per … | What it enforces |
|---|---|---|
| Demand | commodity (and bound) | production within `DEMAND_BOUNDS` × demand |
| GHG | the whole country | net emissions (land use, management, non-ag sequestration, transitions, off-land) ≤ the pathway's limit |
| GBF2 / GBF3 / GBF4 SNES / ECNES / GBF8 | target (and region) | biodiversity score ≥ target (see [[Biodiversity Targets]]) |
| Water | water region | net water yield ≥ the region's limit |
| Renewables | state and type | new generation ≥ target − existing |
| Ag-management adoption | option and land use | area under the option ≤ its adoption limit × the land use's area |
| Regional adoption | region and land use (optional) | area ≤ the regional cap |
| Ag-management link | management variable | management share ≤ its host land use's share |
| Renewable ceiling | cell with existing capacity | new capacity ≤ the space left |
| Source cap, node balance | source, land-use node | the transition flows above |

Every constraint is hard. The families are built in `luto/solvers/row_builder.py`, one function each (`get_demand`, `get_ghg`, `get_GBF2`, …, `get_node_balance_ag`).

## How the model is built

Earlier versions built the model with nested loops, creating Gurobi variables and constraints one at a time. LUTO2 now builds it **as arrays**:

1. `get_cols` builds the variable table.
2. Each constraint family computes its rows as one block of a scipy sparse matrix, with a table of row metadata (target, sense, name, and labels such as region, species or commodity).
3. The blocks are stacked into one matrix `A` and one row table.
4. Gurobi receives them in a single `addMVar` and a single `addMConstr`.

This is several times faster (at RES5, formulating a year dropped from about 200 s to about 35 s), uses less memory, and leaves a complete, queryable description of the model: every row and column, with labels, available without asking Gurobi.

Coefficients are handled in three ways:
- **Raw.** Coefficients reach the solver in their natural units (float32).
- **Rescaled.** Each target row is rescaled so its largest coefficient and its target land around `RESCALE_FACTOR` (1e3).
- **Dropped.** Entries below `SOLVER_COEFF_MIN` (1e-4) are dropped before and after the rescale.

The rescale factor of each row is kept, so shadow prices are converted back to real units exactly.

## Other solving engines (in progress)

We're working on letting a run solve with engines other than Gurobi:

| Engine | What it is | Why it's useful for LUTO |
|---|---|---|
| **IBM CPLEX** | A commercial LP / MIP solver on the CPU (the engine the original LUTO used) | A second commercial engine: a cross-check on Gurobi's answers and numerics, and an option where a CPLEX licence is available instead of a Gurobi one |
| **NVIDIA cuOpt** | An open-source, GPU-accelerated optimisation engine | Its GPU barrier solves a RESFACTOR 5 year about three times faster than Gurobi when no GBF8 targets are set. Its first-order method (PDLP) is meant to scale to very large models, such as full-resolution years, at a looser precision |

The array build is what makes this practical. Each year's model reaches the solver as plain arrays:
- the variable table (bounds)
- one scipy sparse matrix `A`
- the row table (targets and senses)
- the objective vector

A new engine therefore needs only a small adapter in `luto/solvers/solver.py`. Everything that builds the model (`col_builder`, `row_builder`, `row_bounds`) and reads the solution back (`post_solve`) stays the same. The `.mps` file saved before every solve also loads directly in other engines, which is how their results are compared with Gurobi's.

Status: Gurobi is still the only engine a run uses. There's no engine setting yet, and the `cplex` / `docplex` packages in `requirements.yml` aren't used by the model.

First benchmark (2026-09-30; one RESFACTOR 5 step, 2010 to 2050, 32 CPU threads and an NVIDIA L40S; details in the [[Research Log|Research-Log-Solver-and-model-building]]):
- **cuOpt's GPU barrier** took 215 to 221 s where Gurobi took 592 to 768 s, on the models without GBF8, using about 14 GB of GPU memory. It runs no crossover, so its solution leaves more small (< 1 %) land-use shares, and its row duals (shadow prices) are not reliable yet. With GBF8 species targets it failed.
- **CPLEX** was 8 % faster than Gurobi without biodiversity targets and 1.5 to 1.9 times slower with them.
- **Gurobi's GPU method (PDHG)** did not converge on any of the models.

So Gurobi stays the engine for production runs; cuOpt is a candidate for fast exploratory runs without GBF8.

## After the solve

`post_solve` scatters the solution back into the cell × land-use arrays. `store_solution` then records the year: its land-use map, the shares, production (computed exactly as the demand rows count it), GHG, and the objective value. The solved year becomes the base of the next step.
