# iRIC new functions

* Importing grids from *.vtk
* Font default setting on preference dialog
* Colormap editing function improvement (in progress)

# Improvement (bug fix?)
* Visualization of polygon as calculation result is now faster: using vtkPolygon::trianguate() instead of triangle

# Investigation about handling huge data

* *.tpo: delaunay triangulation cause crash when the number of point exceeds 100 million. It seems that triangle cause crash.
* *.tif: Importing GeoTIFF is very slow relative to QGIS. It is assumed that it is because iRIC implements unique function to convert coordinate system

# iRIC-MI

* Mizuho will make contract with River Mechanics in December 2022.

# Next meeting:

* 2023 January 12 Thursday 17:00 in Colorado
* 2023 January 13 Friday 9:00 in Tokyo
