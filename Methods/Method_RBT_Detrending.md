---
title: " DETRENDING "
group: Methods
---


This method outlines the process by which the River Bathymetry Toolkit (RBT) detrends a raster

### Inputs  
Waters Edge Points, Site topo DEM, Filter Size (double)

### Output  
Detrended DEM raster

### Processing Steps   

The elevation values at each Waters Edge Point are extracted from the Site topo DEM. (All points falling outside of the Site DEM are ignored.)  

An Inverse Distance Weighted (IDW) analysis is used to interpolate a trend surface (raster) from the elevation points.  

The trend surface is filtered using a rectangular moving window with a filter size of 10 (map units).  

The filtered trend surface is subtracted from the Site topo DEM.  

A nominal value of ‘100’ is added to each pixel in the raster to remove negative values – the result of this step is the Detrended DEM. The units of the raster are the same as the input topo DEM, but the values are on an arbitrary vertical datum.

### Citation  
Bailey, P., Ochoski, N. Pouslen, F.