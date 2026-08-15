# Soil Erosion Estimation Using RUSLE — Chamarajanagar, Karnataka

## Academic Context

- **Program:** M.Sc. Agriculture Analytics
- **Members:** Yashaswini H V, Himanshu Bhanja

## Overview

GIS and remote-sensing-based assessment of soil erosion risk in **Chamarajanagar District, Karnataka, India**, using the **Revised Universal Soil Loss Equation (RUSLE)**.

Integrates multi-source geospatial datasets:

- CHELSA precipitation data
- SoilGrids soil-property data
- SRTM Digital Elevation Model (DEM)
- Sentinel-2 satellite imagery
- Land Use/Land Cover (LULC) classification

The five RUSLE factors — rainfall erosivity (R), soil erodibility (K), slope length and steepness (LS), cover management (C), and conservation/support practice (P) — were spatially integrated in a GIS environment to estimate potential annual soil loss.

---

## Study Area

**Chamarajanagar District, Karnataka, India**

Combination of agricultural plains, forested hills, barren areas, plantations and built-up regions.

Elevation: **236 m to 1,812 m** above mean sea level. Eastern/southeastern portions contain elevated hill ranges — **Biligirirangana (BR) Hills** and **Male Mahadeshwara (MM) Hills** — where terrain steepness contributes strongly to erosion susceptibility.

---

## Objective

1. Characterize terrain, LULC and soil resources of Chamarajanagar District.
2. Estimate spatial distribution of soil erosion risk using the RUSLE model.
3. Identify erosion-prone areas and potential hotspots for soil conservation and land management planning.

---

# RUSLE Model

Estimates long-term average annual soil loss:

```
A = R × K × LS × C × P
```

| Factor | Description | Unit |
|---|---|---|
| **A** | Mean annual soil loss | t ha⁻¹ yr⁻¹ |
| **R** | Rainfall erosivity factor | MJ mm ha⁻¹ h⁻¹ yr⁻¹ |
| **K** | Soil erodibility factor | t ha h ha⁻¹ MJ⁻¹ mm⁻¹ |
| **LS** | Slope length and steepness factor | Dimensionless |
| **C** | Cover-management factor | Dimensionless |
| **P** | Conservation/support practice factor | Dimensionless |

Factor rasters multiplied spatially in GIS at **30 m resolution**.

---

# Data Used

| Dataset | Source | Resolution | Purpose |
|---|---|---:|---|
| DEM | SRTM / USGS Earth Explorer | 30 m | Elevation, slope, flow accumulation and LS |
| Precipitation | CHELSA v2.1 | ~1 km | Rainfall erosivity (R) |
| Soil properties | SoilGrids / ISRIC | 250 m | Soil erodibility (K) |
| Satellite imagery | Sentinel-2 / Google Earth Engine | 10 m | LULC classification |
| AOI | District boundary shapefile | — | Study-area extraction |

Rainfall analysis: CHELSA precipitation **1990–2021**. Sentinel-2 imagery: **January–May 2023**, for LULC classification.

---

# Methodology

```text
Raw Geospatial Data
        │
        ├── CHELSA Rainfall (1990–2021)
        │          ↓
        │       R Factor
        │
        ├── SoilGrids
        │    Sand + Silt + Clay + SOC
        │          ↓
        │       K Factor
        │
        ├── SRTM DEM (30 m)
        │          ↓
        │   Sink Filling / Terrain Analysis
        │          ↓
        │   Slope + Flow Accumulation
        │          ↓
        │       LS Factor
        │
        └── Sentinel-2 (Jan–May 2023)
                   ↓
             LULC Classification
                   ↓
              ┌────┴────┐
              ↓         ↓
          C Factor   P Factor
              │         │
              └────┬────┘
                   ↓
          R × K × LS × C × P
                   ↓
          Annual Soil Loss Map
                   ↓
       Soil Erosion Risk Classification
                   ↓
             Risk Maps
```

Workflow follows the GIS-integrated RUSLE approach described in the project report and the reference methodology paper by George et al. (2021).

---

# R Factor — Rainfall Erosivity

CHELSA monthly precipitation (1990–2021) processed to monthly averages and average annual precipitation.

- Minimum annual rainfall: **584.56 mm**
- Maximum annual rainfall: **1,393.125 mm**
- Mean annual rainfall: **773.77 mm**

Calculated using an empirical precipitation-based approach referenced to **Renard & Freimund (1994)**.

