# J&K 3D Highway GeoAI & Sentinel-1 SAR Surveillance Atlas

**Live 3D Atlas:** [Open Interactive Map](https://owais-geo.github.io/jk-corridor-geoai-sar-audit/) &nbsp;|&nbsp; **Technical Report:** [Open Technical Report (PDF)](./JK_Highway_GeoAI_SAR_Surveillance_Report.pdf)

An independent, cloud-native geospatial audit of **339.7 km** (680 segments at 500 m chainage) across three strategic Himalayan highways in Jammu & Kashmir—**NH-44 (Udhampur–Ramban–Banihal)**, **NH-244 (Batote–Doda–Kishtwar)**, and **Mughal Road (Bafliaz–Peer Ki Gali–Shopian)**. The study pairs 3D WebGL terrain visualization with multi-year Sentinel-2 disturbance tracking (2019–2026), Sentinel-1 SAR geometric observability auditing, and external validation against **103 documented NASA COOLR highway landslides**.

![Operational Highway Surveillance Matrix](./figures_300dpi/fig2_operational_priority_matrix.png)

## Corridor Exposure Rollup

| Corridor | Total (km) | High-Risk Tiers 1–3 | Tier-1 Dual-Blind | SAR Distorted | High-Risk Pop (500 m) | NASA Slides (≤1 km) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **NH-44** (Udhampur–Banihal) | 149.5 | 18.0 km (12.0%) | 0.5 km (1 seg) | 68.9% | 20,151 | 74 |
| **NH-244** (Batote–Kishtwar) | 108.0 | 57.5 km (53.2%) | 2.0 km (4 segs) | 63.9% | 28,218 | 25 |
| **Mughal Road** (Bafliaz–Shopian) | 82.2 | 23.5 km (28.6%) | 3.0 km (6 segs) | 69.7% | 5,969 | 4 |
| **Network Total (680 segs)** | **339.7** | **99.0 km (29.1%)** | **5.5 km (11 segs)** | **67.5%** | **54,338** | **103** |

## Key Findings

* **Empirically Validated SAR Blindness:** **76.7% (79/103)** of documented NASA COOLR highway landslides fall inside Sentinel-1 geometrically distorted terrain (`52.4%` Descending-preferred, `13.6%` Ascending-preferred, `6.8%` partially degraded, and `3.9%` / 4 real events inside Dual-Orbit Blind Zones). Across the full network, **11 high-risk segments (5.5 km)** are blind in *both* orbits and require ground instrumentation rather than satellite InSAR.
* **Chronic Bare-Rock Blind Spot (NH-44):** Within NH-44 (`n = 48` verified segments), 90th-percentile slope alone reaches **`0.7873` zero-shot ROC-AUC** and Bare Rock / Soil % reaches **`0.6980`** (with supervised OOF SHAP correlation `r = +0.845`), whereas optical NDVI-drop scars score only **`0.5679`**—showing that vegetation-loss detectors miss recurring rockfalls on already-bare road cuts.
* **Spatial Leakage & Calibration:** Enforcing 5 km spatial block CV exposes `+0.0815` to `+0.1281` ROC-AUC inflation on optical-scar models and `+0.0471` to `+0.0728` on supervised NASA COOLR models. Shallow Random Forest led supervised spatial generalization (**`0.6886` Spatial ROC-AUC**), with nested Platt scaling cutting ECE by **94.0%** (`0.1670 → 0.0101`).
* **Global Catalog Geocoding Forensics:** Only **21.4% (22/103)** of matched NASA COOLR records have `≤ 1 km` positional accuracy (`52.4%` carry `10–100 km` uncertainty). Supervised OOF SHAP flagged `built_pct` as the `#1` predictor (`mean |SHAP| = 0.5632`, `r = +0.408`), exposing town-centroid reporting bias; removing `built_pct` retains **`0.6609` Spatial ROC-AUC** from pure terrain and hydrology features alone.

![NH-44 Zero-Shot Validation and SAR Visibility Audit](./figures_300dpi/fig3_groundtruth_and_sar_validation.png)

## Repository Contents

* `index.html` — Interactive 3D MapLibre GL JS Satellite Surveillance Atlas (synced elevation/risk profile, segment telemetry drawer, guided Tier-1 blind-spot tour, accuracy-styled NASA COOLR pins with dashed road connectors, and a `Pinpoint ≤1km` filter).
* `JK_Highway_GeoAI_SAR_Surveillance_Report.pdf` — 4-page independent technical monograph containing all 4 figures, 5 audit tables, and exact WGS84 GPS coordinates for all 11 Tier-1 Dual-Blind targets.
* `gis_gpkg/` — QGIS-ready master corridor GeoPackage (`jk_corridors_geoai_validated.gpkg`) and snapped NASA COOLR inventory (`nasa_coolr_highway_slides.gpkg`).
* `figures_300dpi/` — All four 300-DPI publication figures (Operational Matrix, Sentinel-2 vs. ERA5-Land coupling, Calibration & OOF SHAP, and Ground-Truth / SAR validation).
* `tables_csv/` — Complete validation, ablation, exposure, and Tier-1 GPS target tables (Tables 1–13).

## Open Data, Stack & Methodological Scope

* **Data:** Copernicus DEM GLO-30, Sentinel-2 L2A (2019–2026), ESA WorldCover 2021 v2.0.0 (Microsoft Planetary Computer STAC); ERA5-Land daily precipitation (Open-Meteo Archive); WorldPop 2020 UN-adjusted grids; NASA COOLR (Earthdata GIS REST); OpenStreetMap centerlines; AWS Terrarium 3D DEM & Esri World Imagery.
* **Stack:** Python (`geopandas`, `rasterio`, `xgboost`, `lightgbm`, `scikit-learn`, `PySAL`, `shap`), MapLibre GL JS, Chart.js.
* **Scope:** Desktop pre-feasibility screening and geometric SAR observability audit (~38° nominal IW incidence angle), not full SBAS-InSAR interferometric processing or a substitute for site-specific geotechnical investigation.

© 2026 Mohammad Owais — Independent Geospatial Research (CC BY-NC 4.0)
