
The following is a guide for configuring, building, and testing Cabana on a variety of computing platforms. Please open an issue should you need assistance or desire clarification. 

## Dependencies

Cabana has a minimal number of dependencies:

|Dependency | Version | Required | Details|
|---------- | ------- |--------  |------- |
|CMake      | 3.9+    | Yes      | Build system
|Kokkos     | 3.2+    | Yes      | Portable on-node parallelism
|CUDA       | 9+      | No       | Programming model for NVIDIA GPUs
|HIP        | 3.5+    | No       | Programming model for AMD GPUs
|SYCL       | nightly | No       | Programming model for Intel GPUs
|MPI        | GPU Aware if CUDA/HIP/SYCL Enabled | No     | Message Passing Interface
|ArborX     | master  | No       | (Experimental) Performance portable geometric search
|heFFTe     | 2.0.0   | No       | (Experimental) Performance portable fast Fourier transforms
|hypre      | 2.22.0  | No       | Preconditioners and solvers

* Please note that you should compile both Kokkos and Cabana with the same compiler (both family and version), as the Cabana build system inherits compile flags from Kokkos.

### Obtaining Kokkos

Many systems will already have Kokkos available. If your system has your desired configuration available you are able to skip this step.

To clone the the latest version of Kokkos into a new directory which we will
refer to as ``./kokkos`` (you may find it useful to add the full path as a variable,  ``$KOKKOS_SRC_DIR``):


```
   git clone https://github.com/kokkos/kokkos.git
```
Most head versions of Kokkos should work, but the current officially supported version is *3.0* (note that versions prior to 3.0 did not offer CMake builds).

### Obtaining Cabana

The first step to obtaining Cabana is cloning the ``master`` branch of the
library into a directory we will refer to as `./cabana` (you may find it useful to add the full path as a variable,  ``$CABANA_SRC_DIR``):

```
   git clone https://github.com/ECP-copa/Cabana.git
```

### CPU Build 

The following shows how to build a simple working version of Cabana that operates on CPU. 

#### Building Kokkos

