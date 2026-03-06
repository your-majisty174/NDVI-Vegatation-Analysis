# AI-Based Vegetation Health and Density Mapping using NDVI

## Project Overview
This project analyzes vegetation health and density using satellite remote sensing techniques. The study integrates **Google Earth Engine (GEE)** and **QGIS** workflows to perform NDVI-based vegetation analysis across **Pune District, Maharashtra, India**.

The objective of this project is to assess vegetation distribution and density by combining **Normalized Difference Vegetation Index (NDVI)** with **Machine Learning classification methods**, enabling improved vegetation zoning compared to traditional threshold-based approaches.

The analysis uses **Sentinel-2 imagery in Google Earth Engine** and **Landsat 8 imagery in QGIS** to demonstrate two complementary approaches for vegetation mapping.

---

# Study Area
The study area covers **Pune District in Maharashtra, India**.  
This region contains a mix of agricultural land, urban areas, and forested hill regions influenced by the **Western Ghats**.

The diversity of land cover makes Pune an appropriate region for evaluating vegetation health and density using NDVI.

---

# Data Sources

## Satellite Data
### Google Earth Engine
- Sentinel-2 Surface Reflectance imagery
- Date range: October 2023
- Spatial resolution: 10–20 meters

Bands used:
- B2 – Blue  
- B3 – Green  
- B4 – Red  
- B8 – Near Infrared (NIR)

### QGIS Workflow
- Landsat 8 Operational Land Imager (OLI)
- Date: October 2023
- Spatial resolution: 30 meters

Bands used:
- Band 4 – Red
- Band 5 – Near Infrared (NIR)

---

# Methodology

The workflow was implemented using two independent approaches:

## 1. Google Earth Engine (AI-Based Analysis)

Steps performed:

1. Import Sentinel-2 imagery
2. Apply spatial and temporal filtering
3. Calculate vegetation indices:
   - NDVI
   - NDWI
   - SAVI
4. Create training samples for vegetation classes
5. Train a **Random Forest classifier**
6. Perform supervised classification
7. Generate vegetation density zones
8. Compute area statistics
9. Export results for visualization

The supervised classification achieved an **overall accuracy of 75%**, demonstrating effective vegetation classification.

---

## 2. QGIS-Based NDVI Analysis

The QGIS workflow focused on traditional GIS-based raster processing.

Steps performed:

1. Load Landsat 8 bands into QGIS
2. Clip rasters using study area boundary
3. Calculate NDVI using Raster Calculator

NDVI formula:

NDVI = (NIR − Red) / (NIR + Red)

4. Classify NDVI into vegetation density categories
5. Apply **Sieve filtering** to remove noise
6. Convert classified raster to vector polygons
7. Calculate area statistics
8. Produce final cartographic layout

This approach provides transparent GIS-based spatial analysis and map production.

---

# Results

The vegetation classification indicates that **Pune District is predominantly composed of moderate and sparse vegetation**, largely associated with agricultural landscapes.

Dense vegetation is concentrated mainly in **western forested hill regions near the Western Ghats**, while non-vegetation corresponds to built-up urban areas and exposed land surfaces.

### Key Outputs

- NDVI raster map
- Vegetation classification map
- Vectorized vegetation zones
- Area statistics per vegetation class
- Final cartographic layout with legend and scale
# Tools and Technologies

- Google Earth Engine
- QGIS
- Landsat 8 Satellite Data
- Sentinel-2 Satellite Data
- Remote Sensing Vegetation Indices
- Random Forest Machine Learning

---

# Applications

The workflow demonstrated in this project can support:

- Agricultural monitoring
- Forest health assessment
- Land-use planning
- Urban expansion studies
- Environmental resource management

---

# References

1. USGS Earth Explorer – Landsat 8 Data  
https://earthexplorer.usgs.gov

2. Copernicus Open Access Hub – Sentinel-2 Data  
https://scihub.copernicus.eu

3. QGIS Documentation  
https://qgis.org

4. Rouse, J.W., Haas, R.H., Schell, J.A., and Deering, D.W. (1974). Monitoring vegetation systems using NDVI.

5. Tucker, C.J. (1979). Red and photographic infrared linear combinations for vegetation monitoring.

---

# Author

Project developed as part of the **India Space Academy Winter Training Program – Remote Sensing, GIS with AI**.
