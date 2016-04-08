# README #

### 2d Automatic Cartesian Mesh Generator

This is a code to generate cartesian meshes based on quadtree data strucure
and simple cut cells on the solid boundaries. I generated a nice data structure
for the mesh but there is still a lot of things to do.

### Current Capabilities
* Uniform mesh generation to desired depth
* Import geometry as a polygon
* Export mesh in vtk format using vtk library
* Cut-cell determination algorithm (in/out test)

### Soon to be added
* Geometric and solution refinement
* Improvement of data structures
* Data-parallel distribution of the mesh 