# LUTO2: the Land-Use Trade-Offs model, version 2

LUTO2 is an integrated land-system model for Australia. It finds the spatial arrangement of land use and land management that best meets climate, biodiversity, food and water goals, cell by cell, from the 2010 base year to any year up to 2100: annually, every 5 years (the default, 2020–2050), or any other list of years you choose. Each step is a linear program solved with Gurobi: maximise profit (or minimise cost) subject to demand, emissions, water, biodiversity and renewable-energy targets.

LUTO2 was developed by Deakin University and Climateworks Centre, with research contributions from CSIRO. It underpins Climateworks' Land Use Futures program, and its technical development is led by Professor Brett Bryan (Deakin University). It follows the original LUTO model, which CSIRO developed between 2010 and 2015.

## Start here

| If you want to … | Read |
|---|---|
| Install LUTO2 and get the input data | [[Installation]] |
| Run a simulation, a scenario or a batch of scenarios | [[Running LUTO2]] |
| Choose a scenario: demand, climate, targets, land uses | [[Configuration]] |
| Set biodiversity targets (GBF2, GBF3, GBF4, GBF8) | [[Biodiversity Targets]] |
| Add solar and wind | [[Renewable Energy]] |
| Understand what the model solves and how it is built | [[How the Model Works]] |
| Find and read the results | [[Outputs and the Report]] |
| Work out why a year failed to solve | [[Diagnosing Infeasible Years]] |
| Fix memory, licence or data problems | [[Troubleshooting]] |
| Follow the trial and error behind the model: 130 investigations, what failed and what we learned | [[Research Log]] |

## At a glance

- **Spatial unit:** a grid cell of about 1 km at full resolution (`RESFACTOR = 1`). `RESFACTOR = n` keeps every n-th cell in each direction, so the cell count falls by about n²: `RESFACTOR = 5` gives 186,648 cells.
- **What the model decides:** in every cell, the share of each agricultural land use under dryland or irrigated management, the agricultural management options on top of it (e.g. Asparagopsis, precision agriculture, savanna burning, solar, wind), and the share of each non-agricultural land use (environmental and carbon plantings, agroforestry, destocking, …).
- **How land changes:** land moves from the land uses a cell held in the previous step, along explicit transitions that are charged their cost. Only land that actually moves pays a transition cost.
- **What constrains it:** commodity demand, GHG emissions, water yield per region, biodiversity targets (GBF2/3/4/8), state renewable-energy targets and optional regional adoption caps. Every constraint is hard.
- **What you get:** NetCDF maps and CSV tables for every year, and an interactive HTML report.

## Citation

> Bryan, B.A., Williams, N., Archibald, C.L., de Haan, F., Wang, J., van Schoten, N., Hadjikakou, M., Sanson, J., Zyngier, R., Marcos-Martinez, R., Navarro, J., Gao, L., Aghighi, H., Armstrong, T., Bohl, H., Jaffe, P., Khan, M.S., Moallemi, E.A., Nazari, A., Pan, X., Steyl, D., and Thiruvady, D.R. (2025). The Land-Use Trade-Offs Model Version 2 (LUTO2): an integrated land system model for Australia. Software Collection. https://github.com/land-use-trade-offs/luto-2.0

LUTO2 is free software under the GNU General Public License v3. The stakeholder co-design behind its indicators and solutions is documented in https://doi.org/10.1007/s11625-024-01574-7.

## Contact

- Input data access and general questions: **b.bryan@deakin.edu.au**
- Bugs and feature requests: [GitHub issues](https://github.com/land-use-trade-offs/luto-2.0/issues)
