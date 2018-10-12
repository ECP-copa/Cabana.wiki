Cabana uses Kokkos as the underlying on-node runtime. The Cabana runtime must be initialized. This is ultimately to ensure the initialization of the Kokkos runtime that Cabana uses as an implementation detail. Some notes:

- If Kokkos has already been initialized by some other part of the application then this initialization does nothing
- If Kokkos has not yet been initialized then Cabana will do the initialization.

You have two options for initialization:

1. Call `Cabana::initialize()` with argc and argv as below. This will pass any command line argument to the Kokkos runtime.
2. `Call Cabana::initialize()` with no arguments. Defaults and system variables will be used to select things like number of threads.

The Cabana runtime must also be finalized. If Cabana initialized the Kokkos runtime then it will finalize it at this time. If Cabana did not initialize the Kokkos runtime then this function does nothing.

These functions and the core Cabana library elements can be used by including `Cabana_Core.hpp`

The following is a brief code example of using the runtime:
```C++
#include <Cabana_Core.hpp>

int main( int argc, char*** argv)
{
    Cabana::initialize(argc,argv);

    // Any code using Cabana must be called between initialize and
    // finalize.
    std::cout << "Hello world from Cabana!" << std::endl;

    Cabana::finalize();

    return 0
}
```

See the [Hello World Tutorial](https://github.com/ECP-copa/Cabana/blob/master/core/example/tutorial/01_hello_world/hello_world.cpp) for an example of initialization and finalization.

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series