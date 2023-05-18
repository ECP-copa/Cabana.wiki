## Overview
The local grid defines the indexing for a single part of the domain decomposition.

The figure below highlights one local domain of a total system, where indexing information is again shown in red. The ghosted information from neighboring ranks can be optionally used (right):
![Local grid](./images/local_grid.png)

## Implementation
[Cajita_LocalGrid.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_LocalGrid.hpp)

## Examples
- [Local Grid Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/06_local_grid/local_grid_example.cpp)
- [Local Grid Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstLocalGrid.hpp)

## Usage
```C++
    auto global_grid = Cajita::createGlobalGrid( MPI_COMM_WORLD, global_mesh,
                                                 is_dim_periodic, partitioner );

    int halo_width = 2;
    auto local_grid = Cajita::createLocalGrid( global_grid, halo_width );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
