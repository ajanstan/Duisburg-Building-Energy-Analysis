# Data sources, processing and reuse

## Building data

This project contains information from [ETHOS.BUILDA v8_20240916](https://ethos-builda.fz-juelich.de/api/v8_20240916/swagger/), Forschungszentrum Jülich. The source database and the derived building database here are available under the [Open Data Commons Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). This notice applies to the ETHOS-derived database in the building tables and result extracts. Individual contents retain their source terms. No blanket licence for the entire project is implied.

The residential query covers the polygon from 6.770 to 6.780° E and 51.420 to 51.430° N in Duisburg. [Source metadata](data/provenance.json) records the API, polygon, source notices and processing definitions. [Per-building provenance](data/provenance.csv) records the field-level source and lineage keys. The project selects 170 records, joins U-values by building type, converts MWh to kWh, divides by heated area, screens rounded intensities and calculates separate renovation scenarios. The original source includes inferred construction years and statistical renovation states. These are building estimates, with no household billing data.

- Geobasis NRW, [3D-Gebäudemodell LoD2 NRW](https://www.opengeodata.nrw.de/produkte/geobasis/3dg/lod2_gml/lod2_gml/), [Datenlizenz Deutschland – Zero 2.0](https://www.govdata.de/dl-de/zero-2-0). ETHOS.BUILDA derives footprints and façade areas.
- Statistische Ämter des Bundes und der Länder, [Zensus 2011, Gebäude im 100-Meter-Gitter](https://www.zensus2011.de/DE/Home/Aktuelles/DemografischeGrunddaten.html), [Datenlizenz Deutschland – Namensnennung 2.0](https://www.govdata.de/dl-de/by-2-0). ETHOS.BUILDA uses census information or model estimates for construction year.
- Pezzutto et al. (2018), Hotmaps, D2.3 WP2 Report, Open Data Set for the EU28. [Heat demand data](https://gitlab.com/hotmaps/heat/heat_res_curr_density/-/tree/master/data), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). ETHOS.BUILDA distributes heat demand among buildings. The map uses this estimate per square metre.
- Basemap © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. The QGIS project requests tiles when opened online. The PDF contains the credited map. The repository has no tile cache.

## Reference buildings

**IEE Projects TABULA + EPISCOPE ([www.episcope.eu](https://www.episcope.eu/))**. IEE Projekt TABULA, [Institut Wohnen und Umwelt](https://www.iwu.de/forschung/gebaeudebestand/tabula/), [project website](https://www.building-typology.eu/). Loga, Stein, Diefenbach and Born (2015), *Deutsche Wohngebäudetypologie*. [Original Appendix C data tables](https://www.iwu.de/fileadmin/tools/tabula/TABULA-Analyses_DE-Typology_DataTables.zip).

The repository uses [three selected rows](data/tabula_house.csv) instead of redistributing the complete IWU workbooks. The house code is `DE.N.SFH.05.Gen.ReEx.001`, variants 001 to 003. In the 2014 workbook snapshot the house energy values come from the ResultData sheet `DE Tables & Charts`, Excel rows 151, 195 and 239, columns J, BI, BL, BP and BR. These correspond to the building variant, area, useful space heat, gas and electricity per square metre. For geometry and component values see the BuildingData sheet `Kopie TABULA Output.Set.1` with the same variant IDs. The project retains the first matching row for each variant. The thermal properties match those in the ResultData sheet `Values Output.Set.1 DE-All`.

The Duisburg workbook uses reference roof, wall and window U-values from that last sheet, matched to each building type and assigned state. The target is variant 003. The scenario does not reduce a component's existing performance. The source tables are distinct from the user-defined indoor temperature, energy prices, efficiencies, investments and emissions factors.

## Weather

Deutscher Wetterdienst, Climate Data Center, [Daily station observations for Germany](https://opendata.dwd.de/climate_environment/CDC/observations_germany/climate/daily/kl/historical/), Duisburg-Baerl station 13670, [DWD terms](https://opendata.dwd.de/climate_environment/CDC/Terms_of_use.pdf), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The workbook selects 365 daily observations for 2025, converts dates and renames TMK to outdoor_temp_C and QN_4 to quality_code. The archive filename used for the snapshot appears in the source metadata. DWD updates historic archive names periodically.
