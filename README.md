## Preview

**LULC Map**
![Somaliland LULC 2020](outputs/Somaliland_LULC_Map_2020_10m_FINAL2.png)

**Area composition (log scale)**
![LULC Area Log Scale](outputs/Somaliland_LULC_AreaBar_2020_logscale.png)

# Land Use / Land Cover of Somaliland (2020)

This mini project maps and quantifies the land use / land cover (LULC) of Somaliland using
ESA WorldCover 2020 (10 m). It produces a high-resolution national LULC map, area statistics
(km² and %), and a log-scale chart to visualize both dominant and minor land-cover classes.

## Data
- ESA WorldCover v100 (2020), 10 m land cover
- Study area: Somaliland (Admin-0 boundary)

## Workflow (Overview)
1. Google Earth Engine (GEE)
   - Load ESA WorldCover 2020
   - Clip to Somaliland boundary
   - Export GeoTIFF (10 m)

2. R (terra + tmap + ggplot2)
   - Load and clean raster (set 0 to NA)
   - Compute area by class (km² and %)
   - Produce:
     - High-resolution LULC map (PNG/PDF)
     - Log-scale bar chart of class area (PNG)

## Outputs
- `outputs/Somaliland_LULC_Map_2020_10m_FINAL2.png`
- `outputs/Somaliland_LULC_AreaBar_2020_logscale.png`
- `outputs/Somaliland_LULC_AreaStats_2020.csv`

## Key Results (2020)
Bare/Sparse (~42%), Grassland (~32%), and Shrubland (~25%) dominate Somaliland’s land cover,
while Built-up land remains negligible at national scale (<0.1%). Minor classes are visualized
using a logarithmic scale in the chart.

## Reproducibility
### GEE export
Run: `gee/export_worldcover_2020_somaliland.js` in the GEE Code Editor and export the GeoTIFF.

### R analysis
Run scripts in order:
1. `R/01_lulc_map_and_area_stats.R`
2. `R/02_lulc_logscale_bar_chart.R`

Place the exported GeoTIFF in:
`D:/Population_Change_Somaliland/`
(or update the file path inside the scripts.)

## Author
Ahmed Hussein (Agro-Meteorologist)
Date: 21/Jan/2026
