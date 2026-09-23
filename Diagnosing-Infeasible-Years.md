# Diagnosing Infeasible Years

A year is accepted only when Gurobi reports `OPTIMAL`. If it doesn't, the run stops at that year and keeps every year before it. This page covers how to find out why. Work through the tools in order: each one is cheaper than the next.

## 1. Read the bound report (no solver needed)

Before each year's model is built, `luto/solvers/row_bounds.py` works out the range every constraint row can reach and compares it with the row's target:

1. **Over the variable bounds alone**: every share between its lower and upper bound.
2. **Under the bounds the rows themselves imply.** A cell's shares can't together exceed what the cell holds, and a transition can't move more land than its source holds.

Every row, in every family, gets a verdict:

| Verdict | Meaning | What happens |
|---|---|---|
| `impossible` | No point within the bounds can meet the row | Reported with its **shortfall in real units**. With `BOUND_PROP_ON_IMPOSSIBLE = 'stop'` (the default), the run stops at this year before building a model that couldn't be solved |
| `redundant` | Every point within the bounds meets the row | Reported. Dropped before the build if its family is in `BOUND_PROP_DROP_FAMILIES`; that's exact, and the solution doesn't change |
| `tight` | Met only at the edge of its range: a knife-edge | Reported for the target families |
| `near_redundant`, `straddle` | Nothing proven | Counted in the log |

The results go to `out_<year>/bound_report_<year>.csv`, which is written before the solve, so it exists even for a failed year. There is one line per impossible, redundant or tight row, with:
- `family` and `name`
- the row's labels: `region`, `GBF_target` (the vegetation group, species or community), `GBF4_presence`, `demand_commodity`, `demand_bound`
- `rhs_raw` (the target), `lo_raw` / `hi_raw` (the reachable range) and the same range under the implied bounds
- `best_raw` (how far the target is met at the most favourable point; negative means a shortfall)
- `unit` (ha, ML, tCO2e, t, MWh)

`bound_preflight_<year>.csv` lists variables that no row touches, and any NaN or inverted bounds.

**Typical findings:**
- A species or vegetation-group target set above the habitat left in the study area.
- A biodiversity target that irreversible land (plantings, solar and wind already in place) makes unreachable.
- A water limit below what the region can yield.

The fix is usually the target, not the model: lower it, set `*_MIN_AREA_HA`, or use `*_TARGETS_OVERRIDE` for that one item.

**What it can't see.** The check proves facts about one row at a time. Targets that are each achievable alone but compete for the same cells (several species sharing habitat, a water limit against a planting target) pass it. So "nothing proven" doesn't mean feasible.

## 2. Read the solver status

The run log says which status stopped the year.

| Status | Usually means |
|---|---|
| `INFEASIBLE` | The targets can't all hold together. Go to step 4 |
| `NUMERIC`, or `INFEASIBLE` from barrier only | Numerical trouble, not a real infeasibility. The dual-simplex fallback in `RETRY_PARAMS` often solves it. If not, rerun the year from its checkpoint with different parameters |
| No progress for hours | Often a target that is feasible only on a knife-edge. Check the `tight` rows in the bound report |

## 3. Rerun a year from its checkpoint

With `checkpoint_dir` set, every solved year leaves a `data_<year>.lz4`. Rerunning the same command resumes from the latest one, so you can change settings (`RETRY_PARAMS`, a target) and retry only the failed year. `docs/CLAUDE_SKILL/retry_task_runs.md` in the repository covers both cases: resuming a batch run in place, and rebuilding one from its archive.

## 4. Compute an IIS

When the solver says INFEASIBLE and the bound report doesn't explain it, compute an **Irreducible Infeasible Subsystem**: a minimal set of constraints and bounds that can't hold together.

```python
import gurobipy as gp
m = gp.read('output/<run>/debug_model_<base>_<target>.mps')   # saved before every solve
m.computeIIS()
m.write('debug_model.ilp')
```

Then decode the constraint and variable names into land uses, cells and targets:

```bash
python luto/tools/inspect_iis.py debug_model.ilp
```

The constraint names say what each row is, e.g. `bio_GBF4_SNES_limit_<region>_<species>_<presence>`, `water_yield_limit_<region>`, `demand_lower_[beef_meat]`. The variable names say which block, land use and cell they are. An IIS on a large model can take hours, so run it on a cluster.

## 5. Find which species targets are unreachable

For GBF4 runs with many species, `docs/CLAUDE_SKILL/debug_species_infeasibility.md` builds the model without GBF4, then adds one species target at a time and maximises it. That shows which targets can't be met on the available land, even when all the others are dropped.

## Shadow prices: the other side of the story

When a year *does* solve, `shadow_prices_<year>.csv` gives each target's marginal cost: how much the objective would gain if the target were relaxed by one unit. A very high price on one species, water region or commodity shows what's driving the land-use pattern and costs the most. It's often the same target that makes a harder scenario infeasible.
