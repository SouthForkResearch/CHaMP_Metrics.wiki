# Site Shape
---
WETTED AREAS & VOLUMES
---

### Background/Rationale
Stage specific (low flow, bankfull) areas and volumes are used to quantify the amount of habitat available to fish and can be summarized from the channel unit scale to the site scale. These attributes describe the dimensions of the stream channel and are also used to standardize site level summaries such as fish cover and substrate measurements. Changes in wetted area and volume at a site will change over short time scales based on discharge while longer term changes in these dimensions may be an indication of changes to the morphology of the stream channel potentially due to aggradation, incision, widening, scouring or other factors such as beaver dams or restoration.

## Methods
>Wetted and bankfull areas and wetted volume are derived from the topographic survey data.

> 

>During topographic data collection, edge of water and bankfull x, y, and z  point coordinates are surveyed. These coordinates are used to determine the wetted and bankfull extents during post-processing by raising the water level within the Detrended DEM in the CHaMP Topographic Toolbar to determine the best fit based on topography and survey point locations (Figure 1). This results in a wetted and bankfull polygon from which area can be calculated. Channel unit boundaries, once delineated are clipped to the wetted extent.

>![](http://i.imgur.com/v8CG0j1.png)
> **Figure 1.** Wetted (A) and bankfull (B) extents are determined using surveyed edge of water and bankfull points in conjunction with the Detrended DEM.
> 
> To determine volume, edge of water and bankfull point elevations are interpolated within the wetted extent to produce a Water Surface Elevation DEM (Figure 2; WSEDEM). Topographic DEM elevations are subtracted from Water Surface DEM elevations to produce water depths. Site volume m<sup>3</sup>) is derived by multiplying each water depth raster cell by the cell area (0.01 m<sup>2</sup>) and summing it over the entire site.
> 
![](http://i.imgur.com/I7TS1Lw.png)
> **Figure 2.** The Water Surface DEM (A) is used to calculate water depths (B) from which wetted volumes can be derived.

## Metrics
### Wetted and Bankfull Area


|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Wetted Area|Area_Wet   |m<sup>2</sup>	  |Habitat Quantity|RBT|
|Bankfull Area|Area_Bf     |m<sup>2</sup>	  |Habitat Quantity|RBT|

#### Protocol Years
>2011-Present  

#### Definitions
>##### Wetted Area  
>Total wetted area of a site at the time of sampling.
>##### Bankfull Area  
>Total bankfull area of a site.

#### Calculations
>##### Wetted Area  
>Total wetted surface area is calculated from the Water Extent polygon created by crews during post-processing of the topographic survey in GIS ([CHaMP Topo Toolbar](http://champtools.northarrowresearch.com/)).

>##### Bankfull Area  
>Total bankfull surface area is calculated from the Bankfull polygon (bankfull extent) created by crews during post-processing of the topographic survey in GIS ([CHaMP Topo Toolbar](http://champtools.northarrowresearch.com/)).

----------
### Wetted and Bankfull Volume

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Wetted Volume|WetVol   |m<sup>3</sup>	  |Habitat Quantity|RBT|
|Bankfull Volume|BfVol    |m<sup>3</sup>	  |Habitat Quantity|RBT|

#### Protocol Years
>2011-Present  

#### Definitions
>##### Wetted Volume  
>Total site wetted volume at the time of sampling.
>##### Bankfull Volume  
>Total bankfull volume at a site.

#### Calculations
>##### Wetted Volume
>sum((Water Surface DEM elevation<sub>raster cell 1-*n* </sub> - Topographic DEM elevation<sub>raster cell 1-*n* </sub>) * 0.01<sub>(cell area)</sub>)
>
>##### Bankfull Volume
>sum((Bankfull DEM elevation<sub>raster cell 1-*n* </sub> - Topographic DEM elevation<sub>raster cell 1-*n* </sub>) * 0.01<sub>(cell area)</sub>)


----------
### Channel Unit Areas and Volumes

> For information on channel unit areas and volumes, refer to the Channel Units page.
* [Channel Units](https://github.com/SouthForkResearch/CHaMP_Metrics/wiki/ChannelUnits)

----------
### [Metric/Method Changes](https://www.dropbox.com/s/06nko5nojxklpfx/CHaMP%20timeline%20of%20changes%20in%20data%20collection%20and%20summary_20150410_11292016.xlsx?dl=0)
		Refer to Appendix H: Revising the Protocol in the 2015 CHaMP Protocol P.127
### Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS
### Metric Applications



### References


### Applicability Example
