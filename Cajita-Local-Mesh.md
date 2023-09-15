## Overview
The local mesh defines the geometry of the local domain, including sizes, extents, locations, and offsets with the global mesh.

The figure below shows one local domain, where geometric information is highlighted in blue:
![Local mesh](./images/local_mesh.png)

## Implementation
[Cabana_Grid_LocalMesh.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_LocalMesh.hpp)

## Examples
- [Local Mesh Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/07_local_mesh/local_mesh_example.cpp)
- [Local Mesh Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstLocalMesh.hpp)

## Usage
```C++
    int halo_width = 2;
    auto local_grid = Cabana::Grid::createLocalGrid( global_grid, halo_width );

    auto local_mesh = Cabana::Grid::createLocalMesh<device_type>( *local_grid );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
