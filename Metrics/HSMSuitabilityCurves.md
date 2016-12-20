---
title: HABITAT SUITABILITY MODELS
section: Habitat Suitability Curves
---
## Metric Category: <span style="color:black;lite;font-size: 28;">Habitat Suitability Models</span>
##HSM Overview
Habitat Suitability Models provide a model of habitat quality and quantity for species (Chinook salmon, steelhead) based on specific life-stages (i.e., juvenile rearing, spawning). The quality of habitat is characterized by applying species and life-stage specific suitability curves from abiotic variables such as depth, velocity, and substrate.

##Suitability Curves
>Suitability curves can be selected based on:
>
> - Species (steelhead/RBT, Chinook), and
> - Life Stage (embryo, fry, juvenile, adult, spawner)
> 
>Sources of suitability curves available in the HSM Software include:
>
> - Maret TR, Hortness JE, and Ott DS. 2006. Instream flow characterization of upper Salmon River Basin streams, central Idaho, 2005: US Geological survey Scientific Investigations Report 2006-5230, 110 p.

> - Raleigh RF, Hickman T, Solomon RC, and Nelson PC. 1984. Habitat suitability information: Rainbow trout. US Fish and Wildlife Service. Biological Report 82(10.60). 64 pp.

> - Raleigh RF, Miller WJ, and Nelson PC. 1986. Habitat suitability index models and instream flow suitability curves: Chinook salmon. US Fish and Wildlife Service. Biological Report 82(10.122). 64 pp.
> 
> Before running any HSM, it is important to review and thoroughly understand the available curves, the alternative Fuzzy Inference System (FIS; **LINK TO PAGE**) methodology, and how each might influence habitat suitability outputs and interpretation. It is also possible to include alternative curves or basin specific curves appropriate for your watershed int he HSM Software. 

> ### Differences In Suitability Curves ###
> Understanding differences in the suitability curves is important in interpreting your output. Below are examples of available curves and how the translation of depth, velocity, and substrate to habitat suitability values can differ between curves.
> ####Depth####
>----------
![](http://i.imgur.com/oHN01T3.png)
> ####Velocity####
>----------
![](http://i.imgur.com/8jFqlzp.png)
> ####Substrate####
>----------
> ![](http://i.imgur.com/veG60xf.png)
> ### Translation Of Suitability Curve Values ###
> Based on the curves selected for each abiotic factor (e.g., depth, velocity, substrate), the HSM Software translates the suitability value to each raster cell resulting in a continuous representation of habitat suitability values within a site.
> ####Depth Example####
>----------

> ![](http://i.imgur.com/6tEjDUn.png)
> ####Velocity Example####
>----------
> ![](http://i.imgur.com/AWtrwzW.png)
> ####Substrate Example####
>----------
>![](http://i.imgur.com/Z1FD1aB.png)

> Running the HSM results in individual, continuous rasters for each abiotic factor.
> ![](http://i.imgur.com/HD8VOZo.png)

> ### Combining Habitat Suitability Values ###
> The calculation of a single habitat suitability score for each cell is done by combining each habitat suitability input value from the individual rasters (e.g., depth, velocity, substrate) by a number of different means (pun intended). By default, the HSM Software combines values by calculating the geometric mean.
> ![](http://i.imgur.com/rbC65M9.png)
> 
> This results in a final output of continuous habitat suitability index values for a site.
> ![](http://i.imgur.com/2FnR5ue.png)

>Alternative summary calculations for combining inputs include: 
>
> - Arithmetic Mean
> - Product 
> - Minimum 
> - Weighted Mean

>It is important to know how each of the calculations differ and may influence your results. For example, when using the geometric mean, if any of the inputs has a suitability value of 0, then that cell's value will be 0 even if the other inputs have high suitability values.

>The figure below illustrates differences in Weighted Usable Area calculations among years at a single site based on final calculation method. This example uses habitat suitability curves for juvenile steelhead derived from Raleigh et al (1984). Inputs include depth, velocity, and substrate (d50).
>![](http://i.imgur.com/fqZtHp4.png)
>For more information on metrics calculated from habitat suitability curves see #**LinktoMetricPage!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!**#