---
HABITAT SUITABILITY MODELS
---
## Preparing CHaMP Data For Running HSMs
## Overview
Before running Habitat Suitability Models in the [HSM Software](http://habitat.northarrowresearch.com/), there are a number of steps that need to be taken in order to prepare your input data. This page provides guidance on those steps.

### Step 1. Define Objective(s)
>Your HSM analysis objectives will help determine the data that goes into the hydraulic model. Potential objectives include running HSMs to examine:

> - Status of habitat suitability at site(s) within a given year.
> - Changes or trends in habitat suitability at site(s) among years.
> - Changes in habitat suitability at site(s) at multiple stages (discharges).
> - Changes in habitat suitability due to planned restoration.  

### Step 2. Review Hydraulic Model Inputs
>The results from your hydraulic model are only as good as the data you put in. Therefore, it is advised that you assess your inputs before running. The three inputs to the hydraulic model are:

>![](http://i.imgur.com/wYUcFYL.png)
>
>The CHaMP default is to run the hydraulic model for each visit with the discharge and roughness (d84 from pebble counts) collected at the time of sampling. Depending on your objective, specific discharges and roughness can be specified. For example, if comparing differences in habitat suitability at a site between/among years, it is advised to run the models at a standardized discharge for each year. Roughness can also be set the same for each year (assuming no change in roughness between years).  

>Before running the hydraulic model, a review should be conducted on the quality of your input data. This includes examining discharge and roughness metrics between years.

>### QA Example: ###
> In this example we were interested in changes in habitat suitability at a site due to restoration.

> #### Discharge ####
![](http://i.imgur.com/uOxZdsf.png)

><span style="co;font-family:Calibri lite;font-size:14;"> **Figure 1.** Discharge outlier at site identified through QA process.

>In Figure 1 , the measured discharge for 2012 is suspicious. Is it real? One way to check is to plot discharge of nearby sites (Figure 2).
>
> ![](http://i.imgur.com/8614L4A.png)
> 
><span style="co;font-family:Calibri lite;font-size:14;"> **Figure 2.** Discharge at CHaMP sites along S.F. Asotin Cr. plotted by river mile. Dates above each point represent time of sampling in 2012.

>Figure 2 illustrates longitudinal differences in discharge at individual CHaMP sites along S.F. Asotin Cr. The discharge from 7/24/2012 is for site ASW00001-SF-F3 P3BR (Figure 1). This outlier is due to an error with the discharge measurement at that site.

>**Potential Solutions to Fix Error:**

> - Use data from nearby sites to estimate discharge at time of sampling. Needs to be corrected in cm.org.
> - Discharge used in hydraulic model depends on your objective. In the case of comparisons between years, standardize discharge inputs for all years. In this case we may want to take the average of "quality" discharges for all years.

> #### Roughness (d84) ####
![](http://i.imgur.com/9IHOPOi.png)
><span style="co;font-family:Calibri lite;font-size:14;"> **Figure 1.** Roughness (d84) outlier at site identified through QA process.

>In Figure 1 , the measured d84 (pebble counts) for 2015 is suspicious. Is it real? One way to check is to plot d84 from sites among years (Figure 2).
![](http://i.imgur.com/NKWnHUr.png)
><span style="co;font-family:Calibri lite;font-size:14;"> **Figure 2.** Roughness (d84) at CHaMP sites along S.F. Asotin Cr. plotted by year and river mile. 

>Figure 2 illustrates longitudinal differences in d84 at individual CHaMP sites among years. The d84 at "P3" (site ASW00001-SF-F3 P3BR) is considered erroneous after more investigation was done to determine that substrate did not change at this magnitude between years (Figure 1). This outlier is due to sampling error.

>**Potential Solutions to Fix Error:**

> - Use data from previous year visit. This assumes no change in substrate size. Needs to be corrected in cm.org.
> - Roughness used in hydraulic model depends on objective. In the case of comparisons between years we would ideally like to account for changes in roughness in the hydraulic model. 
> - **Note:** Large differences in roughness will influence outputs from the hydraulic model.
> 
> **In Summary,** know the quality of your inputs and how they will influence the outputs from the hydraulic model!
> 
### Step 3. Review Hydraulic Model Outputs
>Before running any HSM, you need to review the hydraulic model outputs. The first item to review are:
>
>#### Boundary Conditions ####
>
>Boundary conditions refer to the inlet and outlet of the survey where the hydraulic model begins its flow computations. The CHaMP default is to clip each survey by 10m at the top and bottom of the topo survey along an x or y axis (Figure 3). Boundary conditions can be viewed in the hydraulic model output folder by viewing the image titled "Boundary_Conditions.jpg".
![](http://i.imgur.com/eze8IxQ.png)
><span style="co;font-family:Calibri lite;font-size:14;"> **Figure 3.** Examples of boundary conditions for three surveys. Blue lines represent the upstream locations where topographic survey is clipped and red lines represent downstream locations. Areas outside these lines are not accounted for in the hydraulic model.

>Areas outside of the boundary are not accounted for in the hydraulic model. Before proceeding, check to see if the boundary conditions are satisfactory. Adjustments can be made to boundary conditions. Examples when boundary conditions warrant adjustment include:

> - When boundaries encroach too far into the survey.
> ![](http://i.imgur.com/kjVGs2F.png)
> - When boundary is oriented on the incorrect x or y axis.
> ![](http://i.imgur.com/1HzKvvN.png)
> - When boundary is too short and/or excludes the entry/exit of a side channel.
> ![](http://i.imgur.com/tqgWzph.png)
> - When survey extents differ among years. In this case, a common boundary among years should be selected, especially when comparing year to year differences. In most cases, differences will be negligible if the bottom and top of site were surveyed in the correct place over multiple visits. Boundary coordinates can be standardized for all year.
> ![](http://i.imgur.com/46f7dqe.png)

Visit the [CHaMP Delft 3D hydraulic modeling](https://github.com/SouthForkResearch/Hydraulic-Modeling/wiki) page for more information on process and outputs.

 
