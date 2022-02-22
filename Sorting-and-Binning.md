## Overview 

Cabana AoSoA objects can be sorted, binned, and permuted based on a variety of user-defined parameters.

## Implementation

Header File: [Cabana_Sort.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_Sort.hpp)

Usage: To bin, sort, and permute AoSoA data.

### Examples

Example: [Sorting/Binning Tutorial](https://github.com/ECP-copa/Cabana/blob/master/example/core_tutorial/07_sorting/sorting_example.cpp)

Example: [Sorting/Binning Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstSort.hpp)


```C++
using DataTypes = Cabana::MemberTypes<double,int>;
using DeviceType = Kokkos::Device<Kokkos::Serial, Kokkos::HostSpace>;
Cabana::AoSoA<DataTypes,DeviceType> aosoa( num_tuple );

// Create keys
auto keys = slice<1>( aosoa );

// Sort
auto sort_data = Cabana::sortByKey( keys );
Cabana::permute( sort_data, aosoa );

// Bin
int num_bin = 2;
auto bin_data = Cabana::binByKey( keys, num_bin );
Cabana::permute( bin_data, aosoa );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series