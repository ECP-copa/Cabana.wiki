## Overview 

A `Tuple` holds a subset of particle fields together in a logical collection that has the ability to be contiguous in memory.

## Implementation

Header File: [Cabana_Tuple.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_Tuple.hpp)

Usage: To describe a collection of typed elements, to be used as the underlying data types in vies/

Example: [Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstTuple.hpp)

### Interface

```C++
template<typename... Types>
struct Tuple<MemberTypes<Types...> >
   : SoA<1,MemberTypes<Types...> >
```

### Parameters
`Types` ...
