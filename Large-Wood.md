---
LARGE WOOD
---

## Background/Rationale
Large Woody Debris (LWD) is an important component of quality habitat, especially for small streams.  It provides refuge from predators and high flows for many species and life histories of fish.  LWD is also associated with increased pools and slack water habitats that are beneficial to fish.   Additionally, LWD promotes greater channel complexity, being associated with increased diversity of: depths, velocities, and substrate composition.  Placing LWD is a common restoration practice.  Monitoring changes in the amount and position of LWD, and the resultant changes in habitat is important for evaluating the value of LWD, and the effectiveness of restoration activities.

![](http://i.imgur.com/QDNFEWK.jpg)
**Figure 1.** Chinook salmon redd located upstream of LWD placed for restoration.  Senter and Pasternack (2010) found that Chinook prefer to spawn in riffles located near large wood cover rather than in riffles with similar substrate characteristics but without cover.

## Methods
>All qualifying pieces of Large Woody Debris (LWD) within the site are tabulated and categorized as either:
>
>- 'wet' (within the wetted channel) or
>- 'dry' (within the bankfull channel but not within the wetted channel).
>
>  In order to qualify, a LWD piece must be within the bankfull channel and meet the following the size criteria:
>  
>  -  >0.10m in diameter and
>  -  >1.0 m in length

>    A portion of the main stem or root extending into the bankfull channel must be > 0.10 m diameter.  Pieces that have a portion of the main stem or root > 0.10 m diameter extending into the wetted channel are categorized as 'wet' (Figure 2). LWD is quantified within each channel unit. The diameter and length of each piece is either measured or estimated.

>![](http://i.imgur.com/8TN7bob.png)
>**Figure 2.** Cross-section view depicting LWD wet/dry scenarios for qualifying pieces. Grey pieces are classified “wet” and light grey pieces “dry”. Panel A) LWD piece on left is “dry” because the portion of the main stem touching the water is < 10 cm. LWD piece on right is “wet” because a root ≥ 10 cm diameter touches the water. Panel B) Note that “dry” pieces above the bankfull elevation but within the bankfull prism are supported by other LWD pieces and are counted.


## Metrics

### Large Wood Frequency

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Large Wood Frequency: Wetted|LWFreq_Wet|Count/100m	|Structural Complexity|Aux+Topo|
|Large Wood Frequency: Bankfull|LWFreq_Bf  |Count/100m	|Structural Complexity|Aux+Topo|



#### Protocol Years
>2011-Present


#### Definitions
>##### Large Wood Frequency: Wetted  
>Number of large wood pieces per 100 meters within the wetted channel.
>##### Large Wood Frequency: Bankfull  
>Number of large wood pieces per 100 meters within the bankfull channel.

#### Calculations

>##### Large Wood Frequency: Wetted  
>2011: (Count wetted LWD / Wetted Site Length) * 100.  Note that wood in jams is not designated in the wetted or bankfull areas and LargeWoodType=NULL for jam wood.  Jam wood is included in the wetted channel type counts even though LargeWoodType=NULL

>2012: (Count wetted LWD / Wetted Site Length) * 100.  Wood in jams were tracked in the Woody Debris Jam measurement table, which is separate from the individual wood counts in Large Woody Debris.  Total wetted LWD counts should include wood counts from both individual and jam tables.

>2013: (Count wetted LWD / Wetted Site Length) * 100. Measurement data stored in LargeWoodyDebris table only (Jams no longer tracked)

>2014-2017: (Count wetted LWD / Wetted Site Length) * 100. Measurement data stored in LargeWoodPiece table since size classes no longer used.

>##### Large Wood Frequency: Bankfull  
>2011: ((Count bankfull LWD) + (Count wetted LWD)) / Wetted Site Length) * 100. Note that wood in jams is not designated in the wetted or bankfull areas and LargeWoodType=NULL for jam wood.  Jam wood is included in the wetted channel type counts even though LargeWoodType=NULL

>2012: ((Count bankfull LWD) + (Count wetted LWD)) / Wetted Site Length) * 100. Wood in jams were tracked in the Woody Debris Jam measurement table, which is separate from the individual wood counts in Large Woody Debris.  Total wetted LWD counts should include wood counts from both individual and jam tables.

>2013: ((Count bankfull LWD) + (Count wetted LWD)) / Wetted Site Length) * 100.  Measurement data stored in LargeWoodyDebris table only (Jams no longer tracked)

>2014-2017: ((Count bankfull LWD) + (Count wetted LWD)) / Wetted Site Length) * 100.  Measurement data stored in LargeWoodPiece table since size classes no longer used.

### Large Wood Volume

