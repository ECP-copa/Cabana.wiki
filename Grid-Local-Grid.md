## Overview
The local grid defines the indexing for a single part of the domain decomposition.

The figure below highlights one local domain of a total system, where indexing information is again shown in red. The ghosted information from neighboring ranks can be optionally used (right):
![Local grid](./images/local_grid.png)

The local grid contains many index spaces in order to iterate in parallel. The primary index spaces for a given entity (`Cell`, `Node`, `Face<Dim>`, `Edge<Dim>`) can use either `Local` or `Global` indexing and either exclude ghosted entities (`Own`):
![Own index space](./images/local_grid_index_space_own.png)
or include ghosted entites (`Ghost`), depending on the user's physics:
![Ghost index space](./images/local_grid_index_space_ghost.png)

In addition, shared index spaces define the regions within the halo width of the MPI boundary, while boundary index spaces are regions within the halo width of the global domain. Note that if the system is periodic there are no global boundaries and therfore every boundary index space is empty. Examples of shared and boundary index spaces for `Own` (without ghosts) are within the local system boundaries:
![Own shared/boundary index space](./images/local_grid_index_space_shared_own.png)

These shared or boundary index spaces can similarly be created with `Ghost` indexing included, which can be outside the local system boundaries:
![Ghost shared/boundary index space](./images/local_grid_index_space_shared_ghost.png)

## Implementation
[Cabana_Grid_LocalGrid.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_LocalGrid.hpp)

## Examples
- [Local Grid Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/06_local_grid/local_grid_example.cpp)
- [Local Grid Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstLocalGrid.hpp)

## Usage
```C++
    auto global_grid = Cabana::Grid::createGlobalGrid( MPI_COMM_WORLD, global_mesh,
                                                       is_dim_periodic, partitioner );

    int halo_width = 2;
    auto local_grid = Cabana::Grid::createLocalGrid( global_grid, halo_width );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
