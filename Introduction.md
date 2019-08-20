Cabana is an MPI+Kokkos performance portable library for particle-based simulations.

Kokkos, as the underlying on-node runtime, must be initialized and finalized. If using MPI capabilities of Cabana, it should be initialized before Kokkos and finalized after Kokkos.

See the [Hello World Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/01_hello_world/hello_world.cpp) for an example of Kokkos initialization and finalization.

The core Cabana library elements can be used by including `Cabana_Core.hpp`

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series