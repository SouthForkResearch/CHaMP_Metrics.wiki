---
title: " BANKFULL CROSS SECTIONS"
group: Methods
---
This method outlines the process by which the River Bathymetry Toolkit (RBT) creates the bankfull cross section features

### Inputs
Downstream Interval (m), Station Interval (m), Bankfull Centerline, Bankfull Polygon, Site DEM, Bankfull Area Depth Raster

### Output
Bankfull Cross Sections  
### Processing Steps

- The first step is the generation of “seed points” (equal interval points along the input Bankfull Centerline that the cross sections will original from)  
- The first point (start of the Bankfull Centerline) is identified and assigned a distance of ‘0’  
- Attribute fields are added to a new point shapefile to store the sequence (order of points) and distance along the line  
- New points are created at a defined interval (Downstream Interval) starting at the first point on the Bankfull Centerline until the end of the line is reached and the final point is created  
- The next step is the layout of the cross sections perpendicular to the input Bankfull Centerline  
- 2D cross sections (polylines) are created at each “seed point” and extend until they meet the bounding polygon (Bankfull Polygon)  
- Each 2D cross section is iterated over and cross section station points are created at the defined interval (Station Interval)  
- The elevation at each station interval is extracted from the Site DEM – this creates 3D points  
- The 3D points are connected back together to form 3D cross section lines
- The depth at each station interval is extracted from the Depth DEM and stored in the attribute table  
- The resulting 3D polylines are the Bankfull Cross Sections  
- The width of each cross section is calculated and stored in the attribute table

![](http://i.imgur.com/0berK3e.png)
### Citation
Bailey, P., Ochoski, N. Pouslen, F.