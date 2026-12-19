# Building energy and renovation in Duisburg

**Ajanstan Arukkanchi** · Environment and Energy, Hochschule Rhein-Waal · December 2026

How much space heating could better roofs, walls and windows save near Duisburg Hauptbahnhof? I mapped 170 residential buildings in QGIS, flagged 25 estimates for review and modelled the remaining 145 buildings in Python. They cover 72,012 m² of heated floor area.

[One-page report in German](reports/Duisburg_Sanierungspotenzial.pdf) · [QGIS map](reports/Duisburg_Waermebedarf.pdf) · [Notebook with results](Building_Energy_Assessment.ipynb) · [Excel results](results/Duisburg_Retrofit_Results.xlsx)

## What the model shows

The proposed changes reduce annual space-heating demand by **46.2%** in this sample. Demand per square metre falls from 110.2 to 59.3 kWh/year, calculated from total heat divided by total heated area.

| Annual indicator | Existing | After renovation | Savings |
|---|---:|---:|---:|
| Space heat (MWh) | 7,934.6 | 4,268.9 | 3,665.7 |
| Natural gas (MWh) | 9,334.9 | 5,022.3 | 4,312.6 |
| Variable gas costs (€) | 1,120,185 | 602,674 | 517,511 |
| Direct CO₂ emissions (t) | 1,885.6 | 1,014.5 | 871.1 |

The same illustrative gas boiler supplies both cases at 85% efficiency. I used €0.12 and 0.202 kg CO₂ per kWh of gas. At €0.09–0.15/kWh, annual variable cost savings range from about €388,000 to €647,000. These estimates omit investment, fixed charges and maintenance.

## What I would check first

The five largest estimated savings total 697.4 MWh/year, or 19.0% of the total. The first building in the ranking, identified by the suffix `W4nS`, illustrates the need for a site check. The model estimates 380.6 MWh/year before renovation. The map shows 165.9 MWh/year. Both are estimates. Before recommending work, I would check the floor area, insulation history, actual heating system and energy bills.

The map uses heat estimates from Hotmaps allocated to individual buildings by ETHOS.BUILDA. Ten values below 20 and fifteen above 400 kWh/(m²·year) remain on the map as grey diamonds. These thresholds are a project-specific data check. The savings calculation compares two scenarios from the same Python model.

## Reproduce the results

The repository includes the required data snapshots. Use Python 3.12 and open a terminal in the project folder. On macOS or Linux, run these commands.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab Building_Energy_Assessment.ipynb
```

Run the notebook from top to bottom. After installation, the calculations work offline. Fresh exports go to `generated/`, leaving the submitted files in `results/` unchanged. The notebook checks the map records and heat-loss coefficients against the workbook. Building IDs are case-sensitive.

To explore the [QGIS project](qgis/Duisburg_Gebaeudeanalyse.qgz), keep the `qgis/` and `data/` folders next to each other. The point layer reads [this CSV](data/duisburg_buildings_for_qgis.csv). The OpenStreetMap background needs internet access. The [exported PDF](reports/Duisburg_Waermebedarf.pdf) works offline.

## How the calculation works

For each day in 2025 I used the mean temperature at Duisburg-Baerl, an indoor temperature of 20 °C and internal gains of 2 W/m². I subtracted the gains from heat losses through the envelope and ventilation, set negative values to zero, then multiplied by 24 hours to calculate daily heat. The weather and floor areas stay constant across scenarios.

The [input workbook](data/Duisburg_Retrofit_Inputs.xlsx) documents the geometry, assumptions and U-values. The target uses TABULA variant 003, retaining any better existing component. ETHOS.BUILDA assigns the renovation state statistically. Nine of the 145 buildings show no additional saving. The study excludes hot water and solar gains. It is a screening exercise for one neighbourhood and cannot establish measured consumption, citywide potential or compliance with the GEG.

## Separate reference house

The first two notebook sections examine a 110.2 m² German single-family house built in 1958–1968. The published [IEE Projects TABULA + EPISCOPE](https://www.episcope.eu/) data give 19,804 kWh/year for the existing building and 14,235 and 6,228 kWh/year for two renovation packages. The [chart](results/heating_demand_comparison.png) and [three-row CSV](results/building_energy_results.csv) refer only to this house.

My simplified daily calculation for the same house gives a higher baseline of about 39,966 kWh/year. It uses local weather, selected components, constant heating and ventilation assumptions, and omits solar gains. I use it to compare a gas boiler and a heat pump, with seasonal performance factors from 2.5 to 4.0. The reason for the full difference remains unverified. The Duisburg analysis uses each building's own inputs.

## Sources and scope

Contains information from [ETHOS.BUILDA v8_20240916](https://ethos-builda.fz-juelich.de/api/v8_20240916/swagger/) under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Other sources include IEE Projects TABULA + EPISCOPE (www.episcope.eu), IWU, DWD, Hotmaps and © OpenStreetMap contributors. See [sources, licences and changes](SOURCES.md) for attribution and reuse terms.

AI tools helped with coding, troubleshooting and documentation. The project is a preliminary study. An energy certificate requires a separate assessment.
