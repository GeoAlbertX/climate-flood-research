# Rainfall, urban growth and flood risk in Lagos, Nigeria (1981–2024)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24658035.svg)](https://doi.org/10.5281/zenodo.24658035)

Flooding in Lagos seems to get worse every rainy season, and people usually blame either "heavier rain" or "too much building". I wanted to see what the data actually says. This repository contains three connected studies that look at the question from different sides:

| | Study | Question | Main methods |
|---|---|---|---|
| 1 | [Is the rain changing?](project1_rainfall_trends/README.md) | Has rainfall amount, intensity, seasonality or the size of extreme storms changed between 2005 and 2024? | ETCCDI climate indices, Mann-Kendall, Sen's slope, Pettitt test, Welch and Mann-Whitney tests, Gumbel extreme-value analysis |
| 2 | [Concrete, climate and floods](project2_urban_flood_risk/README.md) | How much of the flood risk comes from urban growth rather than rainfall, and which drainage strategy reduces it most? | SCS Curve Number runoff model, GHSL built-up area, Poisson regression, counterfactual attribution, SuDS scenarios, sensitivity analysis |
| 3 | [Lost wetlands and flood storage](project3_wetland_reclamation/README.md) *(in progress; also in [its own repository](https://github.com/GeoAlbertX/lagos-wetland-reclamation))* | How much wetland, mangrove and lagoon has Lagos reclaimed since 1986, how much flood storage did that remove, and what could remain by 2050? | Random Forest land-cover mapping in Google Earth Engine, accuracy and area estimation, change detection, DEM-based storage volume, land-change modelling |

The first study describes the hazard (the rain). The second turns that rain into runoff and flooding for an urban catchment and tests possible solutions. The third looks at where the city's growth came from: the wetlands, mangroves and lagoon edges that have been filled in, and the flood storage lost with them.

## Main findings

- **Rainfall.** Over 2005–2024, annual rainfall averaged about 1,590 mm with no statistically significant trend in any of the 14 indices, though the heaviest days pointed upwards. A longer check over 1981–2024 with three datasets (ERA5, NASA POWER and the gauge-based CHIRPS) found no trend that all three agree on, either in total rainfall or in the wettest day, so the apparent rise in extremes is unconfirmed. See the [long-record check](project1_rainfall_trends/LONG_RECORD_CHECK.md).
- **Flood risk.** Satellite measurements (GHSL) show two very different Lagoses. Central Lagos was already 57 % built-up in 2005 and has barely changed, so there rainfall explains almost all of the recent change in modelled flooding. In the fast-growing Lekki–Ajah corridor, built-up land rose from 16 % to 26 %, and under the same rain the share that runs off rose by 32 % (p = 0.048), entirely because of new development. In both areas, combining green infrastructure with drain upgrades cut modelled flood volume the most (49–60 %). See the [catchment comparison](project2_urban_flood_risk/CATCHMENT_COMPARISON.md).
- Full numbers, tables and figures are in each study's `results/RESULTS.md`.

## Data

- **Rainfall:** NASA POWER daily precipitation (PRECTOTCORR) for central Lagos (6.52° N, 3.38° E). ERA5 via Open-Meteo can be used as an alternative source.
- **Built-up area:** Global Human Settlement Layer (GHS-BUILT-S R2023A), processed in Google Earth Engine.
- The downloaded rainfall series is saved in `data/raw/` so the results can be reproduced exactly.

## Repository layout

```
config.yaml                    study area, period and model settings
run_all.py                     runs both studies
src/                           shared code (data download, indices, statistics, hydrology, plots)
project1_rainfall_trends/      report, analysis script and results for study 1
project2_urban_flood_risk/     report, analysis script and results for study 2
project3_wetland_reclamation/   research design, literature review and Earth Engine script for study 3
tools/gee_impervious_ghsl.js   Earth Engine script for built-up area
data/                          rainfall data and a template for recorded flood events
tests/test_stats.py            checks of the statistics against worked examples
```

## Running it

You need Python 3.9 or newer.

```bash
git clone https://github.com/GeoAlbertX/climate-flood-research.git
cd climate-flood-research
pip install -r requirements.txt
python tests/test_stats.py
python run_all.py
```

It also runs in Google Colab:

```python
!git clone https://github.com/GeoAlbertX/climate-flood-research.git
%cd climate-flood-research
!pip install -q -r requirements.txt
!python run_all.py
```

`python run_all.py --demo` runs everything on synthetic rainfall, which is useful for checking the code without internet access. Demo outputs go to `results_demo/` folders, are marked "DEMO DATA", and are not part of the findings.

To study another city, change the name and coordinates in `config.yaml`. For study 2, add a catchment under `catchments` with its land area and the built-up fractions measured with the Earth Engine script.

## Limitations

Twenty years is a short record for climate trends, gridded rainfall products underestimate local extremes, and the flood model works at a daily time step for a single lumped catchment. Each report discusses its limitations in more detail.

## Licence

Code is released under the MIT License (see [`LICENSE`](LICENSE)). The data remain under the terms of their providers: NASA POWER, Copernicus/ECMWF ERA5 and the European Commission JRC (GHSL).

## Author

Asikpo A. Albert, BSc Geography. Contact: albertsecurx@gmail.com
