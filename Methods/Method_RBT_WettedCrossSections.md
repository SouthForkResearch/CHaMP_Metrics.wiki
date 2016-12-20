---
title: "WETTED CROSS SECTIONS "
group: Methods
---
This method outlines the process by which the River Bathymetry Toolkit (RBT) creates the wetted cross section features

### Inputs
Downstream Interval (m), Station Interval (m), Wetted Centerline, Wetted Polygon, Site DEM, Wetted Area Depth Raster

### Output
Wetted Cross Sections
### Processing Steps

- The first step is the generation of “seed points” (equal interval points along the input Wetted Centerline that the cross sections will originate from)  
- The first seed point (start of the Wetted Centerline) is identified and assigned a distance of ‘0’  
- Attribute fields are added to a new points to store the sequence (order of points) and distance along the line of each point  
- New points are created at a defined interval (Downstream Interval) starting at the first point on the Wetted Centerline until the end of the line is reached and the final point is created  
- The next step is the layout of the cross sections perpendicular to the input Wetted Centerline  
- 2D cross sections (polylines) are created at each “seed point” and extend until they meet the bounding polygon (Wetted Polygon)  
- Each 2D cross section is iterated over and cross section “station” points are created at the defined interval (Station Interval).  
- The elevation at each station is extracted from the Site DEM – this creates 3D points  
- The 3D points are connected back together to form 3D cross section lines
- The depth at each station interval is extracted from the Depth DEM and stored in the attribute table  
- The resulting 3D polylines are the Wetted Cross Sections  
- The width of each cross section is calculated and stored in the attribute table  
- The max depth of each cross section is the station with the lowest elevation.  
- The average depth of each cross section is the average of the station vertical depths.    

![](http://i.imgur.com/gbH6kol.png)

### Citation
Bailey, P., Ochoski, N. Pouslen, F.