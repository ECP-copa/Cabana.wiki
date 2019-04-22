
The following is a guide for configuring, building, and testing Cabana on a variety of computing platforms. Please open an issue should you need assistance or desire clarification. 

## Dependencies

Cabana has a minimal number of dependencies:

|Dependency | Version | Required | Details|
|---------- | ------- |--------  |------- |
|CMake      | 3.9+    | Yes      | Build system
|Kokkos     | 2.7.0   | Yes      | Provides portable on-node parallelism.
|CUDA       | 9.x     | No       | Programming model for NVIDIA GPUs (optional)
|MPI        | GPU Aware if CUDA Enabled | No     | Message Passing Interface

* Please note that you should compile both Kokkos and Cabana with the same compiler (both family and version), as the Cabana build system inherits compile flags from Kokkos.

#### Obtaining Kokkos

Many systems will already have Kokkos available. If your system has your desired configuration available you are able to skip this step.

To clone the the latest version of Kokkos into a new directory which we will
refer to as ``./kokkos`` (you may find it useful to add the full path as a variable,  ``$KOKKOS_SRC_DIR``):


```
   git clone https://github.com/kokkos/kokkos.git
```
Most head versions of Kokkos should work, but the current officially support version is *2.7*

### Obtaining Cabana

The first step to obtaining Cabana is cloning the ``master`` branch of the
library into a directory we will refer to as `./cabana` (you may find it useful to add the full path as a variable,  ``$CABANA_SRC_DIR``):

```
   git clone https://github.com/ECP-copa/Cabana.git
```

### CPU Build 

The following shows how to build a simple working version of Cabana that operates on CPU. 

#### Building Kokkos

