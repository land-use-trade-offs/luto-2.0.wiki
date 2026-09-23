# Biodiversity Targets

LUTO2 can enforce four targets of the Kunming-Montreal Global Biodiversity Framework (GBF):

| Target | What it protects | Setting |
|---|---|---|
| **GBF2** | Restoration of priority degraded land | `GBF2_TARGET` (default `'high'`) |
| **GBF3** | Native vegetation groups (NVIS), nationally, per NRM region or per IBRA bioregion | `GBF3_NVIS_TARGET` (default `'off'`) |
| **GBF4** | EPBC-listed threatened species (SNES) and ecological communities (ECNES) | `GBF4_TARGET_SNES`, `GBF4_TARGET_ECNES` (default `'off'`) |
| **GBF8** | Species' climate-suitable habitat under the chosen SSP | `GBF8_TARGET` (default `'off'`) |

All four are hard constraints: every target row must be met, or the year is infeasible.

## How a biodiversity target is scored

Every target has the same form: **Σ over cells of (the target's area in the cell) × (how much of pre-1750 condition the cell's land use retains) × (the share of the cell under that land use) ≥ the target**.

- **The target's area in a cell** depends on the target. For GBF2 it's the cell's hectares inside the priority mask. For GBF3/4/8 it's the hectares of that vegetation group, species or community in the cell (its pre-1750 extent), zeroed outside the target's region.
- **How much a land use retains** is its *biodiversity contribution*, between 0 and 1:
  - Agricultural land uses take it from HCAS habitat-condition percentiles (`HCAS_CONTRIBUTION_PERCENTILE`: `'10'`–`'90'`, `'CSV_DEFINED'` for the hand-set column (the default), or `'AG_UNIFORM'` with `HCAS_AG_UNIFORM_CONTRIBUTION`).
  - Non-agricultural land uses have fixed values: Environmental Plantings 0.8, Riparian Plantings 1.0, Agroforestry 0.6, Carbon Plantings 0.12, Destocked natural land 1.0, BECCS 0 (`BIO_CONTRIBUTION_*`).
  - Agricultural management options change their host land use's contribution.
  - Cells eligible for savanna burning are scaled by `BIO_CONTRIBUTION_LDS = 0.75` under the default late-dry-season fire regime. Early-dry-season savanna burning restores the full value.

Targets are percentages of what could be achieved, interpolated linearly between the key years (2030, 2050, 2100). Before a year is built, the pre-solve bound check tests every target row and names any that can't be reached (see [[Diagnosing Infeasible Years]]).

## GBF2: priority degraded areas

GBF2 asks for at least 30 % of degraded ecosystems to be under restoration by 2030. LUTO targets the **priority** degraded cells: the top `GBF2_PRIORITY_DEGRADED_AREAS_PERCENTAGE_CUT = 15` % of a Zonation conservation performance curve, built on the quality layer `BIO_QUALITY_LAYER` (default `'MNES_likely'`; others include `'Suitability'` over ~10 k species, the SNES / ECNES layers and DCCEEW's `'RHI'`), weighted by connectivity (`CONNECTIVITY_SOURCE`, `CONNECTIVITY_LB`).

The target restores a fraction of the **degradation**, the gap between the priority cells at full pre-1750 condition and their 2010 score:

| `GBF2_TARGET` | 2030 | 2050 | 2100 |
|---|---|---|---|
| `'low'` | 0 % | 0 % | 0 % |
| `'medium'` | 30 % | 30 % | 30 % |
| `'high'` | 30 % | 50 % | 50 % |

So `'high'` requires the 2030 score to be 2010's score plus 30 % of the degradation.

## GBF3: vegetation groups (NVIS)

| Setting | Default | Meaning |
|---|---|---|
| `GBF3_NVIS_TARGET` | `'off'` | `'medium'` (30 % by 2030 and 2050), `'high'` (30 % → 50 %), `'CSV_DEFINED'` (targets from the input CSV; only groups with all targets > 0), or `'SPECIFIED'` (a uniform level per region, below) |
| `GBF3_NVIS_TARGET_CLASS` | `'NVIS_MVG'` | Major vegetation groups (~30) or subgroups `'NVIS_MVS'` (~90) |
| `GBF3_NVIS_REGION_MODE` | `'NRM'` | `'AUSTRALIA'` (national), `'NRM'` (per NRM region) or `'IBRA_REG'` (per IBRA bioregion). There's no separate IBRA setting |
| `GBF3_NVIS_SEL_REGION_TARGETS` | two NRM regions | `{region: {2030: pct, 2050: pct, 2100: pct}}`. The keys select the regions; under `'SPECIFIED'` the values are each region's level. In `'AUSTRALIA'` mode, key it `'AUSTRALIA'` |
| `GBF3_NVIS_MIN_AREA_HA` | `100` | (region, group) pairs with less than this much habitat inside the study area are dropped, since they can't be met |
| `GBF3_NVIS_TARGETS_OVERRIDE` | `{}` | Per-(region, group) `{year: pct}` overrides, applied after the mode's targets |

## GBF4: threatened species and communities (SNES / ECNES)

SNES and ECNES are set up the same way, each with its own settings:

| Setting (SNES; ECNES is the same with `ECNES`) | Default | Meaning |
|---|---|---|
| `GBF4_TARGET_SNES` | `'off'` | `'medium'` / `'high'` (the uniform presets in `GBF4_SNES_TARGETS_DICT`, applied to **every** species), `'CSV_DEFINED'` (CSV targets; only species with a 2030 target > 0), or `'SPECIFIED'` (the CSV_DEFINED species at a uniform level per region) |
| `GBF4_SNES_PRESENCE_CLASS` | `'LIKELY'` | Which distribution to use: `'LIKELY'` or `'LIKELY_AND_MAYBE'` |
| `GBF4_SNES_REGION_MODE` | `'AUSTRALIA'` | `'AUSTRALIA'` or `'NRM'` |
| `GBF4_SNES_SEL_REGION_TARGETS` | two NRM regions | Same form as GBF3's: the keys select regions, and under `'SPECIFIED'` the values are the levels |
| `GBF4_SNES_MIN_AREA_HA` | `100` | Drops (region, species) pairs with too little habitat to meet |
| `GBF4_SNES_TARGETS_OVERRIDE` | `{}` | Per-(region, species) `{year: pct}` overrides |
| `GBF4_SNES_CAP_MARGIN` | `2.0` | SNES targets are capped at each species' attainable level minus this many percentage points, to keep a little slack |

## GBF8: species under climate change

GBF8 targets each species' climate-suitable habitat under the run's SSP, nationally.

| `GBF8_TARGET` | Meaning |
|---|---|
| `'off'` | No GBF8 rows |
| `'medium'` / `'high'` | The presets in `GBF8_TARGETS_DICT` (30/30/30 % and 30/50/50 %) for **every** species in the input CSV, about 10,600. That's a very large constraint set, so expect a much bigger model |
| `'CSV_DEFINED'` | The hand-filled per-species targets in the input CSV; only species with all three years set and > 0 |

## Writing the biodiversity outputs

GBF2 and GBF8 scores are always reported. The per-group, per-species and per-community layers are expensive, so they're opt-in: `WRITE_GBF3_NVIS`, `WRITE_GBF4_SNES` and `WRITE_GBF4_ECNES` each take `'off'`, `'all'` or `'selected'` (only what the run constrained). Writing every SNES species adds hours.

The dual value of every target row, its price in AUD per unit of target, is in `out_<year>/shadow_prices_<year>.csv`. See [[Outputs and the Report]].
