---
title: " BANKFULL POLYGON "
group: Methods
---

This method outlines the process by which the River Bathymetry Toolkit This method outlines the process by which the River Bathymetry Toolkit (RBT) creates the bankfull polygon feature.

### Inputs
Survey Topo Points, Detrended DEM

### Output  
Bankfull Polygon  

### Processing Steps


- The points representing the bankfull boundary are selected from the topographic survey points  
- The elevation values at each bankfull point are extracted from the Detrended DEM. (All points falling outside of the Detrended DEM are ignored.)  
- The average detrended elevation of the bankfull points is calculated.
- All cells in the Detrended DEM greater than the average elevation are set to null  
- The resulting raster is filtered using a rectangular 3x3 moving window average filter to remove small holes.  
- The filtered raster is converted to integer format.  
- The integer raster is grouped into regions of adjacent cells.  
- The region grouped raster is converted to polygons.  
- The largest polygon is selected (removing small anomalies and depressions outside of the bankfull area) and all other polygons are eliminated – the result of this step is the Bankfull Polygon.

![](http://i.imgur.com/j86U9ap.png)

### Citation  
Bailey, P., Ochoski, N. Pouslen, F.