If you prefer to use an existing install of Kokkos, skip this step and move to [building Cabana](https://github.com/ECP-copa/Cabana/wiki/Build-Instructions/#building-cabana). 

Please note, you can also obtain Kokkos from spack if desired. 

To build Kokkos manually: 

```cmake
    # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED ABSOLUTE PATH
    cd ./kokkos
    export KOKKOS_INSTALL_DIR=`pwd`/build/install
    mkdir build
    cd build
    cmake \
      -D CMAKE_BUILD_TYPE="Release" \
      -D CMAKE_INSTALL_PREFIX=$KOKKOS_INSTALL_DIR \
      -D Kokkos_ENABLE_OPENMP=ON \
      -D Kokkos_ENABLE_SERIAL=ON \
      \
      .. ;
    make install
    cd ../.. # Go back to top level dir 
```

See `kokkos/BUILD.md` for further options and optimization flags for your specific architecture.

#### Building Cabana

Cabana will be built with any of the parallel backends that Kokkos was built with (e.g. Serial, OpenMP, Pthread, and CUDA). The `REQUIRE` options ensure a given backend desired for Cabana was built for Kokkos.

The core library and Cajita (particle-grid capabilities) are both enabled by default. Examples, unit tests, and performance tests are available, but not enabled by default. Note that Cabana is now a header-only library.

```cmake
   # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED PATH
    cd ./Cabana
    export CABANA_INSTALL_DIR=`pwd`/build/install
    mkdir build
    cd build
    cmake \
      -D CMAKE_BUILD_TYPE="Debug" \
      -D CMAKE_PREFIX_PATH=$KOKKOS_INSTALL_DIR \
      -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
      -D Cabana_REQUIRE_OPENMP=ON \
      -D Cabana_ENABLE_EXAMPLES=ON \
      -D Cabana_ENABLE_TESTING=ON \
      -D Cabana_ENABLE_PERFORMANCE_TESTING=OFF \
      -D Cabana_ENABLE_CAJITA=ON \
      \
      .. ;
    make install
```

To build an optimized version of Cabana change `CMAKE_BUILD_TYPE` from `Debug` to `Release`.

#### Specifying Additional Compiler Options

If you want to set additional compiler options (such as asking the compiler to do platform specific optimizations, or have it return optimization reports), as with normal `cmake` applications, you can use the variable `CMAKE_CXX_FLAGS`. An example of this may looks like adding:

```
   -D CMAKE_CXX_FLAGS="-march=native" 
```

### CUDA Build

The following shows how to build a simple working version of Cabana that operates on NVIDIA *GPU*. This is more complex, and you may choose to initially work with CPU only.

#### Building Kokkos (CUDA)

If you prefer to use an existing install of Kokkos, please do so but ensure it has CUDA support enabled.

Please note, you can also obtain Kokkos from spack if desired (using `+cuda`). 

*You will also need an install of CUDA, which can normally be loaded from a module*

```
   module load cuda
```

Cabana and Kokkos build with CUDA support using the Kokkos-provided `nvcc_wrapper` which behaves as a compiler wrapper in a similar manner to MPI compilers. The `nvcc_wrapper` is located in `kokkos/bin/nvcc_wrapper`. To indicate which host C++ compiler you would like it to wrap you need to set an environment variable, `NVCC_WRAPPER_DEFAULT_COMPILER`, to point to your desired compiler (e.g. `/usr/bin/g++`).

Please ensure you replace the correct architecture flags below for your target platform. For NVIDIA GPU configuration to use the Kokkos CUDA backend, we need to know the architecture capability of the GPU. We can
check this by using NVIDIA device query:

```bash
  /usr/local/cuda-9.0/samples/1_Utilities/deviceQuery/deviceQuery Starting...

   CUDA Device Query (Runtime API) version (CUDART static linking)

  Detected 1 CUDA Capable device(s)

  Device 0: "GeForce GTX 770"
    CUDA Driver Version / Runtime Version          9.1 / 9.0
    CUDA Capability Major/Minor version number:    3.0
    Total amount of global memory:                 4035 MBytes (4231200768 bytes)
    ( 8) Multiprocessors, (192) CUDA Cores/MP:     1536 CUDA Cores
    GPU Max Clock rate:                            1189 MHz (1.19 GHz)
    Memory Clock rate:                             3505 Mhz
    Memory Bus Width:                              256-bit
    L2 Cache Size:                                 524288 bytes

    ...

  deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 9.1, CUDA Runtime Version = 9.0, NumDevs = 1
  Result = PASS
```
The output we are looking for is ``CUDA Capability Major/Minor version number``
which for this card is version `3.0`. We have used the `Kepler30` option in the example Kokkos configuration below to reflect this.

To build Kokkos manually: 

```cmake
    # TODO: YOU, THE USER, SHOULD CHANGE THESE TO YOUR DESIRED SETTINGS
    export KOKKOS_SRC_DIR=`pwd`/kokkos
    export KOKKOS_INSTALL_DIR=$KOKKOS_SRC_DIR/build/install

    cd ./kokkos
    mkdir build
    cd build
    cmake \
      -D CMAKE_BUILD_TYPE="Release" \
      -D CMAKE_CXX_COMPILER=$KOKKOS_SRC_DIR/bin/nvcc_wrapper \
      -D CMAKE_INSTALL_PREFIX=$KOKKOS_INSTALL_DIR \
      -D Kokkos_ENABLE_SERIAL=ON \
      -D Kokkos_ENABLE_OPENMP=ON \
      -D Kokkos_ENABLE_CUDA=ON \
      -D Kokkos_ENABLE_CUDA_LAMBDA=ON \
      -D Kokkos_ARCH_KEPLER30=ON \
      \
      .. ;
    make install
    cd ../.. # Go back to top level dir 
```

There are a few key features to this configuration:

* Because we are doing a CUDA-enabled build we are using ``nvcc_wrapper`` to
  compile Kokkos. If you are not using CUDA, or using a new enough version of Kokkos, you can simply use your host C++ compiler.
* We have specified the NVIDIA GPU compute capability as an extra compiler
  flag.
* We use lambda functions with Kokkos within Cabana for CUDA builds so we enable that option as well.

Extra Kokkos options may always be added or options removed from this
configuration depending on the architecture for which Kokkos and Cabana are
being configured.

#### Building Cabana (CUDA)

Note that we also use the `nvcc_wrapper` to compile Cabana

```cmake
   # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED PATH
    cd ./Cabana
    export CABANA_INSTALL_DIR=`pwd`/build/install
    mkdir build
    cd build
    cmake \
     -D CMAKE_BUILD_TYPE="Debug" \
     -D CMAKE_PREFIX_PATH=$KOKKOS_INSTALL_DIR \
     -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
     -D CMAKE_CXX_COMPILER=$KOKKOS_SRC_DIR/bin/nvcc_wrapper \
     -D Cabana_REQUIRE_CUDA=ON \
     -D Cabana_ENABLE_TESTING=ON \
     -D Cabana_ENABLE_EXAMPLES=ON \
     .. ;
    make install
```

To build an optimized version of Cabana change `CMAKE_BUILD_TYPE` from `Debug` to `Release`.

#### Building Kokkos (HIP)
To build Kokkos for AMD GPU, analogous settings to the NVIDIA build above are needed. This includes enabling the Kokkos HIP backend, using `hipcc` compiler, and setting the architecture of the GPU being used:
```cmake
    # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED PATH
    export KOKKOS_INSTALL_DIR=`pwd`/kokkos/build/install

    cd ./kokkos
    mkdir build
    cd build
    cmake \
      -D CMAKE_BUILD_TYPE="Release" \
      -D CMAKE_CXX_COMPILER=hipcc \
      -D CMAKE_INSTALL_PREFIX=$KOKKOS_INSTALL_DIR \
      -D Kokkos_ENABLE_HIP=ON \
      -D Kokkos_ARCH_VEGA908=ON \
      .. ;
    make install
```

#### Building Cabana (HIP)
```cmake
   # TODO: YOU, THE USER, SHOULD CHANGE THESE TO YOUR DESIRED PATHS
    cd ./Cabana
    export CABANA_INSTALL_DIR=`pwd`/build/install

    mkdir build
    cd build
    cmake \
     -D CMAKE_BUILD_TYPE="Release" \
     -D CMAKE_CXX_COMPILER=hipcc \
     -D CMAKE_PREFIX_PATH=$KOKKOS_INSTALL_DIR \
     -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
     -D Cabana_ENABLE_TESTING=ON \
     -D Cabana_ENABLE_EXAMPLES=ON \
     .. ;
    make install
```
Note the only necessary change here is the `hipcc` compiler; the `Cabana_REQUIRE_HIP` can also be used if desired.

#### Building Kokkos (SYCL)
To build Kokkos for Intel GPU, similar settings to the above GPU builds are needed. This includes enabling the Kokkos SYCL backend, using an appropriate compiler, and setting the architecture of the GPU being used. Kokkos SYCL also requires C++17.
```cmake
    # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED SETTING
    export KOKKOS_INSTALL_DIR=`pwd`/kokkos/build/install

    cd ./kokkos
    mkdir build
    cd build
    cmake \
      -D CMAKE_BUILD_TYPE="Release" \
      -D CMAKE_CXX_STANDARD=17 \
      -D CMAKE_CXX_COMPILER=icpx \
      -D CMAKE_INSTALL_PREFIX=$KOKKOS_INSTALL_DIR \
      -D Kokkos_ENABLE_SYCL=ON \
      -D Kokkos_ARCH_INTEL_GEN=ON \
      .. ;
    make install
```

#### Building Cabana (SYCL)
```cmake
   # TODO: YOU, THE USER, SHOULD CHANGE THESE TO YOUR DESIRED PATHS
    cd ./Cabana
    export CABANA_INSTALL_DIR=`pwd`/build/install

    mkdir build
    cd build
    cmake \
     -D CMAKE_BUILD_TYPE="Release" \
     -D CMAKE_CXX_STANDARD=17 \
     -D CMAKE_CXX_COMPILER=icpx \
     -D CMAKE_PREFIX_PATH=$KOKKOS_INSTALL_DIR \
     -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
     -D Cabana_ENABLE_TESTING=ON \
     -D Cabana_ENABLE_EXAMPLES=ON \
     .. ;
    make install
```
Again, the only necessary change here is for the compiler to match the one used to build Kokkos (the `Cabana_REQUIRE_SYCL` flag is optional).


### Building Cabana with optional libraries

To build Cabana with any optional library, add the path to the installation to the `CMAKE_PREFIX_PATH`. If a given library is found, the Cabana interface to it is automatically built.

#### MPI

If MPI is already in the system paths it is not necessary to manually add it to the `CMAKE_PREFIX_PATH`). To require building Cabana with MPI add `-D Cabana_REQUIRE_MPI=ON`. 

