#Site Shape
---
WETTED AREAS & VOLUMES
---

### Background/Rationale
Stage specific (low flow, bankfull) areas and volumes are used to quantify the amount of habitat available to fish and can be summarized from the channel unit scale to the site scale. These attributes describe the dimensions of the stream channel and are also used to standardize site level summaries such as fish cover and substrate measurements. Changes in wetted area and volume at a site will change over short time scales based on discharge while longer term changes in these dimensions may be an indication of changes to the morphology of the stream channel that may be due to aggradation, incision, widening, scouring or other factors such as beaver or restoration.

## Methods
>Wetted and bankfull areas and wetted volume are derived from the topographic survey data.

> During topographic data collection, edge of water and bankfull x, y, and z  point coordinates are collected (Figure). During post-processing of the topographic data, the surveyed points are used to determine the wetted and bankfull extent by raising the water level within the Detrended DEM (Figure???) 
> 
> Steps, survey in wetted, detrended, best fit (bathtub) = area. Volume by interpolating water surface = depths


**Figure 1.** Planform and longitudinal profile view of water surface elevations used to derive gradient from topographic survey data.

## Metrics
### Pebble Counts and Embeddedness


|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Wetted Area|Area_Wet   |mm	  |Substrate|Aux|
|Bankfull Area|Area_Bf     |mm	  |Substrate|Aux|
|Substrate: D84|SubD84       |mm	  |Substrate|Aux|
|Substrate: Embeddedness Avg|SubEmbed_Avg|Percent |Substrate|Aux|

#### Protocol Years
>2011-Present  

#### Definitions
>#####D16
>Diameter of the 16th percentile particle.
>#####D50
> Median (50th percentile) particle diameter.
>#####D84
> Diameter of the 84th percentile particle.
>#####Embeddedness Avg
> Average cobble embeddedness.
#### Calculations
>#####D16
>Diameter of the 16th percentile particle.
>#####D50
> Median (50th percentile) particle diameter.
>#####D84
> Diameter of the 84th percentile particle.
>#####Embeddedness Avg
> Average(percent buried x percent fines)

----------

### Ocular Estimates

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Substrate Est: Boulders|SubEstBldr   |Percent	  |Substrate|Aux+RBT|
|Substrate Est: Cobbles|SubEstCbl      |Percent  |Substrate|Aux+RBT|
|Substrate Est: Coarse and Fine Gravel|SubEstGrvl|Percent|Substrate|Aux+RBT|
|Substrate Est: Sand and Fines|SubEstSandFines|Percent |Substrate|Aux+RBT|

#### Protocol Years
>2011-Present  

#### Definitions
>#####Substrate Est: Boulders
>Percent of boulders (256-4000 mm) within the wetted site area.
>#####Substrate Est: Cobbles
> Percent of cobbles (64-256 mm) within the wetted site area.
>#####Substrate Est: Coarse and Fine Gravel
> Percent of coarse and fine gravel (2-64 mm) within the wetted site area.
>#####Substrate Est: Sand and Fines
> Percent of sand and fine sediment (0.01-2 mm) within the wetted site area.

#### Calculations
>#####Substrate Est: Boulders
>Sum((proportion of Boulders<sub>1-*n* </sub> * channel unit area<sub>1-*n* </sub>) / (sum of all channel unit areas<sub>1-*n* </sub>)) * 100
>#####Substrate Est: Cobbles
>Sum((proportion of Cobbles<sub>1-*n* </sub> * channel unit area<sub>1-*n* </sub>) / (sum of all channel unit areas<sub>1-*n* </sub>)) * 100
>#####Substrate Est: Coarse and Fine Gravel
>Sum(((proportion of Coarse Gravel + Fine Gravel<sub>1-*n* </sub>) * channel unit area<sub>1-*n* </sub>) / (sum of all channel unit areas<sub>1-*n* </sub>)) * 100
>#####Substrate Est: Sand and Fines
>Sum(((proportion of Sand + Fines<sub>1-*n* </sub>) * channel unit area<sub>1-*n* </sub>) / (sum of all channel unit areas<sub>1-*n* </sub>)) * 100

