---
title: HABITAT SUITABILITY INDICES
section: Metric Group
---
## Metric Category: <span style="color:black;lite;font-size: 28;">Habitat Suitability Models</span>
##Background/Rationale
Habitat Suitability Models provide a model of habitat quality and quantity for species (Chinook salmon, steelhead) based on specific life-stages (i.e., juvenile rearing, spawning). The quality of habitat is characterized by applying species and life-stage specific suitability curves from abiotic variables such as depth, velocity, and substrate.

##Methods
>The Habitat Suitability Index (HSI) model uses inputs from the Delft3D hydraulic model (depth, velocity) and CHaMP auxiliary dataset (ocular substrate measurements by channel unit) to derive indices of habitat suitability.

>1. Derive hydraulic model from CHaMP topographic survey and discharge measurement.
	- Hydraulic Model Outputs include: Depth and Velocity on a .10m x .10m cell by cell basis      
	>
>2. Apply Habitat Suitability Curves to abiotic factors (i.e., depth, velocity, substrate) for specific species and life-stage.  
>
	- Abiotic Factor Inputs - 	
		- Juvenile: Depth, Velocity, d50 (substrate)
		- Spawner: Depth, Velocity, d50 (substrate)
	- Preference Curve Outputs Derived from Abiotic Inputs:
		- Chinook Juvenile Suitability: HSI value (0-1) on a cell by cell basis for a combination of depth and velocity
		- Chinook Spawner Suitability: HSI value (0-1) on a cell by cell basis for a combination of depth, velocity, and substrate
		- Steelhead Juvenile Suitability: HSI value (0-1) on a cell by cell basis for a combination of depth and velocity
		- Steelhead Spawner Suitability: HSI value (0-1) on a cell by cell basis for a combination of depth, velocity, and substrate
		![](http://i.imgur.com/3BDFe9J.png)
<span style="co;font-family:Calibri lite;font-size:14;"> **Figure 1.** Examples of  a) depth, b) velocity, and c) substrate Suitability Curves for spawning steelhead. Derived from Maret et al. (2006).
	>
>3. Calculate final Habitat Suitability value based on combination of abiotic factors.
	- Final combined Habitat Suitability values are summarized by calculating the geometric mean (default) of all inputs on a cell by cell basis. Alternative summary calculations include: arithmetic mean, product, minimum, and weighted mean.
 		

##Metrics

|CMID |Metric Name                 |Metric Short Name|Unit of Measure|Ecological Concern|Engine |
|---- |--------------------------  |-----------------|---------------|------ |
|???? |Weighted Usable Area             |WUA     |m<sup>2</sup>	          |?|?|
|???? |Normalized Weighted Usable Area  |NWUA    |Unitless	              |?|?|

###Weighted Usable Area
#### Protocol Years: 
>2011-Present (Accessible through Habitat Modeling Software) 


**Definition:**
		
> Total sum of stream area having preferable habitat conditions based on abiotic variables.

**Calculation:**
>WUA = sum(HSIi * Area)


###Normalized Weighted Usable Area (NWUA)
#### Protocol Years: 
>2011-Present (Accessible through Workbench)

**Definition:**
		
> Normalized area of the stream having preferable habitat conditions based on abiotic variables.

**Calculation:**
>NWUA = WUA / wetted area


##References
Maret TR, Hortness JE, and Ott DS. 2006. Instream flow characterization of upper Salmon River Basin streams, central Idaho, 2005: US Geological survey Scientific Investigations Report 2006-5230, 110 p.

Raleigh RF, Miller WJ, and Nelson PC. 1986. Habitat suitability index models and instream flow suitability curves: Chinook salmon. US Fish and Wildlife Service. Biological Report 82(10.122). 64 pp.

![](http://i.imgur.com/uZwHf3A.jpg)

<span style="color:black;font-family:Calibri lite;font-size:14;"> **Figure 2.** Examples of abiotic inputs, Habitat Suitability Curves, HSC outputs, and final HSI results for steelhead spawners at CHaMP site CBW05583-481459 on the mainstem Tucannon River.

##Applicability Example
>Reduction in channel complexity due to a lack of large woody debris has been identified as an Ecological Concern limiting steelhead production in the Asotin Creek watershed. To address this Ecological Concern, an implementation strategy of installing Post Assisted Log Structures (PALS) in tributaries of Asotin Creek (South Fork Asotin, North Fork Asotin, and Charley Creeks) was conducted from 2012-2014. These structures are designed to increase channel complexity by disrupting flow paths and creating constriction forced pools, eddies, and bars (Figure 3).

>![](http://i.imgur.com/FjbLCkN.jpg)
<span style="color:black;font-family:Calibri lite;font-size:14;"> **Figure 3.** Post Assisted Log Structure (PALS) diagram and photo indicated hypothesized habitat responses.  

>Within the South Fork Asotin Cr., a series of PALS were installed in 2012. CHaMP surveys were completed before restoration implementation in 2012 and have been done in each subsequent year since implementation at four treatment sites on the South Fork.

>HSI results comparing 2012 (pre-treatment) to 2013-2015 (post PALS placement) indicate a slight increase in Normalized Weighted Usable Area from 0.40 to 0.43 (Figure 4). Results also indicate an increase in HSI values in proximity to PALS locations Figure 5).

>![](http://i.imgur.com/xdfCOPd.jpg)
<span style="color:black;font-family:Calibri lite;font-size:14;"> **Figure 3.** Change in Normalized Weighted Usable Area at CHaMP site ASW00001-SF-F3 P3BR after PALS installation.

![](http://i.imgur.com/tsOaT6j.jpg)
<span style="color:black;font-family:Calibri lite;font-size:14;"> **Figure 4.** Differences in HSI values between pre-treatment (2012) and post PALS installation (2015) at CHaMP site ASW00001-SF-F3 P3BR.
