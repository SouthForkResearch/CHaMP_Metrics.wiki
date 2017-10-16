# Site Shape
---
Lengths
---

### Background/Rationale
Lengths describe the longitudinal extent of a site and can be used to standardize metrics. For example, Thalweg Site Length is used to calculate gradient and sinuosity and Wetted Site Length is used to standardized frequency metrics such as Large Woody Debris frequency (count/100m) and channel unit frequencies (i.e., Slow Water/Pools/100m). Comparing site lengths within and between sampling events can also be used as a quality assurance check.  

## Methods
>All lengths are derived from the topographic data and calculated by the Topo Engine (formerly by the River Bathymetry Toolkit).
>
>Wetted and bankfull site lengths are calculated from the wetted and bankfull centerlines. Centerlines are derived from the wetted and bankfull extents which in turn are generated from the topographic data (Figure 1). Centerlines can cross bar features/non-qualifying islands (below bankfull) but diverge around qualifying islands (above bankfull) creating centerlines for both the main channel and side channels.
>
>The thalweg site length is calculated from a thalweg line generated from the topographic data using an algorithm which is based on a cost path analysis of the DEM (using distance and depth; Figure 1). The thalweg is always contained within the wetted extent.

> ![](http://i.imgur.com/M0DALbO.png)
> **Figure 1.** Examples of the wetted mainstem and side channel centerlines (A), bankfull mainstem and side channel centerlines (B), and thalweg (C) derived from the topographic data and used to calculate site lengths.

## Metrics

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Wetted Site Length|Lgth_Wet  |m	  |n/a|Topo|
|Bankfull Site Length|Lgth_Bf    |m	  |n/a|Topo|
|Thalweg Site Length|Lgth_Thlwg   |m	  |n/a|Topo|
|Wetted Channel Total Length|Lgth_WetChnl   |m  |n/a|Topo|
|Bankfull Channel Total Length|Lgth_BfChnl   |m  |n/a|Topo|
#### Protocol Years
>2011-Present  

#### Definitions
>##### Wetted Site Length
>The total length of the mainstem wetted centerline derived from the wetted polygon.
>##### Bankfull Site Length
>The total length of the mainstem bankfull centerline derived from the bankfull polygon.
>##### Thalweg Site Length
>The total length of the thalweg at a site.
>##### Wetted Channel Total Length
>Total length of the mainstem and side channel centerlines derived from the wetted polygon.
>##### Bankfull Channel Total Length
>Total length of the mainstem and side channel centerlines derived from the bankfull polygon.


#### Calculations
>##### Wetted Site Length
>Mainstem wetted centerline length derived from GIS.
>##### Bankfull Site Length
>Mainstem bankfull centerline length derived from GIS.
>##### Thalweg Site Length
>Thalweg length derived from GIS.
>##### Wetted Channel Total Length
>Wetted centerline mainstem length + centerline length(s) derived from GIS.
>##### Bankfull Channel Total Length
>Bankfull centerline mainstem length + centerline length(s) derived from GIS.

----------
### [Metric/Method Changes](https://www.dropbox.com/s/06nko5nojxklpfx/CHaMP%20timeline%20of%20changes%20in%20data%20collection%20and%20summary_20150410_11292016.xlsx?dl=0)
>From 2011-2013, the wetted and bankfull centerlines only included the main channel. Small Side Channels were not identified as unique channel units in the field and centerlines did not split around qualifying island. Surveys are currently being updated to include both mainstem and side channel centerlines where applicable. For additional information on changes to data collecten methods, refer to Appendix H: Revising the Protocol in the 2015 CHaMP Protocol P.127.
>
### Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS

### Metric Applications
>Metrics that use site lengths as part of calculations include:
>
>|Metric Name|Site Length Metric Used in Calculation|
>|:---|:---|
>|Gradient|Thalweg Length|
>|Sinuosity|Thalweg Length|
>|Slow Water Frequency|Wetted Site Length|
>|Fast Turbulent Frequency|Wetted Site Length|
>|Fast NonTurbulent Frequency|Wetted Site Length|
>|Large Wood Frequency: Wetted|Wetted Site Length|
>|Large Wood Frequency: Bankfull|Wetted Site Length|
>|Wetted Channel Braidedness|Wetted Site Length & Wetted Channel Total Length|
>|Bankfull Channel Braidedness|Bankfull Site Length & Wetted Channel Total Length| 


### References


### Applicability Example