CMake can be used to specify alternative MPI settings. If you have built Cabana with CUDA support, you must also have a GPU-aware MPI implementation as Cabana directly uses this capability for efficient communication. See your MPI implementation for details on how to enable this. If GPU support is not enabled in Cabana then a GPU-aware MPI implementation is not needed.

#### ArborX
Instructions for building ArborX are available: https://github.com/arborx/ArborX

To require building Cabana with ArborX, add `-D Cabana_REQUIRE_ARBORX=ON`. 

#### heFFTe
Instructions for building heFFTe are available: https://bitbucket.org/icl/heffte

To require building Cabana with heFFTe, add `-D Cabana_REQUIRE_HEFFTE=ON`. 

#### HYPRE
Instructions for building HYPRE are available: https://github.com/hypre-space/hypre

To require building Cabana with HYPRE, add `-D Cabana_REQUIRE_HYPRE=ON`. 

## Spack

A spack package is currently under development, and will be made available in future releases. 

### Build, Test, and Install

Once configured build and install Cabana in ``CABANA_BUILD_DIR`` with:

```bash
   make -j $BUILD_NUM_THREADS
   make install
```

Ensure installation by checking the installed libraries an headers in
``CABANA_INSTALL_DIR``. If tests are enable you can run the Cabana unit test
suite with ``ctest``. A successful test output should look something like
this (with different tests depending on the version of Cabana and your configuration options):