```text
02_Factor_Maps/
└── R_factor/
    └── R_Factor(using_p)_30m.tif
```

R represents erosive potential of rainfall — **not the soil-loss value itself**.

---

# K Factor — Soil Erodibility

SoilGrids (ISRIC) data used for Sand, Silt, Clay, Soil Organic Carbon (SOC).

Used **0–5 cm and 5–15 cm** soil layers, combined to represent **0–15 cm** depth. Converted to percentage values; K factor calculated using the project's EPIC-based formulation.

```text
02_Factor_Maps/
└── K_factor/
    └── K_factor.tif
```

K-factor values approximately **0.02–0.03**.

---

# LS Factor — Slope Length and Steepness

Combined effect of slope length and steepness.

Used:
- SRTM DEM — 30 m
- Sink filling
- Slope calculation
- Flow accumulation
- Multiple-flow direction
- Desmet & Govers (1996) approach
- SAGA GIS

```text
SRTM DEM
   ↓
Sink filling
   ↓
Slope
   ↓
Flow accumulation
   ↓
Unit contributing area
   ↓
LS Factor
```

```text
02_Factor_Maps/
└── LS_factor/
    └── LS Factor.tif
```

Very low LS values in relatively flat areas; values exceeding 20 in steep escarpment zones. Desmet & Govers approach chosen to account for two-dimensional nature of complex terrain.

---

# C Factor — Cover Management

Sentinel-2 imagery (Jan–May 2023) classified using **Random Forest** in Google Earth Engine.

- Overall accuracy: **89%**
- Kappa: **0.80**

| LULC Class | C Factor |
|---|---:|
| Forest | 0.05 |
| Cropland/Agriculture | 0.20 |
| Plantation | 0.08 |
| Barren Land | 0.40 |
| Built-up | 0.01 |
| Water Body | 0.00 |

```text
02_Factor_Maps/
└── C_factor/
    └── C_factor.tif
```

Forest = low C factor → greater erosion protection. Barren land = comparatively high C factor.

---

# P Factor — Conservation/Support Practices

| LULC Class | P Factor |
|---|---:|
| Forest | 0.80 |
| Cropland/Agriculture | 0.50 |
| Plantation | 0.50 |
| Barren Land | 0.80 |
| Built-up | 0.00 |
| Water Body | 0.00 |

```text
02_Factor_Maps/
└── P_factor/
    └── P_factor.tif
```

Assigned per LULC class based on RUSLE literature (Renard et al. 1997, Panagos et al.) adapted for the study area.

---

# Soil Loss Estimation

Five factor maps multiplied via GIS raster calculator:

```
A = R × K × LS × C × P
```

Performed at **30 m resolution**. Result: potential annual soil loss in **t ha⁻¹ yr⁻¹**.

```text
03_RUSLE_Output/
└── Soil_Loss_Map/
    ├── Soil_Erosion.tif
    └── Soil_Erosion5x5_1.tif
```

`Soil_Erosion5x5_1.tif` = **5×5 low-pass-filtered** version of the soil-loss raster.

---

# Soil Erosion Risk Classification

| Risk Class | Soil Loss (t ha⁻¹ yr⁻¹) | Area (%) |
|---|---:|---:|
| Very Low | 0–5 | **56.57%** |
| Low | 5–10 | **12.50%** |
| Moderate | 10–20 | **13.68%** |
| High | 20–30 | **7.79%** |
| Very High | >30 | **9.45%** |

- **Mean annual soil loss:** 13.37 t ha⁻¹ yr⁻¹
- **Maximum soil loss:** 481.96 t ha⁻¹ yr⁻¹
- **Very Low risk:** ~56.57%
- **Very High risk:** ~9.45%

High-risk zones concentrated in steep eastern/southeastern hill regions and barren-land patches.

---

# Key Findings

### 1. Terrain is a major control
Eastern/southeastern hill regions show elevated erosion potential due to steep terrain and higher LS values.

### 2. Forest cover provides strong protection
Forest occupies ~**38.93%** of the district, with a low C factor of 0.05.

### 3. Barren land is comparatively vulnerable
Barren land covers ~**13.01%**, with high C factor (0.40) and P factor (0.80).

### 4. Soil loss is spatially heterogeneous
Estimated annual soil loss ranges **0 to 481.96 t ha⁻¹ yr⁻¹**, mean **13.37 t ha⁻¹ yr⁻¹**.

---

# Software Used

