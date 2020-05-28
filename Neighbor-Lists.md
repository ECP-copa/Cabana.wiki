## VerletList

Given a list of particle positions, for every particle in the list a 
Verlet list computes the other particles in the list that are within
some specified cutoff distance from the particle. Once created, the
Verlet list data can be accessed with the neighbor list interface.

## Implementation

Header File: [Cabana_VerletList.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_VerletList.hpp)

Usage: Creating a neighbor list via a Verlet List  

### Interface

```C++
template<class MemorySpace,class AlgorithmTag,class LayoutTag>
class VerletList
```

### Template Parameters
- `Memory`: The memory space in which the neighbor list data will be allocated
- `AlgorithmTag`: Algorithm type indicator. Valid parameters are `FullNeighborTag` for building full neighbor lists and `HalfNeighborTag` for building half neighbor lists.
- `LayoutTag`: Data layout indicator. Valid parameters are `VerletLayoutCSR` for using compressed sparse row and `VerletLayout2D` for using a two dimensional array.

### Examples

Example: [Verlet List Tutorial](https://github.com/ECP-copa/Cabana/blob/master/example/tutorial/09_verlet_list/verlet_list_example.cpp)

Example: [Verlet List Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstNeighborList.hpp)

```C++
// Define data including particle coordinates
using DataTypes = Cabana::MemberTypes<double[3],int>;
using DeviceType = Kokkos::Device<Kokkos::Serial, Kokkos::HostSpace>;
Cabana::AoSoA<DataTypes,DeviceType> aosoa( num_tuple );
auto positions = aosoa.slice<0>();

// Define the bounding box of the grid
double grid_min[3] = {0.0,0.0,0.0};
double grid_max[3] = {3.0,3.0,3.0};

// Create the neighbor list for particles within a given radius.
double neighborhood_radius = 0.25;
double cell_ratio = 1.0;
using ListAlgorithm = Cabana::FullNeighborTag;
using ListLayout = Cabana::VerletLayoutCSR;
using ListType = Cabana::VerletList<DeviceType,ListAlgorithm,ListLayout>;
ListType verlet_list( positions, 0, positions.size(),
                      neighborhood_radius, cell_ratio,
                      grid_min, grid_max );

```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series