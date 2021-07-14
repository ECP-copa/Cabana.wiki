To build Cabana with optional libraries, add the path to the installation to the `CMAKE_PREFIX_PATH`. If a given library is found, the Cabana interface to it is automatically built.

## MPI

If MPI is already in the system paths it is not necessary to manually add it to the `CMAKE_PREFIX_PATH`). To require building Cabana with MPI add `-D Cabana_REQUIRE_MPI=ON`. 

CMake can be used to specify alternative MPI settings. If you have built Cabana with CUDA support, you must also have a GPU-aware MPI implementation as Cabana directly uses this capability for efficient communication. See your MPI implementation for details on how to enable this. If GPU support is not enabled in Cabana then a GPU-aware MPI implementation is not needed.

## ArborX
Instructions for building ArborX are available: https://github.com/arborx/ArborX

To require building Cabana with ArborX, add `-D Cabana_REQUIRE_ARBORX=ON`. 

## heFFTe
Instructions for building heFFTe are available: https://bitbucket.org/icl/heffte

To require building Cabana with heFFTe, add `-D Cabana_REQUIRE_HEFFTE=ON`. 

## HYPRE
Instructions for building HYPRE are available: https://github.com/hypre-space/hypre

To require building Cabana with HYPRE, add `-D Cabana_REQUIRE_HYPRE=ON`. 
