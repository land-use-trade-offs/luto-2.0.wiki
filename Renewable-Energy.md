# Renewable Energy

LUTO2 can place utility-scale solar and onshore wind on agricultural land to meet state generation targets. Both are modelled as **agricultural management options**: a panel or turbine sits on top of the host land use, which carries on (partly) underneath, so the land keeps producing.

Renewables are **off by default**.

## Turning them on

```python
settings.RENEWABLES_OPTIONS = {'Utility Solar PV': True, 'Onshore Wind': True}
settings.RENEWABLE_TARGET_SCENARIO_TARGETS = 'Gladstone - Core'
settings.RENEWABLE_TARGET_SCENARIO_INPUT_LAYERS = 'step_change'
```

`AG_MANAGEMENTS` takes the two options from `RENEWABLES_OPTIONS` when it's imported, so set this before importing `luto.simulation`.

| Setting | Default | Meaning |
|---|---|---|
| `RENEWABLES_OPTIONS` | both `False` | Which types are available |
| `RENEWABLE_TARGET_SCENARIO_TARGETS` | `'Gladstone - Core'` | The generation targets: `'AEMO 2026 ISP - Accelerated Transition'`, `'AEMO 2026 ISP - Slower Growth'`, `'AEMO 2026 ISP - Step Change'`, `'Gladstone - BESS Sensitivity'`, `'Gladstone - Core'` |
| `RENEWABLE_TARGET_SCENARIO_INPUT_LAYERS` | `'step_change'` | The spatial layers (costs, capacity factors, losses): `'step_change'`, `'accelerated_transition'`, `'ANU_transmission_T3'`, `'ANU_transmission_T5'`, `'ANU_transmission_T10'` |
| `RE_TARGET_LEVEL` | `'STATE'` | The level the targets apply at (only `'STATE'` is supported) |
| `INSTALL_CAPACITY_MW_HA` | per type | Installed capacity per hectare |
| `RENEWABLES_ADOPTION_LIMITS` | 1.0 | The maximum share of compatible land each type may use |
| `EXCLUDE_RENEWABLES_IN_GBF2_MASKED_CELLS` | `True` | Keep renewables off high-biodiversity cells (`RENEWABLE_GBF2_CUT_SOLAR` / `_WIND`, default 20 %) |
| `EXCLUDE_RENEWABLES_IN_EPBC_MNES_MASK` | `True` | Keep renewables off EPBC MNES high-priority cells (`RENEWABLE_EPBC_MNES_CUT_SOLAR` / `_WIND`, default 10 %) |

## What the model does with them

- **Generation.** Each type's yield per cell is capacity (MW/ha) × capacity factor × (1 − distribution loss) × 8,760 h × the cell's area, in MWh.
- **Targets.** There is one row per state and type: generation from new installations must reach the state's target minus the generation of existing capacity. ACT counts towards New South Wales.
- **Existing capacity.** Real-world installations are already in the ground. They reduce each target, limit how much new capacity fits in a cell (a per-cell ceiling), and appear in every report as the land use `'Existing Capacity'`.
- **Economics.** Revenue is electricity (yield × the state's price) plus the host land use's revenue, scaled by the bundle's productivity × revenue factor. Costs are installation (upfront, not amortised) and operation (from the spatial layers), plus the host's costs, scaled by productivity × the O&M multiplier. The biodiversity and water effects come from the renewable bundle inputs. There is no direct on-farm GHG effect; the displacement benefit is accounted for outside LUTO.
- **Irreversible.** Once installed, solar and wind stay (`AG_MANAGEMENTS_REVERSIBLE` is `False` for both).
- **Where they can go.** Solar can go on unallocated modified land, modified-land beef / sheep / dairy, and the cereal, legume and oilseed crops. Wind can go on all of those plus hay, cotton, other non-cereal crops, rice, sugar and vegetables.

## Inputs

| File | Contents |
|---|---|
| `renewable_targets.csv` | Targets by year, state, scenario and product (TWh) |
| `renewable_price_AUD_MWh_solar.csv` / `_wind.csv` | Electricity prices by year and state |
| `renewable_energy_bundle.csv` | Per land use: productivity, revenue and O&M multipliers, biodiversity compatibility, water requirement |
| `renewable_energy_layers_1D.nc` | Spatial layers: installation and operation cost, capacity factor, distribution loss |

## Results

The Renewable view of the report shows generation by state and type, and the area and maps of new and existing capacity. The shadow price of each state target, its marginal cost in AUD/MWh, is in `shadow_prices_<year>.csv` (see [[Outputs and the Report]]).
