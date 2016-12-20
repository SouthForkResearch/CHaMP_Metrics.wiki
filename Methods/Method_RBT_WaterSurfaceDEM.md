---
title: "WATER SURFACE DEM "
group: Methods
---

This method outlines the process by which the River Bathymetry Toolkit (RBT) creates the water surface DEM

### Inputs
Site DEM, Water Extent TIN

### Output
Water Surface DEM 
### Processing Steps  


-The cell size of the Site DEM is determined so that the resulting Water Surface DEM shares the same cell size - the Water Surface DEM is created concurrent and orthogonal to the Site DEM

The Water Extent TIN is converted to a raster with the Site DEM cell size input as a parameter – the result is the Water Surface DEM

### Citation
Bailey, P., Ochoski, N. Pouslen, F.