- QGIS
- ArcGIS
- SAGA GIS
- Google Earth Engine
- R Studio

Main software environment for data processing, factor generation and GIS-based analysis.

---

# Repository Structure

```text
Soil_Erosion_RUSLE_Chamarajanagar/
│
├── 01_Raw_Data/
│   ├── AOI/
│   ├── DEM/
│   ├── Rainfall/
│   └── Soil/
│
├── 02_Factor_Maps/
│   ├── C_factor/
│   ├── K_factor/
│   ├── LS_factor/
│   ├── P_factor/
│   └── R_factor/
│
├── 03_RUSLE_Output/
│   └── Soil_Loss_Map/
│
├── 04_Visualization/
│   ├── Maps/
│   ├── Legend of Water Bodies/
│   ├── mask_builtup/
│   └── mask_water/
│
├── 05_Reference/
│   ├── Notes/
│   └── Papers/
│
├── 06_QGis/
│
├── .gitignore
├── RUSLE_Chamarajanagar_Report.docx
└── RUSLE_Chamarajanagar_Presentation.pptx
```

---

# Main Outputs

**RUSLE factor maps:** R, K, LS, C, P factors

**Terrain products:** DEM, sink-filled DEM, slope, flow accumulation

**Soil products:** Sand, silt, clay, SOC, 0–15 cm derived soil-property layers

**Rainfall products:** Annual CHELSA precipitation rasters, monthly mean precipitation rasters, average annual rainfall

**Final erosion products:** Soil-loss raster, 5×5 low-pass-filtered soil-loss raster, soil erosion risk maps, visualization maps

---

# Reference Methodology

> George, J. K., Kumar, S., & Hole, R. M. (2021). *Geospatial modelling of soil erosion and risk assessment in Indian Himalayan region — A study of Uttarakhand state*. Environmental Advances, 4, 100039.
> https://doi.org/10.1016/j.envadv.2021.100039

Reference study used RUSLE with spatial GIS layers for rainfall erosivity, soil erodibility, topography and land-cover management.

---

# Key References

1. George, J. K., Kumar, S., & Hole, R. M. (2021). Geospatial modelling of soil erosion and risk assessment in Indian Himalayan region — A study of Uttarakhand state. *Environmental Advances, 4*, 100039.
2. Renard, K. G., & Freimund, J. R. (1994). Using monthly precipitation data to estimate the R-factor in the revised USLE. *Journal of Hydrology, 157*(1–4), 287–306.
3. Renard, K. G., Foster, G. R., Weesies, G. A., McCool, D. K., & Yoder, D. C. (1997). *Predicting Soil Erosion by Water: A Guide to Conservation Planning with RUSLE*. USDA Agricultural Handbook 703.
4. Desmet, P. J. J., & Govers, G. (1996). A GIS procedure for automatically calculating the USLE LS factor on topographically complex landscape units. *Journal of Soil and Water Conservation, 51*(5), 427–433.
5. Hengl, T., et al. (2017). SoilGrids250m: Global gridded soil information based on machine learning. *PLOS ONE, 12*(2), e0169748.
6. Panagos, P., et al. (2015). The new assessment of soil loss by water erosion in Europe. *Environmental Science & Policy, 54*, 438–447.
7. Panagos, P., Borrelli, P., Meusburger, K., van der Zanden, E. H., Poesen, J., & Alewell, C. (2015). Modelling the effect of support practices (P-factor) on the reduction of soil erosion by water at European scale. *Environmental Science & Policy, 51*, 23–34.
8. Bharath, A., Maddamsetty, R., Pawar, U., Reshma, T. V., & Avinash, S. (2026). Assessment of soil erosion and mapping annual soil loss using RUSLE model with geospatial approach in Shimsha Basin, India. *CLEAN – Soil, Air, Water, 54*, e70125.

---

# Notes on Reproducibility

Repository preserves major stages of the analysis:

**Raw Data → Preprocessing → RUSLE Factors → RUSLE Integration → Soil Loss → Risk Classification → Visualization**

Large raster datasets may be hosted externally if required by GitHub file-size restrictions. External download links will be provided here if any dataset is moved to Google Drive.

---

# Disclaimer

RUSLE provides an estimate of potential long-term average annual soil loss associated primarily with sheet and rill erosion. The model does not directly represent every erosion process, such as gully erosion, landslides or sediment routing through drainage channels.

Results should be interpreted as a **spatial soil-erosion risk/soil-loss assessment**, not direct field measurements of sediment loss.
