## Overview
Cajita provides methods for interpolating data back and forth between particles and grids: particle-to-grid (p2g) and grid-to-particle (g2p).
![Interpolation](./images/interpolation.png)

## Implementation
[Cajita_Interpolation.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_Interpolation.hpp)

## Examples
- [Interpolation Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstInterpolation3d.hpp)

## Usage
```C++
    auto scalar_p2g =
        Cajita::createScalarValueP2G( scalar_particle_field, -0.5 );
    Cajita::p2g( scalar_p2g, particle_positions, num_particles,
                 Cajita::Spline<1>(), *scalar_halo, *scalar_grid_field );

     auto scalar_value_g2p =
        Cajita::createScalarValueG2P( scalar_particle_field, -0.5 );
    Cajita::g2p( *scalar_grid_field, *scalar_halo, particle_positions,
                 num_particles, Cajita::Spline<1>(), scalar_value_g2p );
```             
This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series
