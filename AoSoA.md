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

### Examples

Example: [AoSoA Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstAoSoA.hpp)

```C++
  using T0 = float[3];
  using T1 = double;
  using member_types = Cabana::MemberTypes<T0,T1>;
  //using Tuple_t = Cabana::Tuple<DataTypes>;
  using soa_type = Cabana::SoA<vector_length,member_types>;
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series