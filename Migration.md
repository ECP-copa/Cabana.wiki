## Migration

Migration is the movement of data using MPI from one uniquely owned decomposition to another uniquely owned decomposition. In Cabana, the communication plan for migration is encapsulated in the `Distributor` class and is moved with the `migrate` function.

## Implementation

Header File: [Cabana_Distributor.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_Distributor.hpp)

Usage: Set up communication plan for moving particle data 

### Interface

```C++
template<class MemorySpace,class AlgorithmTag>
class Distributor
```

### Template Parameters
- `MemorySpace`: The memory space in which the distribution data will be allocated

### Examples

Example: [Distributor Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/12_migration)

Example: [Distributor Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstDistributor.hpp)

```C++
// Get MPI parameters
MPI_Comm_rank( MPI_COMM_WORLD, &comm_rank );
MPI_Comm_size( MPI_COMM_WORLD, &comm_size );

// Define data including particle coordinates
using DataTypes = Cabana::MemberTypes<double[3],int>;
Cabana::AoSoA<DataTypes,MemorySpace> aosoa( num_tuple );
auto positions = aosoa.slice<0>();

// Define MPI ranks to send each particle to
Kokkos::View<int*,MemorySpace> export_ranks( "export_ranks", num_tuple );
Kokkos::deep_copy(export_ranks, next_rank);

// Define unique neighboring MPI ranks
std::vector<int> neighbors = { previous_rank, comm_rank, next_rank };

// Create the distributor
Cabana::Distributor<MemorySpace> distributor( MPI_COMM_WORLD, export_ranks, neighbors );

// Migrate the data (in-place)
Cabana::migrate( distributor, aosoa );

```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series