## Overview
The Cajita Halo enables grid data uniquely owned by one rank to be shared with neighboring ranks as ghost data. The grid `Halo` class stores the communication plan and the `gather` and `scatter` functions perform the communication.

## Implementation
[Cajita_Halo.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_Halo.hpp)

## Examples
- [Grid Halo Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstHalo3d.hpp)

## Usage
```C++
    auto scalar_grid_field =
        Cajita::createArray<double, device_type>( "scalar_grid_field", scalar_layout );

    auto scalar_halo = Cajita::createHalo( *scalar_grid_field, Cajita::FullHaloPattern() );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
