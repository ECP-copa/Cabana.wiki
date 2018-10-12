## Overview 

A linked cell list bins particles based on their location over a Cartesian grid.

## Implementation

Header File: [Cabana_LinkedCellList.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_LinkedCellList.hpp)

Usage: To bin particles in a Cartesian grid.

### Interface

```C++
template<class MemorySpace>
class LinkedCellList
```

### Template Parameters
- `MemorySpace`: The memory space in which the cell list will be allocated.

### Examples

Example: [Linked Cell List Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/08_linked_cell_list/linked_cell_list.cpp)

Example: [Linked Cell List Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstLinkedCellList.hpp)

```C++
// Create data including a member for particle coordinates.
using DataTypes = Cabana::MemberTypes<double[3],int>;
using MemorySpace = Cabana::HostSpace;
Cabana::AoSoA<DataTypes,MemorySpace> aosoa( num_tuple );
auto positions = aosoa.slice<0>();

double grid_min[3] = {0.0,0.0,0.0};
double grid_max[3] = {3.0,3.0,3.0};
double grid_delta[3] = {1.0,1.0,1.0};

// Create the list
Cabana::LinkedCellList<MemorySpace> cell_list(
    positions, grid_delta, grid_min, grid_max );

// Permute the particles to be ordered by grid cell
Cabana::permute( cell_list, aosoa );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series