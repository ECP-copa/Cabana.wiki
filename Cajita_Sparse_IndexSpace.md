## Overview

`Cajita_SparseIndexSpace` creates an index space for a sparse grid during each simulation iteration, in which way one can store data from the activated grid only. One can register(insert) occupied grid tiles in each simulation iteration in the sparse index space, which will map a 3D grid index `(i, j, k)` to a 1D value in either Lexicographical order or Morton curve order. One can also search if a given tile is touched.

## Implementation

Header File: [Cajita_SparseIndexSpace.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_SparseIndexSpace.hpp)

Usage: Store information of valid/occupied grid tiles; insert and search for specific tiles/cells.

## Examples
```C++
    // some basic settings related to the domain size
    int size_per_dim = 64;
    double cell_size = 0.1;
    int pre_alloc_size = size_per_dim * size_per_dim;
    std::array<double, 3> global_low_corner = { 1.2, 3.3, -2.8 };
    std::array<double, 3> global_high_corner = {
        global_low_corner[0] + cell_size * global_cells_per_dim[0],
        global_low_corner[1] + cell_size * global_cells_per_dim[1],
        global_low_corner[2] + cell_size * global_cells_per_dim[2] };

    // create a sparse global mesh
    auto global_mesh = createSparseGlobalMesh(
        global_low_corner, global_high_corner, global_cells_per_dim );

    // create a new sparseMap
    auto sis = createSparseMap<TEST_EXECSPACE>( global_mesh, pre_alloc_size );

    // register tiles to the sparseMap 
    // all the tiles are registered in the sparseMap
    Kokkos::parallel_for(
        "insert_cell_to_sparse_map",
        Kokkos::RangePolicy<TEST_EXECSPACE>( 0, size_per_dim ),
        KOKKOS_LAMBDA( int i ) {
            for ( int j = 0; j < size_per_dim; j++ )
                for ( int k = 0; k < size_per_dim; k++ )
                {
                    sis.insertCell( i, j, k );
                }
        } );
```