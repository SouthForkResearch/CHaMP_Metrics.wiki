#Site Shape
---
Lengths
---

### Background/Rationale
Lengths describe the longitudinal extent of a site and can be used to standardize metrics. For example, Thalweg Site Length is used to calculate gradient and sinuosity. Wetted Site Length is used to standardized frequency metrics such as Large Woody Debris frequency (count/100m) and channel unit frequencies (i.e., Slow Water/Pools/100m).  

## Methods
>All lengths are derived from the topographic data and calculated by the River Bathymetry Toolkit.
>
>Wetted and bankfull site lengths are calculated from the wetted and bankfull centerlines. Centerlines are derived from the wetted and bankfull extents which in turn are generated from the topographic data (Figure 1). Centerlines can cross bar features/non-qualifying islands (below bankfull) but diverge around qualifying islands (above bankfull) creating centerlines for both the main channel and side channels.
>
>The thalweg site length is calculated from a thalweg line generated from the topographic data using an algorithm which is based on a cost path analysis of the DEM (using distance and depth; Figure 1). The thalweg is always contained within the wetted extent.

> ![](http://i.imgur.com/M0DALbO.png)
> **Figure 1.** Examples of the wetted mainstem and side channel centerlines (A), bankfull mainstem and side channel centerlines (B), and thalweg derived from the topographic data and used to calculate site lengths.


## Metrics
### Wetted and Bankfull Area


|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Wetted Site Length|Lgth_Wet  |m	  |n/a|RBT|
|Bankfull Site Length|Lgth_Bf    |m	  |n/a|RBT|
|Thalweg Site Length|Lgth_Thlwg   |m	  |n/a|RBT|
|Wetted Channel Total Length|Lgth_WetChnl   |m  |n/a|RBT|
|Bankfull Channel Total Length|Lgth_BfChnl   |m  |n/a|RBT|
#### Protocol Years
>2011-Present  

#### Definitions
>#####Wetted Site Length
>Total wetted area of a site at the time of sampling.
>#####Bankfull Site Length
>Total bankfull area of a site.
>#####Thalweg Site Length
>Total bankfull area of a site.
>#####Wetted Channel Total Length
>Total bankfull area of a site.
>#####Bankfull Channel Total Length
>Total bankfull area of a site.


#### Calculations
>#####Wetted Area
>Total wetted surface area derived from GIS.
>#####Bankfull Area
>Total bankfull surface area derived from GIS.

----------
### Wetted and Bankfull Volume

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Wetted Volume|WetVol   |m<sup>3</sup>	  |Habitat Quantity|RBT|
|Bankfull Volume|BfVol    |m<sup>3</sup>	  |Habitat Quantity|RBT|

#### Protocol Years
>2011-Present  

#### Definitions
>#####Wetted Volume
>Total site wetted volume at the time of sampling.
>#####Bankfull Volume
>Total bankfull volume at a site.

#### Calculations
>#####Wetted Volume
>sum((Water Surface DEM elevation<sub>raster cell 1-*n* </sub> - Topographic DEM elevation<sub>raster cell 1-*n* </sub>) * 0.01<sub>(cell area)</sub>)
>
>#####Bankfull Volume
>sum((Bankfull DEM elevation<sub>raster cell 1-*n* </sub> - Topographic DEM elevation<sub>raster cell 1-*n* </sub>) * 0.01<sub>(cell area)</sub>)


----------
### Channel Unit Areas and Volumes

> For information on channel unit areas and volumes, refer to the Channel Units page.


----------
### Metric/Method Changes
		Refer to Appendix H: Revising the Protocol in the 2015 CHaMP Protocol P.127
### Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS
### Metric Applications
Thalweg Length - gradient, sinuosity
Wetted centerline - channel unit frequency, lwd frequency, braidedness, side channel length
Bankfull centerline - 


### References


### Applicability Example
