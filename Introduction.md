Cabana is an MPI+Kokkos performance portable library for particle-based simulations developed by the Co-Design Center for Particle Applications (CoPA). Simulation methods that could use Cabana include molecular dynamics (MD), particle-in-cell (PIC) and material point method (MPM), and N-body gravity, among others. Cabana provides particle data structures, algorithms, and utilities to enable simulations on a variety of platforms including many-core architectures and GPUs through Kokkos and on multi-node systems through MPI.  

Cabana uses Kokkos as the underlying on-node runtime, which must be initialized and finalized. If using MPI capabilities of Cabana, it should be initialized before Kokkos and finalized after Kokkos.

See the [Hello World Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/01_hello_world/hello_world.cpp) for an example of Kokkos initialization and finalization.

The core Cabana library elements can be used by including `Cabana_Core.hpp`

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series