If you prefer to use an existing install of Kokkos, skip this step and move to [building Cabana](https://github.com/ECP-copa/Cabana/wiki/Build-Instructions/_edit#building-cabana). 

Please note, you can also obtain Kokkos from spack if desired. 

To build Kokkos manually: 

```cmake
    # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED ABSOLUTE PATH
    cd ./kokkos
    export KOKKOS_INSTALL_DIR=`pwd`/build/install  # try make a good guess
    mkdir build
    cd build
    ../generate_makefile.bash \
      --prefix=$KOKKOS_INSTALL_DIR \
      --with-serial --with-openmp ;
    make install
    cd ../.. # Go back to top level dir 
```

See the help for `Kokkos/geneate_makefile.bash` for further optimization flags for your specific architecture.

#### Building Cabana

Cabana can be built with any of the parallel backends that Kokkos was built with (e.g. Serial, OpenMP, Pthread, and CUDA).

```cmake
   # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED PATH
    cd ./Cabana
    export CABANA_INSTALL_DIR=`pwd`/build/install  # try make a good guess
    mkdir build
    cd build
    cmake \
     -D CMAKE_BUILD_TYPE="Debug" \
     -D CMAKE_PREFIX_PATH=$KOKKOS_INSTALL_DIR \
     -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
     -D Cabana_ENABLE_Serial=ON \
     -D Cabana_ENABLE_OpenMP=ON \
     -D Cabana_ENABLE_TESTING=ON \
     -D Cabana_ENABLE_EXAMPLES=ON \
     .. ;
    make install
```

To build an optimized version of Cabana change `CMAKE_BUILD_TYPE` from `Debug` to `Release`.

#### Specifying Additional Compiler Options

If you want to set additional compiler options (such as asking the compiler to do platform specific optimizations, or have it return optimization reports), as with normal `cmake` applications, you can use the variable `CMAKE_CXX_FLAGS`. An example of this may looks like adding:

```
   -D CMAKE_CXX_FLAGS="-march=native" 
```

To the above

### GPU Build

The following shows how to build a simple working version of Cabana that operates on *GPU*. This is more complex, and you may choose to initially work with CPU only. 

#### Building Kokkos (GPU)

If you prefer to use an existing install of Kokkos, please do so but ensure it has GPU support enabled.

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
    Maximum Texture Dimension Size (x,y,z)         1D=(65536), 2D=(65536, 65536), 3D=(4096, 4096, 4096)
    Maximum Layered 1D Texture Size, (num) layers  1D=(16384), 2048 layers
    Maximum Layered 2D Texture Size, (num) layers  2D=(16384, 16384), 2048 layers
    Total amount of constant memory:               65536 bytes
    Total amount of shared memory per block:       49152 bytes
    Total number of registers available per block: 65536
    Warp size:                                     32
    Maximum number of threads per multiprocessor:  2048
    Maximum number of threads per block:           1024
    Max dimension size of a thread block (x,y,z): (1024, 1024, 64)
    Max dimension size of a grid size    (x,y,z): (2147483647, 65535, 65535)
    Maximum memory pitch:                          2147483647 bytes
    Texture alignment:                             512 bytes
    Concurrent copy and kernel execution:          Yes with 1 copy engine(s)
    Run time limit on kernels:                     Yes
    Integrated GPU sharing Host Memory:            No
    Support host page-locked memory mapping:       Yes
    Alignment requirement for Surfaces:            Yes
    Device has ECC support:                        Disabled
    Device supports Unified Addressing (UVA):      Yes
    Supports Cooperative Kernel Launch:            No
    Supports MultiDevice Co-op Kernel Launch:      No
    Device PCI Domain ID / Bus ID / location ID:   0 / 1 / 0
    Compute Mode:
       < Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >

  deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 9.1, CUDA Runtime Version = 9.0, NumDevs = 1
  Result = PASS
```
The output we are looking for is ``CUDA Capability Major/Minor version number``
which for this card is version `3.0`. We have used the `Kepler30` option in the example Kokkos configuration below to reflect this.

To build Kokkos manually: 

```cmake
    # TODO: YOU, THE USER, SHOULD CHANGE THESE TO YOUR DESIRED SETTINGS
    export KOKKOS_SRC_DIR=`pwd`/kokkos
    export KOKKOS_INSTALL_DIR=$KOKKOS_SRC_DIR/build/install  # try make a good guess
    cd ./kokkos
    mkdir build
    cd build
    ../generate_makefile.bash \
      --prefix=$KOKKOS_INSTALL_DIR \
      --with-serial --with-openmp --with-cuda \
      --arch=Kepler30 \
      --with-cuda-options=enable_lambda \
      --compiler=$KOKKOS_SRC_DIR/bin/nvcc_wrapper ;
    make install
    cd ../.. # Go back to top level dir 
```

There are a couple of key features to this configuration:

* ``generate_makefile.bash`` is the mechanism by which the Kokkos makefiles are
  generated and the options are passed into this script.
* We have set ``KOKKOS_INSTALL_DIR`` as the location for the installation of
  Kokkos
* Because we are doing a CUDA-enabled build we are using ``nvcc_wrapper`` to
  compile Kokkos. If you are not using CUDA you can simply use your host C++
  compiler in this case.
* We have specified the NVIDIA GPU compute capability as an extra compiler
  flag.
* We use lambda functions with Kokkos within Cabana for CUDA builds so we enable that option as well.

Extra Kokkos options may always be added or options removed from this
configuration depending on the architecture for which Kokkos and Cabana are
being configured.

#### Building Cabana (GPU)

Note that we also use the `nvcc_wrapper` to compile Cabana

```cmake
   # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED PATH
    export CABANA_INSTALL_DIR=`pwd`/build/install  # try make a good guess
    cd ./Cabana
    mkdir build
    cd build
    cmake \
     -D CMAKE_BUILD_TYPE="Debug" \
     -D CMAKE_PREFIX_PATH=$KOKKOS_INSTALL_DIR \
     -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
     -D CMAKE_CXX_COMPILER=$KOKKOS_SRC_DIR/bin/nvcc_wrapper \
     -D Cabana_ENABLE_TESTING=ON \
     -D Cabana_ENABLE_EXAMPLES=ON \
     -D Cabana_ENABLE_Serial=ON \
     -D Cabana_ENABLE_OpenMP=ON \
     -D Cabana_ENABLE_Cuda:BOOL=ON \
     .. ;
    make install
```

To build an optimized version of Cabana change `CMAKE_BUILD_TYPE` from `Debug` to `Release`.

### Building Cabana with MPI

If MPI is in your system paths, add `-D Cabana_ENABLE_MPI=ON` to your Cabana configuration to enable to MPI components of Cabana. This will automatically add and link the primary MPI in your system. CMake can be used to specify alternative MPI settings. If you have built Cabana with CUDA support, you must also have a GPU-aware MPI implementation as Cabana directly uses this capability for efficient communication. See your MPI implementation for details on how to enable this. If GPU support is not enabled in Cabana then a GPU-aware MPI implementation is not needed.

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
   Test project build/Cabana/release
         Start  1: Core_Version_test
    1/12 Test  #1: Core_Version_test ................   Passed    0.10 sec
         Start  2: Core_Index_test
    2/12 Test  #2: Core_Index_test ..................   Passed    0.06 sec
         Start  3: Core_SoA_test
    3/12 Test  #3: Core_SoA_test ....................   Passed    0.05 sec
         Start  4: Core_AoSoA_test_Serial
    4/12 Test  #4: Core_AoSoA_test_Serial ...........   Passed    0.07 sec
         Start  5: Core_MemberSlice_test_Serial
    5/12 Test  #5: Core_MemberSlice_test_Serial .....   Passed    0.07 sec
         Start  6: Core_Parallel_test_Serial
    6/12 Test  #6: Core_Parallel_test_Serial ........   Passed    0.11 sec
         Start  7: Core_AoSoA_test_OpenMP
    7/12 Test  #7: Core_AoSoA_test_OpenMP ...........   Passed    0.08 sec
         Start  8: Core_MemberSlice_test_OpenMP
    8/12 Test  #8: Core_MemberSlice_test_OpenMP .....   Passed    0.06 sec
         Start  9: Core_Parallel_test_OpenMP
    9/12 Test  #9: Core_Parallel_test_OpenMP ........   Passed    0.10 sec
         Start 10: Core_AoSoA_test_CudaUVM
   10/12 Test #10: Core_AoSoA_test_CudaUVM ..........   Passed    0.08 sec
         Start 11: Core_MemberSlice_test_CudaUVM
   11/12 Test #11: Core_MemberSlice_test_CudaUVM ....   Passed    0.06 sec
         Start 12: Core_Parallel_test_CudaUVM
   12/12 Test #12: Core_Parallel_test_CudaUVM .......   Passed    0.11 sec

   100% tests passed, 0 tests failed out of 12

   Label Time Summary:
   Core    =   0.96 sec (12 tests)

   Total Test time (real) =   0.97 sec
```

If any tests fail, start by checking your configuration to ensure proper
installation of each back-end implementation. Individual tests my be run with
more detailed output is well to help with checking configuration issues. For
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