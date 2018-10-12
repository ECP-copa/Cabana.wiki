## Overview 

An `AoSoA` represents tuples and their data via an array-of-structs-of-arrays.

## Implementation

Header File: [Cabana_AoSoA.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_AoSoA.hpp)

Usage: To store a vectorization-friendly collections of contiguous elements that exhibit good alignment. 

### Interface

```C++
template<class DataTypes,
         class MemorySpace,
         int VectorLength>
class AoSoA
```

### Parameters
- `Data Types`: The data type stored in collections of underyling `SoA`s 
- `Memory Space`: The memory space on which to allocate the data
- `Vector Length`: The internal size of the `SoA` which specifies the block size of contiguous element data. If this is not specified, a sensible default will be chosen based on default execution space/platform 

### Examples

Example: [AoSoA Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/04_aosoa/aosoa_example.cpp)

Example: [AoSoA Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstAoSoA.hpp)

```C++
  using T0 = float[3];
  using T1 = double;
  using member_types = Cabana::MemberTypes<T0,T1>;
  using memspace = Cabana::HostSpace;
  const int vector_length = 16;
  
  Cabana::AoSoA<member_types,memspace,vector_length> particle_list( num_particles );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series