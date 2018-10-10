
The following is a guide for configuring, building, and testing Cabana on a variety of computing platforms. Please open an issue should you need assistance or desire clarification. 

## Dependencies

Cabana has a minimal number of dependencies:

|Dependency | Version | Required | Details|
|---------- | ------- |--------  |------- |
|CMake      | 3.9+    | Yes      | Build system
|Kokkos     | 2.7.0   | Yes      | Provides portable on-node parallelism.
|CUDA       | 9.x     | No       | Programming model for NVIDIA GPUs (optional)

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
    export KOKKOS_INSTALL_DIR=`pwd`/build/install  # try make a good guess
    cd ./kokkos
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
    export CABANA_INSTALL_DIR=`pwd`/build/install  # try make a good guess
    cd ./Cabana
    mkdir build
    cd build
    cmake \
     -D CMAKE_BUILD_TYPE="Debug" \
     -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
     -D Cabana_ENABLE_Serial=ON
     -D Cabana_ENABLE_OpenMP=ON \
     -D Cabana_ENABLE_TESTING=ON \
     -D Cabana_ENABLE_EXAMPLES=ON \
     \
     .. ;
    make install
```

To build an optimized version of Cabana change `CMAKE_BUILD_TYPE` from `Debug` to `Release`.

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

Please ensure you replace the correct architecture flags below for your target platform (demonstrating with a P100 with compute capability 6.0 in this case). Also note that we enable CUDA lambda functions - these are required for building Cabana.

To build Kokkos manually: 

```cmake
    # TODO: YOU, THE USER, SHOULD CHANGE THESE TO YOUR DESIRED SETTINGS
    export KOKKOS_INSTALL_DIR=`pwd`/build/install  # try make a good guess
    export KOKKOS_SRC_DIR=./kokkos
    cd ./kokkos
    mkdir build
    cd build
    ../generate_makefile.bash \
      --prefix=$KOKKOS_INSTALL_DIR \
      --with-serial --with-openmp --with-cuda \
      --arch=Pascal60 \
      --with-cuda-options=enable_lambda \
      --compiler=$KOKKOS_SRC_DIR/bin/nvcc_wrapper ;
    make install
    cd ../.. # Go back to top level dir 
```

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
     -D CMAKE_INSTALL_PREFIX=$CABANA_INSTALL_DIR \
     -D CMAKE_CXX_COMPILER=$KOKKOS_SRC_DIR/bin/nvcc_wrapper \
     -D Cabana_ENABLE_TESTING=ON \
     -D Cabana_ENABLE_EXAMPLES=ON \
     -D Cabana_ENABLE_Serial=ON
     -D Cabana_ENABLE_OpenMP=ON \
     -D Cabana_ENABLE_Cuda:BOOL=ON \
     .. ;
    make install
```

To build an optimized version of Cabana change `CMAKE_BUILD_TYPE` from `Debug` to `Release`.

## Spack

A spack package is currently under development, and will be made available in future releases. 

## Notes

This page replaced the old version, which can still be found here:  [Configure, Build, and Test](https://github.com/ECP-copa/Cabana/wiki/Configure,-Build,-and-Test)