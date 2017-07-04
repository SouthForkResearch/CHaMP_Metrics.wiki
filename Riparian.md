---
RIPARIAN COVER
---

## Background/Rationale
Riparian vegetation influences many aspects of a stream's hydrology and morphology that are important for salmonids. Riparian vegetation provides shade which in turn affects temperature and primary production (Figure 1). Naiman et al. (1992) indicated that in the Pacific Northwest 1%-3% of light makes it to headwater streams and increases to 10-25% in wider mid-order streams. Vegetation also acts as insulation and mediates heat gains and losses, which reduce lethal temperatures in the summer and anchor ice formation in the winter. Riparian vegetation stabilizes stream banks by binding soil particles together with their roots structures, and promotes the development of undercut banks. During high flows, grasses, sedges, rushes, and stems and branches increase roughness and dissipate energy, as well as protect and rebuild stream banks, allowing existing channels to become narrower and deeper. Vegetation can capture sediments and may also prevent mass wasting events (Naiman et al. 2005). The riparian zone also contributes organic nutrients through leaf litter and wood, thus regulating the influx of nutrients and the contribution of large wood to streams (Bisson et al. 1987).

![](http://i.imgur.com/TI3KjMj.jpg)
**Figure 1.** Differences in riparian vegetation influence many aspects of the stream environment including temperature, morphology, and organic inputs.

## Methods

>Riparian cover is evaluated at 10 plots (10m x 10m) located at 5 transects (1, 6, 11, 16, and 21) within the site.  Plots on both the right and left banks are centered on each transect, and extend away from the stream starting at the edge of the bankfull channel.

>Within each plot, cover is visually assessed within three vertical layers: canopy layer (> 5 m), understory layer (0.5 to 5 m), and a ground cover layer (< 0.5 m; Figure 2).  For each vertical layer, the areal cover that would cast a shadow if the sun was directly overhead is estimated and subdivided into vegetation type categories listed below. Estimates are rounded to the nearest 5%.

>![](http://i.imgur.com/IqkUHj6.jpg)
>**Figure 2.** Riparian cover is assessed within three vertical layers. The canopy layer (>5m), understory layer (0.5-5m), and ground layer (<5m).
>
>##### Canopy Layer (>5 m):  
- coniferous  
- deciduous
- broadleaf evergreen (i.e., Russian-olive) 
- dead woody vegetation 

> In addition to the vegetation types listed above, areal cover is estimated for: 1) large trees (> 0.3 m diameter at breast height (DBH)) and 2) small trees (< 0.3 m DBH). The sum of canopy layer by vegetation type must equal the sum of canopy layer by size.

>##### Understory Layer (0.5 - 5 m):  
- coniferous trees or shrubs   
- deciduous trees or shrubs  
- broadleaf evergreen (i.e., Oregon grape,  sagebrush, *ceanothus*)  
- forbs and grasses 
- dead woody vegetation 

>##### Ground Cover Layer (<0.5 m):  
- trees, woody shrubs and tree seedlings (including basal area of live or dead trees)
- forbs and grasses (includes moss and lichens)  
- bare dirt 
- duff or woody debris 
- rock

### Metrics
|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Riparian Cover: Big Tree|RipCovBigTree   |Percent	  |Riparian Condition|Aux|
|Riparian Cover: No Canopy|RipCovCanNone  |Percent	  |Riparian Condition|Aux|
|Riparian Cover: Coniferous|RipCovConif   |Percent	  |Riparian Condition|Aux|
|Riparian Cover: Understory|RipCovUstory|Percent |Riparian Condition|Aux|
|Riparian Cover: Ground|RipCovGrnd|Percent |Riparian Condition|Aux|
|Riparian Cover: Non-Woody|RipCovNonWood|Percent |Riparian Condition|Aux|
|Riparian Cover: Woody|RipCovWood|Percent |Riparian Condition|Aux|

#### Protocol Years
>2011-Present  

#### Definitions
>##### Riparian Cover: Big Tree   
Percent aerial coverage from big trees (>0.3 m DBH) in the canopy. Maximum value is 100%.

>##### Riparian Cover: No Cover   
Percent of riparian canopy cover devoid of vegetation. Maximum value is 100%. Inverse is percent canopy cover.

>##### Riparian Cover: Coniferous   
Percent of coniferous cover in the canopy and understory. Maximum value is 200%.