----------
### Pool Tail Fines

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Substrate < 2mm|SubLT2   |Percent	  |Substrate|Aux|
|Substrate < 6mm|SubLT6   |Percent  |Substrate|Aux|

#### Protocol Years
>2011-Present  

#### Definitions
>#####Substrate < 2mm
>Average percentage of pool tail substrates comprised of fine sediment <2 mm.
>#####Substrate < 6mm
>Average percentage of pool tail substrates comprised of sediment <6 mm.

#### Calculations
>#####Substrate < 2mm
>Average<sub>Grid1-*n* </sub>((count of fines <2 mm) / (50 - count of non-measurable grid intersections)) * 100

>#####Substrate < 6mm
>Average<sub>Grid1-*n* </sub>((count of fines <2 mm + count of fines 2-6 mm) / (50 - count of non-measurable grid intersections)) * 100


----------
### Metric/Method Changes
		Refer to Appendix H: Revising the Protocol in the 2015 CHaMP Protocol P.127
### Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS
### Metric Applications
>In conjunction with other geomorphic attributes, substrate metrics can be used to track changes at a site over time, either  by natural variation, human impacts, or both.


>Substrate measurements and metrics also provide inputs to models. For example:
>
> - D84 from pebble counts is used as an input to provide a roughness estimate for running hydraulic models.
> - Ocular substrate estimates at the channel unit level are used as inputs to habitat suitability modeling.



### References
>Bryce, S. A., G. A. Lomnicky, P. R. Kaufmann, L. S. McAllister, and T. L. Ernst. 2008. Development of Biologically Based Sediment Criteria in Mountain Streams of the Western United States. North American Journal of Fisheries Management 28:1714-1724.
>
>Bunte, K., and S. R. Abt. 2001. Sampling surface and subsurface particle-size distributions in wadeable gravel- and cobble-bed streams for analyses in sediment transport, hydraulics, and streambed monitoring. General Technical Report. RMRS-GTR-74. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 428 p.
>
>Cunjack, R. A. 1996. Winter habitat of selected stream fishes and potential impacts from land-use activity. Canadian Journal of Fisheries and Aquatic Sciences 53:267–282.
>
>Heitke, J.D., E.J. Archer, D.D. Dugaw, B.A. Bouwes, E.A. Archer, R.C. Henderson, and J.L. Kershner. 2008. Effectiveness monitoring for streams and riparian areas: sampling protocol for stream channel attributes. PACFISH/INFISH Biological Opinion (PIBO) Effectiveness Monitoring Program, Logan, UT.

>Jensen, D.W., E. A. Steel, A.H. Fullerton, and G.R. Pess. 2009. Impact of Fine Sediment on Egg-To-Fry Survival of Pacific Salmon: A Meta-Analysis of Published Studies. Reviews in Fisheries Science, 17: 3, 348 -359. DOI: 10.1080/10641260902716954URL: http://dx.doi.org/10.1080/10641260902716954
>

>Kondolf, G. M. 1997. Application of the pebble count: Notes on purpose, methods and variants. Journal of the American Water Resources Association 38:79-87.

>Peck, D. V., Herlihy, A. T., Hill, B. H., Hughes, R. M., Kaufmann, P. R., Klemm, D.J., Lazorchak, J. M., McCormick, F. H., Peterson, S. A., Ringold, P. L., Magee, T. & Cappaert, M. R..  2005.  Environmental Monitoring and Assessment Program - Surface Waters Western Pilot Study: Field Operations Manual for Wadeable Streams. EPA Report EPA 600/R-05/xxx, U.S. Environmental Protection Agency, Office of Research and Development, Washington, DC.

>Reiser, D.W., and R.G. White. 1988. Effects of Two Sediment Size-Classes on Survival of Steelhead and Chinook Salmon Eggs. North American Journal of Fisheries Management 1988; 8: 432-437. doi: 10.1577/1548-8675(1988)008<0432:EOTSSC>2.3.CO;2


### Applicability Example


![](http://i.imgur.com/a6EVOpS.png)