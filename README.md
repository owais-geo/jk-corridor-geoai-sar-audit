# J&K 3D Highway GeoAI & Sentinel-1 SAR Surveillance Atlas

**Live 3D Surveillance Atlas:** https://owais-geo.github.io/jk-corridor-geoai-sar-audit/

An independent, cloud-native geospatial audit of **339.7 km** across three strategic Himalayan lifelines in Jammu & Kashmir—**NH-44 (Udhampur–Ramban–Banihal)**, **NH-244 (Batote–Doda–Kishtwar)**, and **Mughal Road (Bafliaz–Peer Ki Gali–Shopian)**—combining 3D WebGL terrain visualization, dynamic Sentinel-2 disturbance tracking (2019–2026), Sentinel-1 SAR geometric observability auditing, and external validation against **103 documented NASA COOLR highway landslides**.

## Headline Findings
- **Empirically Validated SAR Blindness:** **76.7% (79/103)** of documented NASA COOLR highway landslides occur in Sentinel-1 geometrically distorted terrain (`52.4%` Descending-preferred, `13.6%` Ascending-preferred, and `4` real events inside Dual-Orbit Blind Zones). Across the full 339.7 km network, **11 high-risk segments (5.5 km)** are blind in *both* orbits and require ground instrumentation.
- **High-Risk Operational Exposure:** **99.0 km** fall in High-Risk Tiers 1–3, encompassing an estimated **54,338 residents** inside a dissolved 500 m corridor buffer (WorldPop 2020).
- **Chronic Bare-Rock Blind Spot (NH-44):** Within NH-44 (`n = 48` verified segments), 90th-percentile slope alone achieves **`0.7873` zero-shot ROC-AUC** and Bare Rock % reaches **`0.6980`** (OOF SHAP `r = +0.845`), whereas optical NDVI-drop scars score only `0.5679`—proving vegetation-loss detectors miss chronic bare-rock road cuts.
- **Spatial Leakage & Global Catalog Bias Forensics:** Enforcing 5 km spatial block CV exposes `+0.047` to `+0.128` ROC-AUC leakage across tree ensembles. Positional accuracy auditing reveals only **21.4% (22/103)** of matched NASA COOLR records have `≤ 1 km` precision (while `52.4%` carry `10–100 km` uncertainty), which OOF SHAP flags via `built_pct` (`#1`, `r = +0.408`) as a town-centroid geocoding proxy.

## Repository Contents
- `index.html` — Interactive 3D MapLibre GL JS Satellite Surveillance Atlas (synced elevation/risk profile, telemetry drawer, Tier-1 blind-spot tour, accuracy-styled NASA COOLR pins with dashed highway connectors, and a `Pinpoint ≤1km` filter).
- `JK_Highway_GeoAI_SAR_Surveillance_Report.pdf` — 4-page independent technical monograph with validation tables, 300-DPI figures, and exact Tier-1 GPS targets.
- `gis_gpkg/` — QGIS-ready master corridor GeoPackage (`jk_corridors_geoai_validated.gpkg`) and snapped NASA COOLR inventory (`nasa_coolr_highway_slides.gpkg`).
- `figures_300dpi/` & `tables_csv/` — Publication figures (Figures 1–3) and full audit tables (Tables 1–13).

© 2026 Mohammad Owais — Independent Geospatial Research (CC BY-NC 4.0)
