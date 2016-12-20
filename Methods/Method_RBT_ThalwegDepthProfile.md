---
title: " THALWEG DEPTH PROFILE"
group: Methods
---



### Inputs
Downstream Interval, Thalweg, Site DEM, Depth Raster

### Output
Thalweg Profile

### Processing Steps

The first point (start of the Thalweg) is identified and assigned a distance of ‘0’
Attribute fields are added to a new points to store the sequence (order of points) and distance along the line

New points are created at a defined interval (Downstream Interval) starting at the first point on the Thalweg  until the end of the line is reached and the final point is created

At each new point the depth is extracted from the Depth Raster
The resulting 3D points represent the Thalweg Depth Profile

### Citation
Bailey, P., Ochoski, N. Pouslen, F.