---
SUBSTRATE COMPOSITION
---
  


## Background/Rationale
The distribution and size of stream bed particles provides an indication of potential bed load and mobility, fish cover, and the quality and quantity of spawning areas (Kondolf 1997; Bunte and Abt 2001; Bryce et al. 2008). A diversity of substrate sizes  provides energy refugia for fish and macroinvertebrates while porous substrate and channel morphology interact to increase hyporheic exchange. Fine sediments can fill in interstitial spaces between gravel and cobble resulting in an armoring of the stream bottom that reduces exchange with the hyporheic zone, decreases the quality of spawning habitat which can lead to poor egg survival (Figure 1; Jensen et al. 2009), lower emergence rates (Reiser and White 1988), and can also reduce cover/interstitial spaces used by juvenile salmonids for overwintering (Cunjack 1996). In the Pacific Northwest, much of the stream habitat monitoring in salmon and steelhead bearing streams occurs in coarse gravel and cobble bed streams that inherently have a wide range of substrate particles sizes (Bunte and Abt 2001).


![](http://i.imgur.com/3FZpFEo.jpg)
**Figure 1.** Example of A) substrate used by steelhead for spawning and B) excess fine sediment leading to a filling of interstitial spaces.
## Methods
>Substrate composition is measured using three different methods in the CHaMP protocol. These methods include:
>
> - Pebble Counts and Embeddedness Estimates
> - Ocular Estimates, and
> - Pool Tail Fines Grid Estimates
#### Pebble Counts and Embeddedness
>Within a site, 11 particles are measured with a gravelometer at 10 cross-sections (total of 110 pebbles) in fast-water turbulent and non-turbulent channel units. Particle measurements are grouped into sediment size classes (Figure 2).  
>
>![](http://i.imgur.com/I3EHixR.png)
**Figure 2.** Substrate size classes used for grouping pebble count measurements.

>Embeddedness for all cobble-sized particles (64 mm – 256 mm) is estimated by determining the percentage of the cobble’s surface that is buried below the surface of the streambed  and the percentage of fine sediment < 2 mm in the substrate immediately surrounding the cobble.
#### Ocular Estimates
>Visual estimates of substrate size class composition are conducted within each channel unit (Figure 3). Percent estimates within each channel unit are weighted by the unit areas to arrive at a site level estimate of substrate composition.
 
>![](http://i.imgur.com/dgt33e8.png)
**Figure 3.** Size classes used for grouping ocular estimates of substrate within each channel unit.

#### Pool Tail Fines
>Fine sediment <2 mm and particles from 2-6 mm are measured at the tail of Slow Water/Pool and Fast Water Non-Turbulent channel units using a fines grid (Figure 4). Measurements are done using a grid with 50 intersections at three locations within the tail. The percent of fines <2 mm and <6 mm for each grid is calculated by dividing the total number of by 50 (intersections) minus the number of non-measureable intersections and averaged across all grid measurements at a site. 
>
![](http://i.imgur.com/jHguOYw.jpg)
**Figure 4.** Measuring Pool Tail Fines using a fines grid and viewer.

## Metrics
### Pebble Counts and Embeddedness


|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Substrate: D16|SubD16   |mm	  |Substrate|Aux|
|Substrate: D50|SubD50      |mm	  |Substrate|Aux|
|Substrate: D84|SubD84       |mm	  |Substrate|Aux|
|Substrate: Embeddedness Avg|SubEmbed_Avg|Percent |Substrate|Aux|

#### Protocol Years
>Substrate D16, D50, D84: 2011-Present
>
>Substrate Embeddedness Avg: 2012-Present    
The Embeddedness calculation for 2011 did not include 
#### Definitions
>##### D16  
>Diameter of the 16th percentile particle.
>##### D50  
> Median (50th percentile) particle diameter.
>##### D84  
> Diameter of the 84th percentile particle.
>##### Embeddedness Avg  
> Average cobble embeddedness.
#### Calculations

>##### D16  
>Diameter of the 16th percentile particle.
>##### D50  
> Median (50th percentile) particle diameter.
>##### D84  
> Diameter of the 84th percentile particle.
>##### Embeddedness Avg  
> Average(percent buried x percent fines)
Note that Percent Fines is NULL when Percent buried is 0%.
----------

### Ocular Estimates

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Substrate Est: Boulders|SubEstBldr   |Percent	  |Substrate|Aux+Topo|
|Substrate Est: Cobbles|SubEstCbl      |Percent  |Substrate|Aux+Topo|
|Substrate Est: Coarse and Fine Gravel|SubEstGrvl|Percent|Substrate|Aux+Topo|
|Substrate Est: Sand and Fines|SubEstSandFines|Percent |Substrate|Aux+Topo|

#### Protocol Years
>2011-Present  

#### Definitions
>##### Substrate Est: Boulders  
>Percent of boulders (256-4000 mm) within the wetted site area.
>##### Substrate Est: Cobbles  
> Percent of cobbles (64-256 mm) within the wetted site area.
>##### Substrate Est: Coarse and Fine Gravel  
> Percent of coarse and fine gravel (2-64 mm) within the wetted site area.
>##### Substrate Est: Sand and Fines  
> Percent of sand and fine sediment (0.01-2 mm) within the wetted site area.

#### Calculations
>##### Substrate Est: Boulders  
>(Sum(Proportion of Boulders * Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100
>##### Substrate Est: Cobbles  
>(Sum(Proportion of Cobbles * Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100
>##### Substrate Est: Coarse and Fine Gravel  
>(Sum((Proportion of Coarse Gravel + Fine Gravel) * Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100
>##### Substrate Est: Sand and Fines  
>(Sum((Proportion of Sand + Fines) * Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100


----------
### Pool Tail Fines

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Substrate < 2mm|SubLT2   |Percent	  |Substrate|Aux|
|Substrate < 6mm|SubLT6   |Percent  |Substrate|Aux|

#### Protocol Years
>2011-Present  

#### Definitions
>##### Substrate < 2mm  
>Average percentage of pool tail substrates comprised of fine sediment <2 mm.
>##### Substrate < 6mm  
>Average percentage of pool tail substrates comprised of sediment <6 mm.

#### Calculations
>##### Substrate < 2mm  
>Average<sub>Grid1-*n* </sub>((count of fines <2 mm) / (50 - count of non-measurable grid intersections)) * 100

>##### Substrate < 6mm  
>Average<sub>Grid1-*n* </sub>((count of fines <2 mm + count of fines 2-6 mm) / (50 - count of non-measurable grid intersections)) * 100


----------
### Metric/Method Changes
> ##### Pebble Counts and Embeddedness  
> - From 2011-2012, 210 particles were measured. Starting in 2013, the number of measured particles was reduced to 110.
> - In 2011, cobble embeddedness was estimated as the percentage of a cobbles surface surrounded by fine sediment. Starting in 2012, the measurements of percent buried and the percent of the buried portion surrounded by fines were added to reduce observer variability.

> ##### Pool Tail Fines  
> - In 2011, fines were measured in the first 10 scour and plunge pools in the main channel. Starting in 2012, fines were measured in the first 10 scour and plunge pools in both the main channel and large side channels. If there were <10 pools at a site, additional fines measurements were conducted in fast water non-turbulent channel units in main channel.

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
>A reduction in channel complexity due to a lack of large woody debris has been identified as a factor limiting salmonid production in the Asotin Creek watershed. In 2012, after the initial CHaMP survey was completed, a series of Post Assisted Log Structures (PALS) were installed that are designed to increase channel complexity by disrupting flow paths and creating constriction forced pools, eddies, and bars. Prior to restoration at site ASW00001-SF-F3 P3BR on the S.F. Asotin Creek, pre-treatment ocular estimates show that the channel was dominated by cobble substrate (64-256 mm). Post treatment ocular estimates indicate that the PALS may be contributing to a reduction in particle sizes by slowing down water, sorting sediment, and creating more depositional features with smaller substrate such as bars. This can be seen by the significant decrease in cobbles and increase in course and fine gravels within the site (Figure 5).

>![](http://i.imgur.com/a6EVOpS.png)
**Figure 5.** Ocular substrate estimates at site ASW00001-SF-F3 P3BR illustrating a shift in size classes after restoration.