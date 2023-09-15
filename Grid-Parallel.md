## Overview
Cabana::Grid provides capabilities for parallel iteration over structured grids which directly use linear and multi-dimensional `Kokkos::parallel_for` for `Cabana::Grid::grid_parallel_for`.

## Implementation
[Cabana_Grid_Parallel.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_Parallel.hpp)

## Examples
- [Grid Parallel Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstParallel.hpp)

## Usage
```C++
    auto array = Cabana::Grid::createArray<double, device_type>( "label", node_layout );
    auto array_view = array->view();

    Cabana::Grid::grid_parallel_for(
        "local_grid_for", exec_space(), *local_grid, Cabana::Grid::Own(),
        Cabana::Grid::Cell(), KOKKOS_LAMBDA( const int i, const int j, const int k ) {
            for ( int l = 0; l < 4; ++l )
                array_view( i, j, k, l ) = 1.0;
        } );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
