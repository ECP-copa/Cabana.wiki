
The following is a guide for configuring, building, and testing Cabana on a variety of computing platforms.

## Dependencies

Cabana has a minimal number of dependencies:

|Dependency | Version | Required | Details|
|---------- | ------- |--------  |------- |
|CMake      | 3.1     | Yes      | Build system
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

```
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

#### Building Cabana

```
   # TODO: YOU, THE USER, SHOULD CHANGE THIS TO YOUR DESIRED PATH
    export CABANA_INSTALL_DIR=`pwd`/build/install  # try make a good guess
    cd ./Cabana
    mkdir build
    cd build
   cmake \
     -D CMAKE_BUILD_TYPE="Debug" \
     -D CMAKE_INSTALL_PREFIX=$KOKKOS_INSTALL_DIR \
     -D Cabana_ENABLE_TESTS:BOOL=ON \
     -D Cabana_ENABLE_EXAMPLES:BOOL=ON \
     \
     .. ;
    make install
```

#### GPU Build (WIP)

## Spack

A spack package is currently under development, and will be made available in future releases. 