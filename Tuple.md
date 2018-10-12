## Overview 

A `Tuple` holds a subset of particle fields together in a logical collection that has the ability to be contiguous in memory.

## Implementation

Header File: [Cabana_Tuple.hpp](https://github.com/ECP-copa/Cabana/blob/master/core/src/Cabana_Tuple.hpp)

Usage: To describe a collection of typed elements, to be used as the underlying data types in views

### Interface

```C++
template<typename... Types>
struct Tuple<MemberTypes<Types...> >
```

### Template Parameters
- `Types`: Define the datatypes to be stored in the `Tuple` via `Cabana::MemberDataTypes`. The types defined in `Cabana::MemberDataTypes` can be any POD type who's size is known at compile time or any type that is trivial.

### Examples

Example: [Tuple Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/02_tuple/tuple_example.cpp)

Example: [Tuple Unit Test](https://github.com/ECP-copa/Cabana/blob/master/core/unit_test/tstTuple.hpp)

```C++
  using T0 = float[3];
  using T1 = double;
  using DataTypes = Cabana::MemberTypes<T0,T1>;
  using Tuple_t = Cabana::Tuple<DataTypes>;
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series