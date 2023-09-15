NOTE: The information on these pages attempts to stay up to date with latest release of the library. Please open an issue if something is misleading or could be improved.

The Cabana programming guide covers core concepts and directed examples of using the library API. Cabana is built on Kokkos - understanding of Kokkos concepts and syntax is a necessary prerequisite ([Kokkos wiki](https://kokkos.github.io/kokkos-core-wiki/)). Other optional libraries are used for specific purposes within Cabana as shown in the figure below, each with a separate tutorial example.
![Cabana software stack](./images/stack.png)

Some relevant similarities and differences between Cabana and Kokkos are noted [here](https://github.com/ECP-copa/Cabana/wiki/Kokkos-Comparison).

## Core Package

* [Introduction](https://github.com/ECP-copa/Cabana/wiki/Core-Introduction)

* Particle data structures:
  * [Tuple](https://github.com/ECP-copa/Cabana/wiki/Core-Tuple)
  * [SoA](https://github.com/ECP-copa/Cabana/wiki/Core-SoA)
  * [AoSoA](https://github.com/ECP-copa/Cabana/wiki/Core-AoSoA)
  * [Slice](https://github.com/ECP-copa/Cabana/wiki/Core-Slice)
  * [ParticleList](https://github.com/ECP-copa/Cabana/wiki/Core-ParticleList)

* Particle algorithms:
  * [Deep Copy](https://github.com/ECP-copa/Cabana/wiki/Core-Deep-Copy)
  * [Sorting and Binning](https://github.com/ECP-copa/Cabana/wiki/Core-Sorting-and-Binning)
  * [Linked Cell List](https://github.com/ECP-copa/Cabana/wiki/Core-Linked-Cell-List)
  * [Verlet neighbor lists](https://github.com/ECP-copa/Cabana/wiki/Core-Neighbor-Lists#verletlist)
  * [Tree-based neighbor lists (Experimental)](https://github.com/ECP-copa/Cabana/wiki/Core-Neighbor-Lists#arborx-tree-list-experimental) through optional [ArborX](https://github.com/ECP-copa/Cabana/wiki/Build-Optional#arborx) library
  * [Parallel Loops](https://github.com/ECP-copa/Cabana/wiki/Core-Parallel-Loops)

* [Particle MPI Communication](https://github.com/ECP-copa/Cabana/wiki/Core-MPI-Communication):
  * [Migration](https://github.com/ECP-copa/Cabana/wiki/Core-Migration)
  * [Halo Exchange](https://github.com/ECP-copa/Cabana/wiki/Core-Halo-Exchange)

* [Particle I/O](https://github.com/ECP-copa/Cabana/wiki/Core-IO)

Note: these are likely best understood in this order.

## Grid

Optional grid and particle-grid infrastructure is also included in Cabana. 

Originally a separate library called Cajita, the Cabana::Grid subpackage provides logically rectilinear grids, algorithms and parallel iteration over those grids, and particle-grid algorithms.

* Uniform grid data structures
  * [Types](https://github.com/ECP-copa/Cabana/wiki/Grid-Types)
  * [Global Mesh](https://github.com/ECP-copa/Cabana/wiki/Grid-Global-Mesh)
  * [Partitioners](https://github.com/ECP-copa/Cabana/wiki/Grid-Partitioners)
  * [Global Grid](https://github.com/ECP-copa/Cabana/wiki/Grid-Global-Grid)
  * [Index Space](https://github.com/ECP-copa/Cabana/wiki/Grid-IndexSpace)
  * [Local Grid](https://github.com/ECP-copa/Cabana/wiki/Grid-Local-Grid)
  * [Local Mesh](https://github.com/ECP-copa/Cabana/wiki/Grid-Local-Mesh)
  * [Array](https://github.com/ECP-copa/Cabana/wiki/Grid-Array)

* Grid algorithms
  * [Grid Parallel](https://github.com/ECP-copa/Cabana/wiki/Grid-Grid-Parallel)
  * [FFT (Experimental)](https://github.com/ECP-copa/Cabana/wiki/Grid-FFT) through optional [heFFTe](https://github.com/ECP-copa/Cabana/wiki/Build-Optional#heffte) library
  * [Structured solvers](https://github.com/ECP-copa/Cabana/wiki/Grid-Structured-Solvers)
  * [Structured solvers](https://github.com/ECP-copa/Cabana/wiki/Grid-HYPRE) through optional [HYPRE](https://github.com/ECP-copa/Cabana/wiki/Build-Optional#hypre) library

* Grid MPI communication
  * [Halo](https://github.com/ECP-copa/Cabana/wiki/Grid-Halo)
  * [Load balancing (Experimental)](https://github.com/ECP-copa/Cabana/wiki/Grid-Loadbalancer) through optional [ALL](https://github.com/ECP-copa/Cabana/wiki/Build-Optional#all) library

* Particle-grid algorithms
  * [Splines](https://github.com/ECP-copa/Cabana/wiki/Grid-Spline)
  * [Interpolation](https://github.com/ECP-copa/Cabana/wiki/Grid-Interpolation)

* [Grid I/O](https://github.com/ECP-copa/Cabana/wiki/Grid-IO)

* Sparse Grid (in progress)
  * [Sparse Index Space](https://github.com/ECP-copa/Cabana/wiki/Grid-SparseIndexSpace)
  * [Sparse Partitioner](https://github.com/ECP-copa/Cabana/wiki/Grid-SparsePartitioner)
