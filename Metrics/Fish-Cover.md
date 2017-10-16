---
FISH COVER
---

## Background/Rationale

Fish cover provides refugia from water velocity, predators, competitors, and temperature (Figure 1).  Quantifying the types and distribution of fish cover allows assessments of interactions between channel morphology and structural attributes which are important to fish.  For example, Chinook prefer to spawn in riffles located near large wood cover rather than in riffles with similar substrate characteristics which lack cover. 
![](http://i.imgur.com/WmlX3Mk.png)
**Figure 1.** Examples of aquatic and terrestrial vegetation and woody debris that provide cover for fish.

## Methods
### Fish Cover
>The total area of cover available to fish is estimated within each channel unit boundary. Fish cover is defined as the proportion of the wetted channel unit area that provides refuge to salmonids. Ocular estimates are made for each fish cover element listed below:
>
>- Woody debris   
>- Overhanging vegetation and live tree roots   
>- Aquatic vegetation   
>- Artificial structures   
>- Percent area with no fish cover   

>All fish cover elements must be within the wetted channel or ≤1 m above the water's surface. Estimates are rounded to the nearest 5%. 

>The sum of all fish cover elements should be at least 100%.  If fish cover of different categories overlaps, overlapping areas are counted individually, resulting in a potential total percentage >100%. 

### Undercut Banks
>Undercut banks are not included in the ocular estimates of fish cover but are measured separately within each channel unit.

>Qualifying undercut banks:
>
>- Provide fish cover at the time of sampling   
>- Have a width ≥ 20 cm   
>- Are ≥ 1 m long, measured along the edge of water   
>- Include undercuts with ceilings ≤ 1 m above the water surface (Figure 2)   

>For each undercut identified in the field, the following measurements are collected:
>- Undercut length   
>- Undercut width at 3 points located at 25, 50, and 75% of the qualifying undercut length (Figure 2)
>- Stream bank location (left/right bank or island) 
>- Midpoint GPS coordinates of the undercut (Figure 2)
>
![](http://i.imgur.com/mQvMSW2.png)
**Figure 2.** Measurement locations for undercut banks. A) Wetted width measurement location of a qualifying undercut bank (left bank). The right bank undercut has a cave-like feature, but it’s ceiling is > 1 m above the water’s surface; therefore it does not qualify as an undercut bank. B) Top down view depicting measurement location taken at each qualifying undercut.

## Metrics
### Fish Cover
|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Fish Cover: LW|FishCovLW   |Percent	  |Structural Complexity|Aux+Topo|
|Fish Cover: Terrestrial Vegetation|FishCovTVeg |Percent	  |Structural Complexity|Aux+Topo|
|Fish Cover: Artificial|FishCovArt   |Percent	  |Structural Complexity|Aux+Topo|
|Fish Cover: Aquatic Vegetation|FishCovAqVeg|Percent |Structural Complexity|Aux+Topo|
|Fish Cover: None|FishCovNone|Percent |Structural Complexity|Aux+Topo|
|Fish Cover: Total|FishCovTotal|Percent |Structural Complexity|Aux+Topo|


#### Protocol Years
>2011-Present
#### Definitions
>##### Fish Cover: LW  
>Percent of wetted area that has woody debris as fish cover. Note that there is no size restriction on woody debris.

>##### Fish Cover: Terrestrial Vegetation  
>Percent of wetted area that has live terrestrial vegetation as fish cover.   
>##### Fish Cover: Artificial  
>Percent of wetted area that has artificial structure as fish cover. Rip-rap and logs placed for restoration purposes are not included in this category.

>##### Fish Cover: Aquatic Vegetation  
>Percent of wetted area that has aquatic vegetation as fish cover.   

>##### Fish Cover: None  
>Percent of wetted area with no fish cover.

>##### Fish Cover: Total 
>Percent of wetted area with the following types of cover: woody debris, terrestrial vegetation, artificial, and aquatic vegetation.

#### Calculations
>##### Fish Cover: LW  
>(Sum(Proportion of Large Woody Debris x Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100

>##### Fish Cover: Terrestrial Vegetation  
>(Sum(Proportion of Terrestrial Vegetation x Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100
   
>##### Fish Cover: Artificial  
>(Sum(Proportion of Artificial x Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100

>##### Fish Cover: Aquatic Vegetation  
>(Sum(Proportion of Aquatic Vegetation x Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100 

>##### Fish Cover: None  
>(Sum(Proportion of No Fish Cover x Channel Unit Area)<sub>Channel Units 1-*n*</sub> / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100

>##### Fish Cover: Total 
>(Sum(Sum(Proportion of Woody Debris x Channel Unit Area)<sub>Channel Units 1-*n*</sub>) + (Sum(Proportion of Terrestrial Vegetation x Channel Unit Area)<sub>Channel Units 1-*n*</sub>) + (Sum(Proportion of Artificial x Channel Unit Area)<sub>Channel Units 1-*n*</sub>) + (Sum(Proportion of Aquatic Vegetation x Channel Unit Area)<sub>Channel Units 1-*n*</sub>)) / Sum(Channel Unit Area)<sub>Channel Units 1-*n*</sub>) * 100 


### Undercut Banks
|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Percent Undercut by Area|UcutArea_Pct   |Percent	  |Structural Complexity|Aux+Topo|
|Percent Undercut by Length|UcutLgth_Pct |Percent	  |Structural Complexity|Aux+Topo|
|Total Undercut Area|Ucut_Area   |m<sup>2</sup>	  |Structural Complexity|Aux|


#### Protocol Years
>2012-Present
#### Definitions
>##### Percent Undercut by Area 
>The percent of the wetted channel area with undercut banks. 
>##### Percent Undercut by Length 
>The percent of the wetted streambank length that is undercut.
>##### Total Undercut Area 
>The total area of undercut banks.

#### Calculations
>##### Percent Undercut by Area 
>Sum(undercut length * average(undercut width<sub>at 25, 50, 75%</sub>)<sub>1-*n*</sub>) / Wetted Area) * 100
>##### Percent Undercut by Length 
>Sum((undercut length)<sub>1-*n*</sub> / (Wetted Site Length * 2)) * 100
>##### Total Undercut Area 
>Sum(undercut length * average(undercut width<sub>at 25, 50, 75%</sub>))<sub>1-*n*</sub>

---

## Metric/Method Changes
>**Table 1.** Protocol changes to undercut bank measurement procedures.
![](http://i.imgur.com/CH1IUZy.png)
## Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS
## Metric Application(s)
		Describe model inputs or how data can be used
## References
>Peck, D.V., A.T. Herlihy, B.H. Hill, R.M. Hughes, P.R. Kaufmann, D.J. Klemm, J.M. Lazorchak, F.H. McCormick, S.A. Peterson, P.L. Ringold, T. Magee, and M.R. Cappaert.  2001.  Environmental Monitoring and Assessment Program-Surface Waters Western Pilot Study: Field Operations Manual for Wadeable Streams. EPA/620/R-06/003, U.S. Environmental Protection Agency, Office of Research and Development, Washington, DC.
