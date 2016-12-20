---
title: " THALWEG"
group: Methods
---
This method outlines the process by which the River Bathymetry Toolkit (RBT) creates the thalweg feature


### Inputs
Site topo DEM, Waters Edge Points, Topo Point In/Out Flow Points, Pool Weight, Smoothing Tolerance.

### Output
Thalweg line from the inflow point of the site to the outflow point.

### Processing Steps

The first step is to find the inflow and outflow points of the reach. 2012 surveys have these features included in the topo points, but for 2011 surveys, these points have to be determined using the following process:


1. Thiessen polygons are created around the Waters Edge Points – the Waters Edge Points possess an attribute which describes which side of the water each point lies on (‘left waters edge’ or ‘right waters edge’)
2. 
The resulting Thiessen polygons  are exploded into polylines – each line carries over the attribute that describes which Waters Edge Point it belongs to – the lines which divide the polygons (lines that belong to both a right and left Waters Edge Point) form the centerline - the goal is to keep the polylines that run up the center of the reach (dividing the left and right banks) so that the points at which the line enters (inflow) and exits (outflow) can be determined

3. The first and last polyline in the chain are determined by looping over all polylines and counting the number of bank-dividing features that they touch – the features at the end of the chain only touch themselves and one other line that divide the banks. All other bank-dividing polylines touch themselves and two other features (one upstream and one downstream)

4. The next step is to locate the left and right Waters Edge Points at each end of the reach – the polygon feature beside the first polyline in the chain are selected and the point feature the polygon represents is identified – the result of this step is the final right bank and left bank points at one end of the reach  

– A polyline is created between the final right and left bank points   
– this line represents the boundary at one end of the reach  
– This polyline is broken into points at a very fine interval (0.05 map units)
– The Site topo DEM elevations are extracted at each point  
– The deepest point is identified as a flow point  
– This entire process is repeated in order to identify the flow point at the opposite end of the reach  
– The final two flow points are compared – the deepest point is determined to be the outflow point and the shallower point is the inflow  
– A path-distance and cost-path analysis are used to calculate the route between the inflow and outflow points  
– A weighting is applied to depressions in the raster to inform the path of flow – this reduces the chance that the flow line will be skewed by single pixels in the DEM which may be lower than others in the surrounding area. It exaggerates the channel bed elevations to create a deep vertical canyon through the channel along the Thalweg. Higher weightings will pull the Thalweg into deeper parts of the channel. This weighting can be modified in the configuration XML, it  has no units and the default is 100.  
– This process produces a raster flow line  
– The resulting flow line is converted to a single, polyline  
– The polyline feature is smoothed by a nominal amount to remove jagged edges – the result of this step is the Thalweg. The default smoothing is 2m.

![](http://i.imgur.com/IW0twia.png)

### Citation
Bailey, P., Ochoski, N. Pouslen, F.