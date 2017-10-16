---
SIDE CHANNELS
---
## Background/Rationale
Side channels are an important component of salmonid habitat and offer a diversity of aquatic habitats within a stream corridor. The use of side channels by juvenile salmonids often provides slower water velocities and refuge during high flows, moderated water temperatures, and increased food availability which all favor growth (Beechie et al 1994, Sommer et al 2001, Ebersole et al 2003, Jeffres et al 2008).

The presence of side channels is an indicator of Peripheral and Transitional Habitats (i.e., Side Channel Conditions; Figure 1).

![](http://i.imgur.com/TftAibW.jpg)
**Figure 1.** Side channels along the Tucannon River, WA.

## Methods
>A side channel is separated from the main channel by an island.  Side channels and their associated islands are extremely diverse; consequently CHaMP utilizes a set of rules so that technicians can categorize and survey them in a repeatable manner.  A qualifying side channel must meet two criteria:

> 1. Side channel must be separated from another channel by an island that is ≥ the bankfull elevation in height.

>  - This island’s length must be ≥ the average bankfull width.  At small sites that are 120 m in length, an island must be ≥ 6 m long to qualify.

>  - If the island is shorter than the average bankfull width (or < 6 m at small sites), the channel is considered part of the adjacent channel.

>  - If a channel is separated from another channel by a bar (an island-type feature < bankfull elevation) or boulder, then consider the side channel part of the adjacent channel.


> 2. Side channel must be located within the active bankfull channel.
Side channels within the active bankfull channel are subdivided into two categories:

>  - Large side channel: Has between 16% and 49% of the total site streamflow at either end.

>  - Small side channel: Has < 16% flow at both ends.  Small side channels may be dry.

>Non-qualifying side channels are located outside the active bankfull channel and are not included in the survey.

>At a site, qualifying side channels are attributed with a "size" designation (large or small; Figure 2) and a unique channel segment number. Channel units are delineated within each qualifying side channel. For large side channels, individual channel units (i.e., Slow Water/Pool, Fast Turbulent, etc.) are classified and delineated. For small side channels, the entire side channel is classified as a Small Side Channel unit.

>![](http://i.imgur.com/iwzQWwZ.png)
**Figure 2.** Example of large and small side channel delineations at CHaMP site CBW05583-481459 on the Tucannon River.


 
## Metrics

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Wetted Large Side Channel Area|WetSCL_Area |m<sup>2</sup>	  |Side Channel Conditions|Aux+Topo|
|Wetted Small Side Channel Area|WetSCS_Area |m<sup>2</sup>|Side Channel Conditions|Aux+Topo|
|Wetted Side Channel Percent By Area|WetSC_Pct |Percent|Side Channel Conditions|Aux+Topo|

#### Protocol Years
>2014-Present  

#### Definitions
>##### Wetted Large Side Channel Area
>Sum of channel unit areas within a large side channel.
>##### Wetted Small Side Channel Area
>Sum of channel unit areas classified as Small Side Channel units.
>##### Wetted Side Channel Percent By Area
>Ratio of the total area of channel units in side channels (both large and small) divided by the total area of channel unit polygons at a site.

#### Calculations
>##### Wetted Large Side Channel Area
>Sum(channel unit areas<sub>large side channel</sub>)
>##### Wetted Small Side Channel Area
>Sum(channel unit areas<sub>small side channel</sub>)
>##### Wetted Side Channel Percent By Area
>((Sum(channel unit areas<sub>large side channel</sub>) + Sum(channel unit areas<sub>small side channel</sub>)) / Sum(channel unit areas <sub>main channel + large side channel + small side channel</sub>)) * 100

## Metric/Method Changes
> From 2011-2013, small side channels (<16%) were not classified as channel units. Therefore side channel metrics for these years to not incorporate Small Side Channel units in the calculation. Starting in 2014, Small Side Channels units were classified and delineated as part of the auxiliary and topographic surveys.

## Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS

## Metric Application(s)
		Describe model inputs or how data can be used

## References
>Beechie, T. J., E. M. Beamer, and L. Wasserman. 1994. Estimating coho salmon rearing habitat and smolt production losses in a large river basin, and implications for habitat restoration. North American Journal of Fisheries Management 14:797–811.

>Ebersole, J. L., W. J. Liss, and C. A. Frissell. 2003. Thermal heterogeneity, stream channel morphology, and salmonid abundance in northeastern Oregon streams. Canadian Journal of Fisheries and Aquatic Sciences 60:1266–1280

>Jeffres, C. A., J. J. Opperman, and P. B. Moyle. 2008. Ephemeral ﬂoodplain habitats provide best growth conditions for juvenile Chinook salmon in a California River.Environmental Biology of Fishes 83:449–458

>Sommer, T. R., M. L. Nobriga, W. C. Harrel, W. Batham, andW. J. Kimmerer. 2001. Floodplain rearing of juvenile Chinooksalmon: evidence of enhanced growth and survival. CanadianJournal of Fisheries and Aquatic Sciences 58:325–333.

>Swales, S. and C. D. Levings. 1989. Role of off-channel ponds in the life cycle of coho salmon (Oncorhynchus kisutch) and other juvenile salmonids in the Coldwater River, British Columbia. Can J. Fish. Aquatics. Sci. 46:232-242. 
