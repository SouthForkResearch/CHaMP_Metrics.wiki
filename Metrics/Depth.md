---
title: DEPTH
section: Metric Group
---

##### Metric Category: Site Shape  

## Background/Rationale:   
  Depth is one of two variables that are used to describe the cross sectional form of a channel. Adjustments in depth often occur concomitantly with width adjustments. Depth is a diagnostic of the bedform of the channel. Adjustments in depth occur over short time scales i.e. duration of a flood to years.  

#### Definition:    
 There are four types of depth metrics included in this metric family. Three of the four metrics are stage dependent; residual pool depth is not stage dependent.


### Metrics: 
|Metric Name|Metric Short Name|Unit of Measure|Engine|CMID
|:----|:---|:---|:---|:---|
|Residual Pool Depth|PoolResidDpth|Meter|RBT|464
|Wetted Depth SD|DpthWet_SD|Meter|RBT|465
|Thalweg Depth Avg|DpthThlwg_Avg|Meter|RBT|355
|Thalweg Depth CV|DpthThlwg_UF_CV|ratio|RBT|357
|CenterlineDepthProfileFilteredCV|CL_CV|ratio|RBT|358
|CenterlineDepthProfileFilteredMean|DpthCL_Avg|meter|RBT|359

### Methods:   

>need to insert link to protocol page.

##### Protocol Years:   2011-present  


### Calculation:   
>1. The Residual Pool Depth is the average difference of the maximum depth and downstream end depth of all Slow-Water/Pool channel units for a site.  The downstream depth is extracted from the raster cell where the thalweg and downstream edge of the channel unit meet.
>2. The standard deviation of the wetted depth (Wetted Depth SD) is the the average distance from the mean of all cells in the water depth raster at a site. The water depth is the difference between the water surface elevation DEM (WSDEM) and the bed topography DEM (DEM) for each 10 cm pixel.
>3. The mean of the thalweg depth (Thalweg Depth Avg) at a site is calculated by subtracting the stream bed elevation (DEM) from the water surface elevation (WSDEM) at each cross-section along the thalweg. If a thalweg crosses a location of the DEM where no data is available, these 'no data values' are removed (filtered) and then depths are averaged across the entire site. See "insert hyperlink here." for thalweg generation description.
>4. The coefficient of variation of the thalweg (Thalweg Depth CV)... insert definition.
>5. The coefficient of the centerline (CenterlineDepthProfileFilteredCV) is the... (insert definition).
>6. The mean wetted centerline depth (CenterlineDepthProfileFilteredMean) at a site is calculated by subtracting the stream bed elevation (DEM) from the water surface elevation (WSDEM) at each cross-section along the wetted centerline. If a centerline crosses a location of the DEM where no data is available, these 'no data values' are removed (filtered) and then depths are then averaged across the entire site.  See (insert hyperlink here) for wetted centerline generation description.

### Metric/Method Changes

>(need to insert insert link to page with metric/method changes over time.)

### Metric Diagnostics  

>(insert link to page w/ variance decomposition results for all metrics/years.)

### Metric Applications  

>In conjunction with other geomorphic attributes of a channel, changes in depth can be used to track changes to either natural variation or human impacts or both. Depth is multiplied by area to to calculate the volume at a site, both water volume and bankfull volume. the coefficient of variation of the thalweg depth has been used as a metric to describe the bedform complexity at a site. Depth is also used as a diagnostic of geomorphic character and condition when width is dived by it. Residual pool depth is calculated at sites monitored by other big monitoring programs i.e., PIBO, AREMP, etc.

### References  
>Knighton (1998)
>
>(need to insert additional references.)
