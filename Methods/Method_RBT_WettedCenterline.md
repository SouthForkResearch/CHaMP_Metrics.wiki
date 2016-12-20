---
title: " WETTED CENTERLINE"
group: Methods
---


This method outlines the process by which the River Bathymetry Toolkit (RBT) creates the wetted centerline feature

### Inputs
Wetted Polygon, Detrended DEM, Thalweg

### Output
Wetted Centerline line feature
### Processing Steps


- The input Thalweg is smoothed by a nominal amount (.5m) to remove angular vertices that can cause mis-assignment of wetted points
- The perimeter of the Wetted Polygon is densified to prevent cases of “scalloping” where the centerline would stretch outside of the Wetted Polygon – the result of this step is a point file (vertices) representing the wetted height
- The wetted vertices are looped over and assigned an attribute that defines what waters edge (left or right) each point belongs to based on the side of the Thalweg it falls on
- Thiessen polygons are created around all wetted vertices
- The resulting Thiessen polygons are exploded to polylines which carry over the attribute that identifies the waters edge each belongs to
The resulting polylines are looped over to determine which lines belong to both the left and right waters edge – the resulting selection represents only the polylines that run up the center of the channel


- The resulting chain of polylines is dissolved to create a single polyline feature
- The resulting polyline feature is smoothed by a nominal amount to remove jagged edges (this value can be defined in the input XML) – the result of this step is the Wetted Centerline

![](http://i.imgur.com/TDfUMrf.png)

### Citation
Bailey, P., Ochoski, N. Pouslen, F.