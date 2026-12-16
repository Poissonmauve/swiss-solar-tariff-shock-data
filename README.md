# Data for "Two villages, two electricity bills"

Data loaded by URL by the article notebook of Group Giraffe (Daoud, Marie, Jieyu), MGT-499 Data Science and Causal Inference for Sustainability, EPFL: did Switzerland's 2023 electricity price shock push people to install rooftop solar?

The repository holds only what the notebook needs. The notebook reads every file below from `https://raw.githubusercontent.com/Poissonmauve/swiss-solar-tariff-shock-data/main/`. Nothing here needs to be downloaded by hand.

| File | What it is |
|---|---|
| `data/final/solar_panel.csv` | One row per commune and year, 2015-2025: new solar installations, household tariffs, the 2023 tariff increase and the commune characteristics the article uses |
| `data/final/solar_panel_quarterly.csv` | New installations per commune and quarter |
| `data/final/border_pairs.csv` | Pairs of communes that share a border |
| `data/final/communes_map.geojson` | Simplified commune boundaries for the map |
| `data/final/villages_boundaries.geojson` | Exact boundaries of Arni and Oberlunkhofen for Figure 1 (swisstopo swissBOUNDARIES3D 2020) |
| `figures/dag_dagitty.png` | The causal diagram |
| `figures/aerial_villages.jpg` | Aerial photo of Arni and Oberlunkhofen (© swisstopo, SWISSIMAGE) |
| `figures/photo_farm.jpg` | Photo of farm buildings with solar panels (see licence below) |
| `results/feedin_results.csv`, `results/feedin_correlation.csv` | Stored regression results of the feed-in comparison (coefficients only) |

## Sources

All tables are built from public data: SFOE register of electricity production plants (extract of 14 September 2026), ElCom electricity prices per grid operator, FSO census 2000, STATPOP and building statistics, SFOE solar potential of Swiss communes, Federal Tax Administration, Federal Chancellery (votes), swisstopo swissBOUNDARIES3D and postcode directory.

The feed-in tariffs come from VESE's pvtarif database under licence and are **not** in this repository. Only the aggregate regression results are here. *Données des tarifs de rétribution : VESE / pvtarif.ch (http://www.vese.ch, http://www.pvtarif.ch).*

`figures/photo_farm.jpg`: "Barns-with-Solar-Panels.jpg" by GabrielleMerk, Wikimedia Commons (https://commons.wikimedia.org/wiki/File:Barns-with-Solar-Panels.jpg), licence CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Resized to 1920 px wide, otherwise unchanged.

`figures/aerial_villages.jpg`: aerial photo © swisstopo (SWISSIMAGE), Federal Office of Topography, free geodata (https://www.swisstopo.admin.ch/en/terms-of-use-free-geodata-and-geoservices), taken from the swisstopo WMS (wms.geo.admin.ch) and resized.
