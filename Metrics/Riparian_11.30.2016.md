---
RIPARIAN COVER
---

### Large Wood Frequencies & Volumes

## Background/Rationale
>Temperature, in turn, is influenced by hydrology, channel morphology, and riparian vegetation and is thus influenced by multiple processes that are influenced by land use, so temperature can be an excellent indicator of impairment.  Variables affecting temperature include canopy cover, riparian vegetation, topography, stream width, bed material, channel morphology, and local climate, and can be measured during CHaMP assessments or via remote sensing data.  Temperature 

 CHaMP does not measure primary production but rather some of these influences:  we measure alkalinity and conductivity which can be indicative of parent bedrock material that is responsible for nutrient inputs, and we measure canopy cover, riparian vegetation types, and solar input to describe sunlight and terrestrial inputs. 

## Methods

Riparian cover is evaluated at 10 square plots, 10m by 10m in size, located at transects 1, 6, 11, 16, and 21.  Plots on both the right and left banks are centered on each transect, and extend away from the stream starting at the edge of the bankfull channel.

Within each plot, cover is visually assessed within three vertical layers: canopy layer (> 5 m), understory layer (0.5 to 5 m), and a ground cover layer (< 0.5 m).  For each vertical layer, the areal cover that would cast a shadow if the sun was directly overhead is estimated and subdivided into the categories below.  Estimates are rounded to the nearest 5%.

#####Canopy:
1) coniferous,   
2) deciduous,   
3) broadleaf evergreen (Russian-olive),   
4) dead woody vegetation.   

By size: Estimate the percentage areal cover in the canopy layer alone that is contributed by each of the following size categories: 1) large trees (> 0.3 m diameter at breast height (DBH)), and 2) small trees (< 0.3 m DBH).  Note:  The sum of canopy layer by vegetation type must equal the sum of canopy layer by size.

#####Understory Layer (0.5 to 5 m):
1) coniferous trees or shrubs,   
2) deciduous trees or shrubs,   
3) broadleaf evergreen (e.g., Oregon grape,  sagebrush, ceanothus/buckbrush),   
4) forbs and grasses 
5) dead woody vegetation.   

#####Ground Cover Layer (< 0.5 m):
1) trees, woody shrubs and tree seedlings (including basal area of live or dead trees),   
2) forbs and grasses (includes moss and lichens),   
3) bare dirt,   
4) duff or woody debris, and  
5) rock.

## Metrics

### Riparian Cover
- Riparian Cover: Big Tree (RipCovBigTree)
- Riparian Cover: Coniferous (RipCovConif)
- Riparian Cover: Ground (RipCovGrnd)
- Riparian Cover: Non-Woody (RipCovNonWood)
- Riparian Cover: Understory (RipCovUstory)
- Riparian Cover: Woody (RipCovWood)
- Riparian Cover: No Canopy (RipCovCanNone)
- Riparian Cover: No Understory (RipCovUstoryNone)
- Riparian Cover: No Groundcover (RipCovGrndNone)

**CMID** ????

**Protocol Years:** 2011-Present  
				
**Engine:** 
Aux

**Unit of Measure:** Percentage

**Ecological Concern:** Structural complexity

**Calculation:**  
 
- Riparian Cover: Big Tree (RipCovBigTree)   
Sum of big tree cover (>0.3 m DBH) in the canopy, from all plots / number of riparian plots, which is usually 10.  Max value is 100%.   

- Riparian Cover: Coniferous (RipCovConif)   
Sum of coniferous cover in the canopy and understory / number of riparian plots, which is usually 10.  Max value is 200%.
  
- Riparian Cover: Ground (RipCovGrnd)   
(Sum of (trees, woody shrubs and tree seedlings) + (forbs and grasses)) / number of riparian plots, which is usually 10.  Max value is 100%.

- Riparian Cover: Non-Woody (RipCovNonWood)   
(Sum of (understory forbs and grasses) + (groundcover forbs and grasses)) / number of riparian plots, which is usually 10.  Max value is 200%.
  
- Riparian Cover: Understory (RipCovUstory)
(Sum of understory cover categories ((WoodyConiferous, WoodyDeciduous, WoodyBroadleafEvergreen, Non_WoodyForbesGrasses, **dead woody**)) / number of riparian plots estimated, which is usually 10
   
- Riparian Cover: Woody (RipCovWood)
Sum of coniferous canopy cover, deciduous canopy cover, broadleaf evergreen canopy cover, dead woody canopy cover, coniferous understory cover, deciduous understory cover, broadleaf evergreen understory cover, dead woody understory cover, and trees / woody shrubs / tree seedlings groundcover) / number of riparian plots, which is usually 10.  Max value is 300%.
   
- Riparian Cover: No Canopy (RipCovCanNone)  
(100 - sum of total canopy cover (woody coniferous, woody deciduous, woody broadleaf evergreen, standing dead) / number of riparian plots estimated, which is usually 10. Max value is 100%.

- Riparian Cover: No Understory (RipCovUstoryNone)   
100 - (Sum of understory cover categories ((WoodyConiferous, WoodyDeciduous, WoodyBroadleafEvergreen, Non_WoodyForbesGrasses)) / number of riparian plots estimated, which is usually 10.  Max value is 100%.

- Riparian Cover: No Groundcover (RipCovGrndNone)   
Sum of 'no cover' groundcover percentages ((bare dirt), + (duff) + (rocks)) / number of riparian plots estimated, which is usually 10.  Max value is 100%.

  
---

## Metric/Method Changes
		INSERT LINK TO PAGE WITH METRIC/METHOD CHANGES OVER TIME
## Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS
## Metric Application(s)
		Describe model inputs or how data can be used
## References
>Kaufmann, P. R., P. Levine, E. G. Robison, C. Seeliger, and D.V. Peck.  1999.  Quantifying Physical Habitat in Wadeable Streams.  EPA/620/R-99/003, U.S. Environmental Protection Agency, Washington D.C. 

>Peck, D.V., A.T. Herlihy, B.H. Hill, R.M. Hughes, P.R. Kaufmann, D.J. Klemm, J.M. Lazorchak, F.H. McCormick, S.A. Peterson, P.L. Ringold, T. Magee, and M.R. Cappaert.  2001.  Environmental Monitoring and Assessment Program-Surface Waters Western Pilot Study: Field Operations Manual for Wadeable Streams. EPA/620/R-06/003, U.S. Environmental Protection Agency, Office of Research and Development, Washington, DC. 
