## Overview
All meshes in Cajita are logically rectilinear: each mesh cell is either cubic or rectangular. The global mesh defines the geometry of entire system across prior to domain decomposition.

## Implementation
[Cajita_GlobalGrid.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_GlobalGrid.hpp)

## Examples
- [Global Grid Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/04_global_grid/global_grid_example.cpp)
- [Global Grid Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstGlobalGrid.hpp)

```C++
    auto global_mesh = Cajita::createUniformGlobalMesh(
        global_low_corner, global_high_corner, global_num_cell );

    std::array<bool, 2> is_dim_periodic = { true, true };
    Cajita::DimBlockPartitioner<2> partitioner;

    auto global_grid = Cajita::createGlobalGrid( MPI_COMM_WORLD, global_mesh,
                                                 is_dim_periodic, partitioner );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series