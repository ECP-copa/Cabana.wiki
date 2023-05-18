Cabana is an MPI+Kokkos performance portable library for particle-based simulations. The core Cabana library elements can be used by including `Cabana_Core.hpp`

Kokkos, as the underlying on-node runtime, must be initialized and finalized. If using MPI capabilities of Cabana, it should be initialized before Kokkos and finalized after Kokkos.

```C++
#include <Cabana_Core.hpp>
#include <iostream>

int main( int argc, char* argv[] )
{
    /* Kokkos::ScopeGuard initializes Kokkos and guarantees it is finalized. */
    Kokkos::ScopeGuard scope_guard(argc, argv);

    /* Any code using Cabana should be after the ScopeGuard is constructed. */
    std::cout << "Hello world from Cabana!" << std::endl;

    return 0;
}
```

See the [Hello World Tutorial](https://github.com/ECP-copa/Cabana/blob/master/example/core_tutorial/01_hello_world/hello_world.cpp) for an example of Kokkos initialization and finalization.

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series