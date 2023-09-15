## Overview
Each index space represents a contiguous set of structured multidimensional indices which is then used to describe how to iterate over Cabana grids and arrays in parallel.

## Implementation
[Cabana_Grid_IndexSpace.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_IndexSpace.hpp)

## Examples
- [Index Space Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/05_index_space/index_space_example.cpp)
- [Index Space Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstIndexSpace.hpp)

## Usage
```C++
Cabana::Grid::IndexSpace<1> is1( { 5 } );
Cabana::Grid::IndexSpace<2> is2( { 4, 3 }, { 8, 9 } );
Cabana::Grid::IndexSpace<3> is3( { 5, 4, 8 } );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series