|Metric Name|Metric Short Name|Unit of Measure|Ecological Concern|Engine
|:---|:---|:---|:---|:---|
|Large Wood Volume: Wetted|LWVol_Wet|m<sup>3</sup>|Structural Complexity|Aux+Topo|
|Large Wood Volume: Bankfull|LWVol_Bf |m<sup>3</sup>|Structural Complexity|Aux+Topo|
|Large Wood Volume: Wetted Slow Water|LWVol_WetSlow|m<sup>3</sup>|Structural Complexity|Aux+Topo|
|Large Wood Volume: Bankfull Slow Water|LWVol_BfSlow |m<sup>3</sup>|Structural Complexity|Aux+Topo|
|Large Wood Volume: Wetted Fast Turbulent|LWVol_WetFstTurb|m<sup>3</sup>|Structural Complexity|Aux+Topo|
|Large Wood Volume: Bankfull Fast Turbulent|LWVol_BfFstTurb  |m<sup>3</sup>|Structural Complexity|Aux+Topo|
|Large Wood Volume: Wetted Fast NonTurbulent|LWVol_WetFstNT|m<sup>3</sup>|Structural Complexity|Aux+Topo|
|Large Wood Volume: Wetted Fast NonTurbulent|BfVol_WetFstNT  |m<sup>3</sup>|Structural Complexity|Aux+Topo|

#### Protocol Years
>2011-Present


#### Definitions
>##### Large Wood Volume: Wetted  
>Total volume of  large wood pieces  within the wetted channel.
>##### Large Wood Volume: Bankfull  
>Total volume of  large wood pieces  within the bankfull channel.
>##### Large Wood Volume: Wetted Slow Water  
Total volume of large wood pieces  within the wetted channel and Slow Water/Pool channel units.
>##### Large Wood Volume: Bankfull Slow Water  
>Total volume of large wood pieces  within the bankfull channel and Slow Water/Pool channel units.
>##### Large Wood Volume: Wetted Fast Turbulent  
>Total volume of large wood pieces  within the wetted channel and Fast Turbulent channel units.
>##### Large Wood Volume: Bankfull Fast Turbulent  
>Total volume of large wood pieces  within the bankfull channel and Fast Turbulent channel units.
>##### Large Wood Volume: Wetted Fast NonTurbulent  
>Total volume of large wood pieces  within the wetted channel and Fast NonTurbulent channel units.
>##### Large Wood Volume: Bankfull Fast NonTurbulent  
>Total volume of large wood pieces  within the bankfull channel and Fast NonTurbulent channel units.


#### Calculations
>##### Large Wood Volume: Wetted  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub>
>##### Large Wood Volume: Bankfull  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub>) + Sum(diameter x length)<sub>bankfull LWD 1-*n* </sub>
>##### Large Wood Volume: Wetted Slow Water  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub> within Slow Water/Pool channel units
>##### Large Wood Volume: Bankfull Slow Water  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub>) + Sum(diameter x length)<sub>bankfull LWD 1-*n* </sub> within Slow Water/Pool channel units
>##### Large Wood Volume: Wetted Fast Turbulent  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub> within Fast Water Turbulent channel units
>##### Large Wood Volume: Bankfull Fast Turbulent  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub>) + Sum(diameter x length)<sub>bankfull LWD 1-*n* </sub> within Fast Water Turbulent channel units
>##### Large Wood Volume: Wetted Fast NonTurbulent  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub> within Fast Water Non-Turbulent channel units
>##### Large Wood Volume: Bankfull Fast NonTurbulent  
>Sum(diameter x length)<sub>wetted LWD 1-*n* </sub>) + Sum(diameter x length)<sub>bankfull LWD 1-*n* </sub> within Fast Water Non-Turbulent channel units

---

## [Metric/Method Changes](https://www.dropbox.com/s/06nko5nojxklpfx/CHaMP%20timeline%20of%20changes%20in%20data%20collection%20and%20summary_20150410_11292016.xlsx?dl=0)
* [Large Wood](https://github.com/SouthForkResearch/CHaMP_Metrics/wiki/LWD_ProtocolChanges)	

## Metric Diagnostics
		INSERT LINK TO PAGE W/ VARIANCE DECOMP RESULTS FOR ALL METRICS/YEARS

## Metric Application(s)
		Describe model inputs or how data can be used

## References
>Bisson, P. A., R. E. Bilby, M. D. Bryant, C. A. Dolloff, G. B. Grette, R. A. House, M. L. Murphy, K. V. Koski, and J. R. Sedell. 1987. Large woody debris in forested streams in the Pacific Northwest: past, present, and future. Pages 143-190 in E.O. Salo and T.W. Cundy (eds.) Streamside management: forestry and fishery interactions. Contribution No. 57. Institute of Forest Resources, University of Washington, Seattle.

>Chen, X. Y., X. H. Wei, R. Scherer, and D. Hogan. 2008. Effects of large woody debris on surface structure and aquatic habitat in forested streams, southern interior British Columbia, Canada. River Research and Applications 24:862-875.

>Harvey, B. C. 1998. Influence of large woody debris on retention, immigration, and growth of coastal cutthroat trout (Oncorhynchus clarki clarki) in stream pools. Canadian Journal of Fisheries and Aquatic Sciences 55:1902-1908.

>Harvey, B. C., R. J. Nakamoto, and J. L. White. 1999. Influence of large woody debris and a bankfull flood on movement of adult resident coastal cutthroat trout (Oncorhynchus clarki) during fall and winter. Canadian Journal of Fisheries and Aquatic Sciences 56:2161-2166.

>Senter, A.E., and G.B. Pasternak. 2010. Large wood aids spawning Chinook salmon (Oncorhynchus tshawytscha) in marginal habitat on a regulated river in California. River Research and Applications n/a. doi: 10.1002/rra.1388.
