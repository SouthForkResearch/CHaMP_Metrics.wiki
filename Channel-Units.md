---
CHANNEL UNITS
---
  

## Background/Rationale  
Channel units provide the finest scale of resolution for which data is collected with the CHaMP protocol. The identification and delineation of channel units allows for summarizing habitat types important for fish at different life stages.

## Methods
>Channel units are classified using a two-tiered hierarchical system (modified from Hawkins et al., 1993). Tier I units are distinguished by gradient, bedform, relative stream velocity/flow, and/or turbulence and include four classes: Fast Water Turbulent, Fast Water Non-Turbulent, Slow Water/Pool, and Small Side Channels. Tier I Fast Water Turbulent and Slow Water/Pool units are further subdivided into Tier II subclasses.
![](http://i.imgur.com/8FrMuGO.png)
**Figure 1.** Characteristics defining Tier I channel unit types and dichotomous key outlining two-tiered hierarchical classification.


1. At the site, delineate channel unit boundaries and classify based on two-tiered hierarchical system. Each channel unit is attributed to a *Channel Segment Number*.
2. Measure channel unit attributes within each channel unit boundary.  
	Measured attributes include:
	- Large Woody Debris
	- Fish Cover
	- Ocular Substrate
	- Pebble Counts/Substrate Embeddedness (Fast Water Turbulent Units only)
	- Pool Tail Fines (Slow Water/Pools only)  
3. Survey channel unit boundaries for incorporation in the topographic survey.
4. During post-processing of topographic data, delineate channel unit boundaries in GIS and clip to the wetted polygon.
5. The topographic data is processed through the River Bathymetry Toolkit (RBT) which attributes Tier I and II channel unit classifications to unit polygons and derives unit dimensional measurements.
6. To calculate residual pool depth, the maximum and pool tail depth for each Slow Water/Pool delineated unit is derived from the thalweg (**LINK THALWEG METHOD PAGE**).

>![Channel Unit Image](http://i.imgur.com/U1rZnkI.jpg)
<span style="color:black;font-family:Calibri lite;font-size:14;"> **Figure 2.** Channel Unit boundaries delineated at a site are surveyed and transferred to the topographic survey during post-processing where channel unit metrics can be calculated.

![](http://i.imgur.com/W2qTSYn.jpg)
**Figure 3.** Examples of different Tier I and II channel unit types.

## Metrics
#### Tier I Channel Unit Frequencies

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Slow Water/Pool Frequency|SlowWater_Freq   |Count/100m	  |Instream Structural Complexity|Topo+Aux|
|Fast Turbulent Frequency    |FstTurb_Freq     |Count/100m	  |Instream Structural Complexity|Topo+Aux|
|Fast Non Turbulent Frequency|FstNT_Freq       |Count/100m	  |Instream Structural Complexity|Topo+Aux|

#### Protocol Years
>2011-Present  

#### Definition
> Number of Tier 1 channel unit type (Slow Water/Pool, Fast Turbulent, Fast Non Turbulent) per 100 meters.

	Note: Tier II Off-Channel units are not included in Tier I Slow Water/Pool frequency calculations.

#### Calculation
>(Count of Tier I Type / site length) * 100  

----------

#### Tier I Channel Unit Volumes


|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Slow Water/Pool Volume   |SlowWater_Vol   |m<sup>3</sup>	  |Instream Structural Complexity|Topo+Aux|
|Fast Turbulent Volume    |FstTurb_Vol     |m<sup>3</sup>	  |Instream Structural Complexity|Topo+Aux|
|Fast Non Turbulent Volume|FstNT_Vol       |m<sup>3</sup>	  |Instream Structural Complexity|Topo+Aux|

#### Protocol Years
>2011-Present 
 

#### Definition
> Total wetted volume of Tier I channel unit type (Slow Water/Pool, Fast Turbulent, Fast Non Turbulent) at a site.

#### Calculation
>Within each Tier I channel unit type boundary: sum((water surface elevation - bed elevation) x 0.1m<sup>2</sup>)  
>The volume for each raster cell within a channel unit type is calculated by subtracting the elevation of the stream bed (DEM) from the elevation of the water surface (WSDEM). The elevation difference in each cell is multiplied by the area of each cell.


----------

### Tier I Channel Unit Percents

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Slow Water/Pool Percent   |SlowWater_Pct   |Percent	  |Instream Structural Complexity|Topo+Aux|
|Fast Turbulent Percent    |FstTurb_Pct     |Percent	  |Instream Structural Complexity|Topo+Aux|
|Fast Non Turbulent Percent|FstNT_Pct       |Percent	  |Instream Structural Complexity|Topo+Aux|

#### Definition		
> Percent of wetted area that is identified as a Tier I channel unit type (Slow Water/Pool, Fast Turbulent, Fast Non Turbulent).

#### Calculation
>(Total Tier I Area / Site Wetted Area) * 100

### Residual Pool Depth

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Residual Pool Depth   |PoolResidDpth  |m	  |Instream Structural Complexity|Topo+Aux|
|Unit Depth Max   |DpthThlwg_Max   |m   |    |Topo+Aux|
|Thalweg Exit Depth   |DpthThlwgExit   |m   |    |Topo+Aux|

#### Protocol Years
>2011-Present  

#### Definition
> The average difference between the maximum depth and downstream end depth of all Tier I Slow Water/Pool channel units 


#### Calculation
>Average of (pool max depth - pool tail (exit) depth) for all Slow Water/Pool units 

----------
## [Metric/Method Changes](https://www.dropbox.com/s/06nko5nojxklpfx/CHaMP%20timeline%20of%20changes%20in%20data%20collection%20and%20summary_20150410_11292016.xlsx?dl=0)

## Metric Reliability
>Link to Variance Decomposition/Repeat Survey Results.
## References
>Hawkins, C.P., Kershner, J.L., Bisson, P.A., et al., 1993. A hierarchical approach to classifying stream habitat features. Fisheries 18, 3–12.  




## Applicability Example
>Floodplain connectivity and instream channel complexity have been identified as Ecological Concerns limiting steelhead and Spring Chinook populations in the Tucannon River basin. To address this Ecological Concern, two types of restoration actions have been implemented within the basin; levee removal and large wood placement.

>Within Project Area 26 on the mainstem Tucannon River, a levee was removed in 2011 to improve floodplain connectivity and large wood structures were installed in 2012 to increase channel complexity. CHaMP surveys were completed before restoration implementation in both 2011 and 2012 and have been done in each subsequent year since implementation at site CBW05583-203211.

>Results comparing 2012 (pre-treatment) to 2013 and 2014 (post large wood treatment) indicate an increase in Slow Water/Pool Percentage at the site from 2012-2014 (Figure 4). Geomorphic Change Detection results comparing topography from 2011 to 2014 also indicate pool forming scour near large wood structure locations (Figure 5).


>![](http://i.imgur.com/hScM61d.png)
**Figure 4.** Changes in Slow Water/Pool Percentage from 2011-2014 at CHaMP site CBW05583-203211 on the mainstem Tucannon River in response to treatment actions.  


>![](http://i.imgur.com/gLR1lRm.png)
>**Figure 5.** Geomorphic Change Detection results at CHaMP site CBW05583-203211 indicating pool forming scour near placed large wood structures. 