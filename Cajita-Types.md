## Overview
Cabana::Grid holds types for the various features of rectilinear meshes.

Geometric entity types are shown in the figure below:
![Entity types](./images/mesh_types.png)

## Implementation
Header File: [Cabana_Grid_Types.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_Types.hpp)

## Types
- Spatial dimension index: `Dim`
- Geometric entity types: `Cell`, `Node`, `Face`, `Edge`
- Decomposition type: `Own` or `Ghost`
- Index type: `Local` or `Global`
- Mesh type: `UniformMesh`, `NonUniformMesh`, `SparseMesh`

## Examples
- [Types Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/01_types/types_example.cpp)

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series