## Overview
The global grid defines the indexing across the global mesh in order to later set up domain decomposition.

The figure below highlights that the global grid defines indexing information (red) and associated partitioning (grey) across the entire system:
![Global grid](./images/global_grid.png)

## Implementation
[Cabana_Grid_GlobalGrid.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_GlobalGrid.hpp)

## Examples
- [Global Grid Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/04_global_grid/global_grid_example.cpp)
- [Global Grid Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstGlobalGrid.hpp)

## Usage
```C++
    auto global_mesh = Cabana::Grid::createUniformGlobalMesh(
        global_low_corner, global_high_corner, global_num_cell );

    std::array<bool, 2> is_dim_periodic = { true, true };
    Cabana::Grid::DimBlockPartitioner<2> partitioner;

    auto global_grid = Cabana::Grid::createGlobalGrid( MPI_COMM_WORLD, global_mesh,
                                                       is_dim_periodic, partitioner );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series