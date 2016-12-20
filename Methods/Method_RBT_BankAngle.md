---
title: " BANK ANGLE "
group: Methods
---

This method outlines the process by which the River Bathymetry Toolkit (RBT) calculates bank angle

### Inputs
Site DEM, Survey Topo Points, Bankfull Polygon, Wetted Polygon, Bank Angle Buffer Size

### Output
Bank Angle Mean, Bank Angle Standard Deviation

### Processing Steps

- The bank angle points are selected from the Survey Topo Points layer
- The bank angle points are buffered by the Bank Angle Buffer Size, which can be set in the RBT configuration XML  
- The polygon buffers are clipped to the extent of the Bankfull Polygon
- The resulting polygons are dissolved into a single feature  
- The area representing the Wetted Polygon is erased from the dissolved buffer polygon  
- A slope analysis is run on the Site DEM  
- The resulting slope raster is multiplied by 100 to remove any negative values  
- The slope raster is converted to integer format  
- Raster statistics are calculated for the slope raster  
- Zonal Statistics are run on the slope raster  
- The average and standard deviation fields resulting from the Zonal Statistics analysis are added to a new table  
- The final Mean and Standard Deviation calculations are performed resulting in the Bank Angle metrics  


### Citation
Bailey, P., Ochoski, N. Pouslen, F.