```bash
   bash$ ctest
Test project /build/Cabana/release
      Start  1: Version_test
 1/48 Test  #1: Version_test ......................   Passed    0.07 sec
      Start  2: Index_test
 2/48 Test  #2: Index_test ........................   Passed    0.01 sec
      Start  3: CartesianGrid_test
 3/48 Test  #3: CartesianGrid_test ................   Passed    0.01 sec
      Start  4: SoA_test
 4/48 Test  #4: SoA_test ..........................   Passed    0.01 sec
      Start  5: AoSoA_test_SERIAL
 5/48 Test  #5: AoSoA_test_SERIAL .................   Passed    0.01 sec
      Start  6: Slice_test_SERIAL
 6/48 Test  #6: Slice_test_SERIAL .................   Passed    0.01 sec
      Start  7: DeepCopy_test_SERIAL
 7/48 Test  #7: DeepCopy_test_SERIAL ..............   Passed    0.03 sec
      Start  8: Tuple_test_SERIAL
 8/48 Test  #8: Tuple_test_SERIAL .................   Passed    0.01 sec
      Start  9: Sort_test_SERIAL
 9/48 Test  #9: Sort_test_SERIAL ..................   Passed    0.04 sec
      Start 10: LinkedCellList_test_SERIAL
10/48 Test #10: LinkedCellList_test_SERIAL ........   Passed    0.01 sec
      Start 11: NeighborList_test_SERIAL
11/48 Test #11: NeighborList_test_SERIAL ..........   Passed    0.27 sec
      Start 12: Parallel_test_SERIAL
12/48 Test #12: Parallel_test_SERIAL ..............   Passed    0.02 sec
      Start 13: AoSoA_test_OPENMP_1
13/48 Test #13: AoSoA_test_OPENMP_1 ...............   Passed    0.02 sec
      Start 14: AoSoA_test_OPENMP_2
14/48 Test #14: AoSoA_test_OPENMP_2 ...............   Passed    0.01 sec
      Start 15: Slice_test_OPENMP_1
15/48 Test #15: Slice_test_OPENMP_1 ...............   Passed    0.02 sec
      Start 16: Slice_test_OPENMP_2
16/48 Test #16: Slice_test_OPENMP_2 ...............   Passed    0.01 sec
      Start 17: DeepCopy_test_OPENMP_1
17/48 Test #17: DeepCopy_test_OPENMP_1 ............   Passed    0.02 sec
      Start 18: DeepCopy_test_OPENMP_2
18/48 Test #18: DeepCopy_test_OPENMP_2 ............   Passed    0.01 sec
      Start 19: Tuple_test_OPENMP_1
19/48 Test #19: Tuple_test_OPENMP_1 ...............   Passed    0.03 sec
      Start 20: Tuple_test_OPENMP_2
20/48 Test #20: Tuple_test_OPENMP_2 ...............   Passed    0.01 sec
      Start 21: Sort_test_OPENMP_1
21/48 Test #21: Sort_test_OPENMP_1 ................   Passed    0.02 sec
      Start 22: Sort_test_OPENMP_2
22/48 Test #22: Sort_test_OPENMP_2 ................   Passed    0.01 sec
      Start 23: LinkedCellList_test_OPENMP_1
23/48 Test #23: LinkedCellList_test_OPENMP_1 ......   Passed    0.01 sec
      Start 24: LinkedCellList_test_OPENMP_2
24/48 Test #24: LinkedCellList_test_OPENMP_2 ......   Passed    0.01 sec
      Start 25: NeighborList_test_OPENMP_1
25/48 Test #25: NeighborList_test_OPENMP_1 ........   Passed    0.28 sec
      Start 26: NeighborList_test_OPENMP_2
26/48 Test #26: NeighborList_test_OPENMP_2 ........   Passed    0.14 sec
      Start 27: Parallel_test_OPENMP_1
27/48 Test #27: Parallel_test_OPENMP_1 ............   Passed    0.01 sec
      Start 28: Parallel_test_OPENMP_2
28/48 Test #28: Parallel_test_OPENMP_2 ............   Passed    0.01 sec
      Start 29: CommunicationPlan_test_SERIAL_1
29/48 Test #29: CommunicationPlan_test_SERIAL_1 ...   Passed    1.09 sec
      Start 30: Distributor_test_SERIAL_1
30/48 Test #30: Distributor_test_SERIAL_1 .........   Passed    0.72 sec
      Start 31: Halo_test_SERIAL_1
31/48 Test #31: Halo_test_SERIAL_1 ................   Passed    0.71 sec
      Start 32: CommunicationPlan_test_OPENMP_1
32/48 Test #32: CommunicationPlan_test_OPENMP_1 ...   Passed    0.84 sec
      Start 33: Distributor_test_OPENMP_1
33/48 Test #33: Distributor_test_OPENMP_1 .........   Passed    0.81 sec
      Start 34: Halo_test_OPENMP_1
34/48 Test #34: Halo_test_OPENMP_1 ................   Passed    0.71 sec
      Start 35: Core_tutorial_01
35/48 Test #35: Core_tutorial_01 ..................   Passed    0.01 sec
      Start 36: Core_tutorial_02
36/48 Test #36: Core_tutorial_02 ..................   Passed    0.01 sec
      Start 37: Core_tutorial_03
37/48 Test #37: Core_tutorial_03 ..................   Passed    0.01 sec
      Start 38: Core_tutorial_04_unmanaged
38/48 Test #38: Core_tutorial_04_unmanaged ........   Passed    0.02 sec
      Start 39: Core_tutorial_04
39/48 Test #39: Core_tutorial_04 ..................   Passed    0.01 sec
      Start 40: Core_tutorial_05
40/48 Test #40: Core_tutorial_05 ..................   Passed    0.01 sec
      Start 41: Core_tutorial_07
41/48 Test #41: Core_tutorial_07 ..................   Passed    0.01 sec
      Start 42: Core_tutorial_08
42/48 Test #42: Core_tutorial_08 ..................   Passed    0.01 sec
      Start 43: Core_tutorial_09
43/48 Test #43: Core_tutorial_09 ..................   Passed    0.01 sec
      Start 44: Core_tutorial_11
44/48 Test #44: Core_tutorial_11 ..................   Passed    0.67 sec
      Start 45: Core_tutorial_12
45/48 Test #45: Core_tutorial_12 ..................   Passed    0.69 sec
      Start 46: Core_tutorial_05_openmp
46/48 Test #46: Core_tutorial_05_openmp ...........   Passed    0.01 sec
      Start 47: Core_tutorial_10_neighbor
47/48 Test #47: Core_tutorial_10_neighbor .........   Passed    0.01 sec
      Start 48: Core_tutorial_10_simd
48/48 Test #48: Core_tutorial_10_simd .............   Passed    0.01 sec

100% tests passed, 0 tests failed out of 48

Total Test time (real) =   7.60 sec
```

