## Overview 

A `Slice` gives an accessor to a "slice" of single particle property of an `AoSoA`, which represents an array-style accessor to access values of a single given property

## Implementation

Header File: [Cabana_Slice.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_Slice.hpp)

Usage: To access the particle data stored in an AoSoA. Most notably the class `Slice` is returned by the accessor in [Cabana_AoSoA.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_AoSoA.hpp)

### Interface

```C++
template<typename DataType,
         typename MemorySpace,
         typename MemoryAccessType,
         int VectorLength>
class Slice
```

### Template Parameters

NOTE: Arguments should be automatically generated/implied by the internal Cabana accessors which generate slices for you. It's unlikely you want to spend a lot of effort making your own slices without `auto` type detection

- `Data Type`: The data type of the underlying element
- `Memory Space`: The memory space on which the data live
- `MemoryAccessType`: The type of memory access (default, random, atomic) into the data (as described by [member access tags](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_Types.hpp#L57))
- `Vector Length`: The internal size of the `SoA` which specifies the block size of contiguous element data. Needed for striding between blocks

### Examples

Example: [Slice Tutorial](https://github.com/ECP-copa/Cabana/tree/master/core/example/tutorial/05_slice)

Example: [Slice Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstSlice.hpp)

```C++
  using T0 = float[3];
  using T1 = double;
  using member_types = Cabana::MemberTypes<T0,T1>;
  using memspace = Cabana::HostSpace;
  const int vector_length = 16;
  
  Cabana::AoSoA<member_types,memspace,vector_length> particle_list( num_particles );

   // Get slice to first parameter
   auto slice_0 = particle_list.slice<0>();
```

NOTE: This is aiming to document the user's view of `Slice` as returned by the AoSoA accessor `slice()`, rather then the implementation details of it under the covers.

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series