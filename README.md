# Multi-temporal satellite analysis of persistent tree-probability decline

**Nijhum Dwip, Bangladesh | 2017 baseline · 2018–2025 monitoring**

An exploratory Earth observation workflow for screening sustained changes in Dynamic World tree-class probabilities, using Google Earth Engine and Sentinel-2 diagnostics.

![Google Earth Engine](https://img.shields.io/badge/Platform-Google%20Earth%20Engine-4285F4) ![JavaScript](https://img.shields.io/badge/Language-JavaScript-F7DF1E) ![Dynamic World](https://img.shields.io/badge/Data-Dynamic%20World%20V1-287A50) ![Status](https://img.shields.io/badge/Status-Exploratory-orange)

**Author:** Md. Abdul Aziz · Geospatial researcher, Bangladesh  
**Tools:** Google Earth Engine (JavaScript), ArcGIS Pro  
**Resources:** [GEE shared code snapshot](https://code.earthengine.google.com/cd61b222b9b34522654bba02cff97f8d) · [Versioned source code](scripts/Nijhum_TreeProbability_Decline_Main.js) · [Numerical results (CSV)](results/area_summary.csv)

> **Scientific scope:** The mapped areas are probability-based decline candidates, not independently validated forest loss, deforestation or disturbance events. This is an exploratory study, not a trained crop-classification model or a validated land-cover inventory.

## 1. Research question

Can multi-year satellite-derived class-probability composites identify pixels exhibiting sustained declines relative to an earlier high-tree-probability baseline? Nijhum Dwip provides a dynamic coastal setting in which to explore this question and examine how threshold selection and observation conditions affect interpretation.

The study demonstrates reproducible satellite time-series processing, probability-based change screening, spatial quality control and scientific cartography. It provides a methodological foundation for future research in vegetation monitoring and agricultural Earth observation.

## 2. Results at a glance

| Metric | Area / share |
|---|---:|
| Study area (WDPA polygon) | 16,229.24 ha |
| 2017 high-tree-probability baseline | 3,162.33 ha (19.49% of study area) |
| Decline candidates in at least one monitoring year | 302.63 ha (9.57% of baseline) |
| **Persistent decline candidates (≥2 adjacent years)** | **189.26 ha (5.98% of baseline)** |
| Persistent candidates as share of the entire study area | 1.17% |

These values summarize screening masks from the documented GEE run. The persistent mask is a subset of the any-year decline mask; the areas should not be added together. See the [unrounded numerical summary](results/area_summary.csv).

### Figure 1 — Baseline distribution (2017)

![2017 high-tree-probability baseline map](figures/Fig01_Nijhum_2017_High_Tree_Baseline.png)

*Figure 1. November–December 2017 Dynamic World median composite, screened at `trees > 0.60`. Green denotes the high-tree-probability baseline, not independently validated forest cover.*

### Figure 2 — Persistent decline candidates (2018–2025)

![Persistent tree-probability decline candidate map](figures/Fig02_Nijhum_Persistent_Tree_Decline_Candidates.png)

*Figure 2. Red denotes baseline pixels meeting the decline criterion in at least two consecutive monitoring years. The mapped candidate area is 189.26 ha; the underlying cause has not been established.*

## 3. Data and analytical workflow

| Dataset | Earth Engine collection | Purpose |
|---|---|---|
| Dynamic World V1 | `GOOGLE/DYNAMICWORLD/V1` | Nine land-cover class probabilities; annual composites |
| WDPA | `WCMC/WDPA/current/polygons` | Study-area polygon (`SITE_ID = 317318`) |
| Sentinel-2 surface reflectance | `COPERNICUS/S2_SR_HARMONIZED` | Spectral context and NDVI/MNDWI diagnostics |
| Cloud Score+ | `GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED` | Sentinel-2 diagnostic cloud-quality masking (`cs_cdf >= 0.60`) |

### Workflow

```mermaid
flowchart TD
    A[WDPA study-area polygon] --> B[Nov–Dec Dynamic World median composites 2016–2025]
    B --> C[2017 tree-probability baseline > 0.60]
    B --> D[2018–2025 annual tree probabilities]
    C --> E[Baseline-relative decline > 0.25]
    D --> E
    E --> F[Any-year decline candidates]
    E --> G[Persistent candidates: at least two adjacent years]
    F --> H[Area statistics and quality control]
    G --> H
    G --> I[Class probability and Sentinel-2 diagnostics]
    H --> J[Map exports and ArcGIS Pro layouts]
    I --> J
```

The diagram summarizes the analytical logic, rather than the exact execution order of every function in the source script.

### Screening rules

Let `P2017` be the median November–December 2017 Dynamic World tree-class probability and `Py` the corresponding probability for monitoring year `y`.

- Baseline pixel: `P2017 > 0.60`.
- Annual decline candidate: baseline pixel with `P2017 - Py > 0.25`.
- Any-year candidate: the annual criterion is met in at least one year from 2018 to 2025.
- Persistent candidate: the annual criterion is met in at least one pair of adjacent monitoring years.

All declines are evaluated relative to the **same 2017 baseline**, not the preceding year. Persistence does not require a monotonic decline throughout 2018–2025.

### Diagnostics and quality control

- Annual source-image counts and class-probability trajectories.
- Sentinel-2 NDVI/MNDWI diagnostics (2017–2025), including selected 2023–2025 inspections.
- Decline-threshold sensitivity: 0.20, 0.25 and 0.30.
- Baseline-threshold sensitivity: 0.55, 0.60 and 0.65.
- Area-consistency checks comparing the main analysis with equivalent T25 and B60 sensitivity settings.

These checks assess the workflow and support interpretation; they do not substitute for independent accuracy assessment.

## 4. Reproduce the analysis

1. Open the [GEE shared code snapshot](https://code.earthengine.google.com/cd61b222b9b34522654bba02cff97f8d) (Earth Engine access required), or copy the [versioned JavaScript](scripts/Nijhum_TreeProbability_Decline_Main.js) into the [Earth Engine Code Editor](https://code.earthengine.google.com/).
2. Review the AOI, dates and probability thresholds in the script.
3. Run the analysis and inspect console outputs, scene counts, maps, time-series charts, sensitivity results and area-QC differences.
4. Run the two `Export.image.toDrive` tasks if raster output is required. The published figures are ArcGIS Pro layouts composed separately from the GEE exports.

The shared snapshot does not automatically track GitHub edits. Public collection revisions, observation availability, computation settings and changes to the current WDPA polygon may affect future runs.

```text
.
├── README.md
├── scripts/
│   └── Nijhum_TreeProbability_Decline_Main.js
├── figures/
│   ├── Fig01_Nijhum_2017_High_Tree_Baseline.png
│   └── Fig02_Nijhum_Persistent_Tree_Decline_Candidates.png
└── results/
    └── area_summary.csv
```

## 5. Scientific limitations and next steps

| Limitation | Future methodological improvement |
|---|---|
| No independent reference-data validation | Design reference sampling and quantify accuracy and uncertainty |
| Tree probability is not confirmed forest cover | Compare with independent reference imagery and field observations |
| Coastal tides, water levels, mixed pixels and shoreline dynamics | Evaluate site-specific tidal and seasonal context |
| Observation quality and threshold dependence | Assess valid pixel-level observation counts and extend sensitivity tests |
| Sentinel-2 diagnostics share the source sensor of Dynamic World | Seek independent reference evidence rather than treating these indices as independent validation |
| Disturbance causes are not established | Evaluate alternative explanations before any causal attribution |

## 6. Research skills and potential applications

| Demonstrated in this project | Potential direction for graduate research |
|---|---|
| Multi-temporal satellite composites | Seasonal and phenological feature extraction |
| Land-cover probability trajectories | Vegetation and crop-monitoring time series |
| Threshold-based screening and sensitivity analysis | Model comparison and uncertainty-aware classification |
| Google Earth Engine / JavaScript | Reproducible large-area optical and SAR workflows |
| Spectral diagnostics and GIS cartography | Integration of satellite data with field/reference observations |

I am interested in advancing these skills towards multi-temporal optical and SAR remote sensing, agricultural and vegetation monitoring, and machine-learning-based classification. The present project does not implement SAR fusion or train a new machine learning classifier. Those are prospective research directions to be developed in consultation with a supervisor, depending on data availability and ongoing laboratory priorities.

## 7. Research inspiration and provenance

The probability time-series approach was inspired by:

Li, Z., Ota, T., & Mizoue, N. (2024). Attribution of forest disturbance types based on the Dynamic World class probability data: A case study of Myanmar. *International Journal of Applied Earth Observation and Geoinformation, 134*, 104216. https://doi.org/10.1016/j.jag.2024.104216

This study implements a simplified baseline-relative persistent-decline screen, not the cited study's complete disturbance-attribution and validation framework.

**Original research repository:** [Nijhum-Dwip-Tree-Decline-GEE](https://github.com/maamg/Nijhum-Dwip-Tree-Decline-GEE). This research portfolio edition presents the same underlying analysis and results, not a separate study.

## 8. Author

**Md. Abdul Aziz**  
BSc & MSc, Geography and Environmental Studies, University of Rajshahi, Bangladesh  
Researcher and Data Analyst, INRRD  
Research interests: Earth observation · GIS · satellite time-series analysis · vegetation and agricultural monitoring  
[GitHub profile](https://github.com/maamg)

---
*Exploratory research · Original analysis: October 2026 · Portfolio documentation: December 2026*
