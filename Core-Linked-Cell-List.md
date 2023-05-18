## Overview 

A linked cell list bins particles based on their location over a Cartesian grid.

## Implementation

Header File: [Cabana_LinkedCellList.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_LinkedCellList.hpp)

Usage: To bin particles in a Cartesian grid.

### Interface

```C++
template<class DeviceType>
class LinkedCellList
```

### Template Parameters
- `DeviceType`: The device type for which the halo data will be allocated and where parallel execution will occur.

### Examples

Example: [Linked Cell List Tutorial](https://github.com/ECP-copa/Cabana/blob/master/example/core_tutorial/08_linked_cell_list/linked_cell_list_example.cpp)

Example: [Linked Cell List Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstLinkedCellList.hpp)

```C++
// Create data including a member for particle coordinates.
using DataTypes = Cabana::MemberTypes<double[3],int>;
using DeviceType = Kokkos::Device<Kokkos::Serial, Kokkos::HostSpace>;
Cabana::AoSoA<DataTypes,DeviceType> aosoa( num_tuple );
auto positions = slice<0>( aosoa );

double grid_min[3] = {0.0,0.0,0.0};
double grid_max[3] = {3.0,3.0,3.0};
double grid_delta[3] = {1.0,1.0,1.0};

// Create the list
Cabana::LinkedCellList<DeviceType> cell_list(
    positions, grid_delta, grid_min, grid_max );

// Permute the particles to be ordered by grid cell
Cabana::permute( cell_list, aosoa );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series