If any tests fail, start by checking your configuration to ensure proper
installation of each back-end implementation. Individual tests my be run with
more detailed output as well to help with checking configuration issues. For
example, if all of the CUDA tests are failing they can be run with more
verbose output for diagnostics as:

```bash
   bash$ ctest -VV -R Cuda
   UpdateCTestConfiguration  from :/home/uy7/build/Cabana/release/DartConfiguration.tcl
   Parse Config file:/home/uy7/build/Cabana/release/DartConfiguration.tcl
   UpdateCTestConfiguration  from :/home/uy7/build/Cabana/release/DartConfiguration.tcl
   Parse Config file:/home/uy7/build/Cabana/release/DartConfiguration.tcl
   Test project /home/uy7/build/Cabana/release
   Constructing a list of tests
   Done constructing a list of tests
   Checking test dependency graph...
   Checking test dependency graph end
   test 10
       Start 10: Core_AoSoA_test_CudaUVM

   10: Test command: /home/uy7/build/Cabana/release/core/unit_test/Core_AoSoA_test_CudaUVM.exe
   10: Test timeout computed to be: 1500
   10: Kokkos::OpenMP::initialize WARNING: OMP_PROC_BIND environment variable not set
   10:   In general, for best performance with OpenMP 4.0 or better set OMP_PROC_BIND=spread and OMP_PLACES=threads
   10:   For best performance with OpenMP 3.1 set OMP_PROC_BIND=true
   10:   For unit testing set OMP_PROC_BIND=false
   10: Running 2 test cases...
   10:
   10: *** No errors detected
   1/3 Test #10: Core_AoSoA_test_CudaUVM ..........   Passed    0.12 sec
   test 11
       Start 11: Core_MemberSlice_test_CudaUVM

   11: Test command: /home/uy7/build/Cabana/release/core/unit_test/Core_MemberSlice_test_CudaUVM.exe
   11: Test timeout computed to be: 1500
   11: Kokkos::OpenMP::initialize WARNING: OMP_PROC_BIND environment variable not set
   11:   In general, for best performance with OpenMP 4.0 or better set OMP_PROC_BIND=spread and OMP_PLACES=threads
   11:   For best performance with OpenMP 3.1 set OMP_PROC_BIND=true
   11:   For unit testing set OMP_PROC_BIND=false
   11: Running 1 test case...
   11:
   11: *** No errors detected
   2/3 Test #11: Core_MemberSlice_test_CudaUVM ....   Passed    0.07 sec
   test 12
       Start 12: Core_Parallel_test_CudaUVM

   12: Test command: /home/uy7/build/Cabana/release/core/unit_test/Core_Parallel_test_CudaUVM.exe
   12: Test timeout computed to be: 1500
   12: Kokkos::OpenMP::initialize WARNING: OMP_PROC_BIND environment variable not set
   12:   In general, for best performance with OpenMP 4.0 or better set OMP_PROC_BIND=spread and OMP_PLACES=threads
   12:   For best performance with OpenMP 3.1 set OMP_PROC_BIND=true
   12:   For unit testing set OMP_PROC_BIND=false
   12: Running 1 test case...
   12:
   12: *** No errors detected
   3/3 Test #12: Core_Parallel_test_CudaUVM .......   Passed    0.11 sec

   The following tests passed:
        Core_AoSoA_test_CudaUVM
        Core_MemberSlice_test_CudaUVM
        Core_Parallel_test_CudaUVM

   100% tests passed, 0 tests failed out of 3

   Label Time Summary:
   Core    =   0.30 sec (3 tests)

   Total Test time (real) =   0.30 sec
```

If test failures still persist please contact the Cabana developers.