>##### Riparian Cover: Understory   
Percent of understory vegetation cover. Maximum value is 100%.

>##### Riparian Cover: Ground   
Percent  of groundcover vegetation. Maximum value is 100%.

>##### Riparian Cover: Non-Woody   
Percent of non-woody vegetation cover in the understory and as groundcover. Maximum value is 200%.

>##### Riparian Cover: Woody   
Percent of woody vegetation cover in the canopy, understory, and as groundcover. Maximum value is 300%.

#### Calculations
>##### Riparian Cover: Big Tree
>Average(Big Trees<sub>canopy layer </sub>)<sub>plot 1-10 </sub>
 
>##### Riparian Cover: No Cover
>100 - Average(coniferous<sub>canopy layer </sub> + deciduous<sub>canopy layer </sub> + broadleaf evergreen<sub>canopy layer </sub> + dead woody<sub>canopy layer </sub>)<sub>plot 1-10</sub>   

>##### Riparian Cover: Coniferous   
Average(coniferous<sub>canopy layer </sub> + coniferous<sub>understory layer</sub>)<sub>plot 1-10 </sub>

>##### Riparian Cover: Understory   
Average(coniferous/shrubs<sub>understory layer </sub> + deciduous/shrubs<sub>understory layer</sub> + broadleaf evergreen<sub>understory layer</sub> + dead woody<sub>understory layer</sub>)<sub>plot 1-10</sub>

>##### Riparian Cover: Ground   
Average(trees/woody shrubs/seedlings<sub>ground layer </sub> + non-woody forbs/grasses<sub>ground layer</sub> + bare dirt<sub>ground layer</sub> + duff/woody debris + dead woody<sub>ground layer</sub>)<sub>plot 1-10</sub>

>##### Riparian Cover: Non-Woody   
Average(forbs/grasses<sub>understory layer</sub> + woody forbs/grasses<sub>ground layer</sub>)<sub>plot 1-10</sub>

>##### Riparian Cover: Woody   
Average((coniferous + deciduous + broadleaf evergreen + dead woody)<sub>canopy layer</sub>) + (coniferous/shrubs + deciduous/shrubs + broadleaf evergreen + dead woody)<sub>understory layer</sub>) + (trees/woody shrubs/seedlings)<sub>groundcover layer</sub>)<sub>plot 1-10</sub>)

---

## Metric/Method Changes
![](http://i.imgur.com/auedCwl.png)
## Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS
## Metric Application(s)
		Describe model inputs or how data can be used
## References
>Bisson, P. A., R. E. Bilby, M. D. Bryant, C. A. Dolloff, G. B. Grette, R. A. House, M. L. Murphy, K. V. Koski, and J. R. Sedell. 1987. Large woody debris in forested streams in the Pacific Northwest: past, present, and future. Pages 143-190 in E.O. Salo and T.W. Cundy (eds.) Streamside management: forestry and fishery interactions. Contribution No. 57. Institute of Forest Resources, University of Washington, Seattle.

>Kaufmann, P. R., P. Levine, E. G. Robison, C. Seeliger, and D.V. Peck.  1999.  Quantifying Physical Habitat in Wadeable Streams.  EPA/620/R-99/003, U.S. Environmental Protection Agency, Washington D.C. 

>Naiman, R. J., H. Decamps, and M. McClain. 2005. Riparian ecology, conservation, and management of streamside communities. Elsevier Academic Press, New York.

>Naiman, R. J., T. J. Beechie, L. E. Benda, D. R. Berg, P. A. Bisson, L. H. MacDonald, M. D. O‟Connor, P. L. Olson, and E. A. Steel. 1992. Fundamental elements of ecologically healthy watersheds in the Pacific Northwest coastal ecoregion. Pages 127-188 in R. J. Naiman, editor. Watershed management: balancing sustainability and environmental change. Springer-Verlag, New York.

>Peck, D.V., A.T. Herlihy, B.H. Hill, R.M. Hughes, P.R. Kaufmann, D.J. Klemm, J.M. Lazorchak, F.H. McCormick, S.A. Peterson, P.L. Ringold, T. Magee, and M.R. Cappaert.  2001.  Environmental Monitoring and Assessment Program-Surface Waters Western Pilot Study: Field Operations Manual for Wadeable Streams. EPA/620/R-06/003, U.S. Environmental Protection Agency, Office of Research and Development, Washington, DC.
