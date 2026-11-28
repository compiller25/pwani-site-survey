# 🗺️ Pwani Site Survey — GIS Boundary Mapping & Spatial Analysis

<div align="center">

![QGIS](https://img.shields.io/badge/QGIS-589632?style=for-the-badge&logo=qgis&logoColor=white)
![ArcGIS](https://img.shields.io/badge/ArcGIS-2C7AC3?style=for-the-badge&logo=esri&logoColor=white)
![HandyGPS](https://img.shields.io/badge/HandyGPS-1E8449?style=for-the-badge&logo=openstreetmap&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

A Geographic Information System (GIS) project developed in **QGIS** (with field data captured via **HandyGPS** and cross-checked with **ArcGIS** workflows) for the boundary delineation, spatial verification, and topographic mapping of a **9.00-acre (3.6422-hectare)** parcel in the **Pwani Region, Tanzania**.

## 📋 Project Overview

This repository contains the QGIS project files, field waypoint datasets, boundary polygons, and layout templates used to survey, map, and verify the parcel perimeter across 12 ground-control waypoints (**W1 – W12**).

### Key Parcel Summary

* **Location:** Pwani Region, Tanzania
* **Survey Control Points:** 12 Waypoints (`W1` through `W12`)
* **Calculated Area:** `9.00 Acres` (`3.6422 Hectares` / `36,422 m²`)
* **Primary GIS Software:** QGIS 3.x
* **Field Data Capture:** HandyGPS

## 🛠️ Tools & Technologies Used

* **QGIS:** Vector digitization, polygon topology construction, area/perimeter geometry calculations, coordinate reference system (CRS) reprojection, and print layout cartography.
* **HandyGPS:** Field waypoint collection (`W1–W12`) and GPX/CSV track export.
* **ArcGIS:** Cross-verification of spatial geometry and coordinate transformations.
* **Satellite Base Imagery:** High-resolution satellite imagery overlay for visual ground-truthing of parcel boundaries and surrounding features.

## 📂 Repository Structure

```
pwani-site-survey/
├── data/
│   ├── raw/                  # Raw GPX / CSV waypoint logs from HandyGPS (W1–W12)
│   └── processed/            # Cleaned Shapefiles (.shp) and GeoPackages (.gpkg)
├── qgis/
│   └── pwani_site_survey.qgz # Main QGIS project file
├── outputs/
│   └── maps/                 # Exported PDF / PNG site survey map layouts
└── README.md
```

*(Note: Adjust folder names above if your local directory layout differs before pushing.)*

## ⚙️ Workflow & Methodology

1. **Field Data Acquisition:**
   * Traversed the parcel perimeter in Pwani and recorded 12 sequential boundary waypoints (`W1` to `W12`) using **HandyGPS**.

2. **Data Import & CRS Projection:**
   * Imported raw waypoint coordinates into **QGIS** and reprojected the layers into the appropriate local projected Coordinate Reference System (UTM Zone 37S — `EPSG:32737` / Arc 1960) for accurate metric area and distance measurements.

3. **Boundary Digitization & Geometry Validation:**
   * Connected waypoints `W1–W12` in sequence to generate a closed boundary polygon.
   * Ran topology and geometry checks to ensure zero self-intersections or gaps.

4. **Area Computation & Verification:**
   * Calculated exact parcel acreage (`9.00 acres`) and hectare equivalent (`3.6422 ha`) using QGIS Field Calculator (`$area`).

5. **Cartographic Layout:**
   * Styled boundary lines, waypoint labels (`W1–W12`), scale bar, north arrow, coordinate grid, and legend in QGIS Print Layout for final export.

## 🚀 How to Open & Use This Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com/compiller25/pwani-site-survey.git
   cd pwani-site-survey
   ```

2. **Open in QGIS:**
   * Launch **QGIS Desktop (3.28 LTR or newer)**.
   * Go to `Project` → `Open...` and select `pwani_site_survey.qgz`.

3. **Verify Layer Paths & Basemap:**
   * If prompted for relative data paths, ensure the `data/` directory remains in the same root folder as the `.qgz` file.
   * Enable the QuickMapServices / XYZ Satellite tile layer if an internet connection is available for satellite background imagery.

## 👤 Author

**Steven Mwakasala** (`@compiller25`)

* **GitHub:** [github.com/compiller25](https://github.com/compiller25)
* **Portfolio:** [seantechsolutions.site](https://seantechsolutions.site/)
* **Email:** mwakasalasteven19@gmail.com

⭐ *If you find this GIS mapping workflow useful, feel free to star the repository!*