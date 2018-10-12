## Overview 

An `SoA` holds a subset of particle fields together in a logical collection that has the ability to be contiguous in memory.

## Implementation

Header File: [Cabana_SoA.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_SoA.hpp)

Usage: To store a vectorization-friendly collections of contiguous elements that exhibit good alignment. 

### Interface

```C++
template<int VectorLength, typename... Types>
struct SoA;
```

### Parameters
- `Vector Length`: Size of `SoA` vector length -- the number of each element contiguous in memory
- `Types`: The data type stored in the `SoA` 

### Examples

Example: [SoA Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/03_struct_of_arrays/soa_example.cpp)

Example: [SoA Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstSoA.hpp)

```C++
  using T0 = float[3];
  using T1 = double;
  using member_types = Cabana::MemberTypes<T0,T1>;
  //using Tuple_t = Cabana::Tuple<DataTypes>;
  using soa_type = Cabana::SoA<vector_length,member_types>;
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series