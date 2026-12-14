# Alokita Jha

Quantitative policy researcher working on climate, agriculture, and child health. I build reproducible, auditable data pipelines and quasi-experimental analyses that inform government decision-making, mainly in low- and middle-income countries.

I work across the research-and-policy interface: nearly a decade of applied quantitative work (impact evaluation, survey research, geospatial linkage, large-scale DHS processing) paired with public administration training at the Hertie School, Berlin. Based in Berlin, with extensive field research experience across rural and tribal India.

## Research and methods
- **Climate–health–nutrition linkages:** exposure–outcome analysis for child nutrition at district and household level
- **Environmental exposure assessment:** spatial linkage of DHS and NFHS household locations to satellite-derived and open geospatial data (OpenStreetMap, CHIRPS, ERA5-Land, MODIS, Sentinel)
- **Impact evaluation:** analysis of pairwise-matched school-level randomized controlled trials — baseline balance, intent-to-treat estimation with cluster-robust standard errors, attrition checks, and heterogeneity by sub-group
- **Panel data harmonisation:** reconciling administrative units across boundary changes, with separate treatment of extensive variables (areas, totals) and intensive variables (rates, yields)
- **Causal inference:** quasi-experimental designs for policy evaluation — randomized controlled trials, difference-in-differences, panel methods with fixed effects, target trial emulation
- **Algorithmic decision-making in public administration:** policymaker behaviour in digital governance (MPA thesis, Hertie School)

## Engineering and data quality practices
- **Config-driven pipelines:** all paths, parameters and thresholds in YAML, with no hard-coded values
- **Explicit missing-data semantics:** missing is never coerced to zero, and derived quantities such as yield are undefined where the denominator is zero or missing
- **Reconciliation checks:** aggregate totals checked against source data, and cell-level checks that every output value equals the sum of its source records, joined on stable identifiers and never on names
- **Anomaly flagging:** rule-based detection of structural breaks (large year-on-year changes), missing years and partial coverage, with the source of each break classified (value change versus change in the set of reporting series)
- **Auditability:** a decision log recording each data-handling choice and its rationale, a data dictionary, and automated QA reports

## Pinned projects
- **[rct-education-subsidy](https://github.com/alokitajha5-sys/rct-education-subsidy):** impact evaluation of an in-kind education subsidy using a pairwise-matched school-level RCT (165 schools, 9,689 students, two follow-up rounds). Baseline balance tables, ITT estimation with cluster-robust SEs, gender heterogeneity, attrition analysis, and a policymaker-facing brief. Fully reproducible pipeline.
- **[env-exposure-linkage](https://github.com/alokitajha5-sys/env-exposure-linkage):** reproducible pipeline linking household locations to environmental exposures. YAML-configured, synthetic demo data, data dictionary and QA report.
- **[data-quality-checker](https://github.com/alokitajha5-sys/data-quality-checker):** utility for detecting missing-versus-zero errors, implausible year-on-year changes and gap patterns in panel data.
- **[district-matching-india](https://github.com/alokitajha5-sys/district-matching-india):** tutorial on harmonising Indian districts across administrative boundary changes, using toy data.

## Tools

**Processing large and gridded datasets**
Python (pandas, numpy, xarray, Dask) for out-of-memory DHS and climate datasets, Google Earth Engine for satellite time series, rasterio for raster I/O

**Spatial linkage**
GeoPandas (spatial joins, buffers), QGIS, zonal statistics with rasterstats, Google Earth Engine for point-to-pixel extraction, fuzzy string matching (rapidfuzz) for name-based joins where identifiers are missing

**Statistical modelling**
statsmodels (OLS with cluster-robust and HC1 standard errors, stratum fixed effects, interaction and triple-interaction specifications, joint F-tests), matplotlib for figures

**Data quality and auditing**
Custom rule-based QA (see `data-quality-checker`), pandera for dataframe schema validation, Jupyter notebooks for visual inspection, reconciliation against source aggregates

**Pipelines and reproducibility**
YAML configuration, Git, pinned requirements, reproducible seeds, data dictionaries, automated QA reports

## Datasets I've worked with
- **DHS and NFHS:** DHS across multiple African countries and India's National Family Health Survey (NFHS, multiple rounds) — large-scale household data processed at national and sub-national level, linked to environmental exposures
- **Climate reanalysis:** CHIRPS rainfall, ERA5-Land temperature and soil moisture, W5E5
- **Earth observation (via Google Earth Engine):** MODIS NDVI, Sentinel-2 surface reflectance — extracted and aggregated to DHS/NFHS cluster locations
- **Climate projections:** worked with team-produced MIROC6 and CMIP6 outputs, reformatted and gridded to be joinable with DHS and administrative panels
- **Administrative panels:** Indian Census (2001, 2011), district-level agricultural production records
- **RCT and panel data:** school-student panels from pairwise-matched randomized controlled trials
- **Spatial:** OpenStreetMap vector data, GPS-displaced household coordinates (DHS/NFHS protocol: 2 km urban, 10 km rural)
- **Primary survey data:** large-scale survey rounds and primary field surveys across rural and tribal India

## Background
- MPA, Hertie School, Berlin — Mentee, Centre for Digital Governance
- MA, Tata Institute of Social Sciences (gold medal) · BA Psychology, Banaras Hindu University
- Research Assistant, Potsdam Institute for Climate Impact Research (PIK)

## Contact
- Email: [alokitajha5@gmail.com](mailto:alokitajha5@gmail.com)
- LinkedIn: [linkedin.com/in/alokita-jha-2304bb19b](https://www.linkedin.com/in/alokita-jha-2304bb19b/)
