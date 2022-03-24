NOTE: The data on these pages is provisional and but attempts to stay up to date with latest release of the library. Please open an issue if something is misleading or could be better clarified.

The Cabana programming guide covers core concepts and directed examples of using the library API.

[Kokkos similarities and differences](https://github.com/ECP-copa/Cabana/wiki/Kokkos-Comparison)

## Core Package

1. [Introduction](https://github.com/ECP-copa/Cabana/wiki/Introduction)
* Particle data structures:
2. [Tuple](https://github.com/ECP-copa/Cabana/wiki/Tuple)
3. [SoA](https://github.com/ECP-copa/Cabana/wiki/SoA)
4. [AoSoA](https://github.com/ECP-copa/Cabana/wiki/AoSoA)
5. [Slice](https://github.com/ECP-copa/Cabana/wiki/Slice)
* Particle algorithms:
6. [Deep Copy](https://github.com/ECP-copa/Cabana/wiki/Deep-Copy)
7. [Sorting and Binning](https://github.com/ECP-copa/Cabana/wiki/Sorting-and-Binning)
8. [Linked Cell List](https://github.com/ECP-copa/Cabana/wiki/Linked-Cell-List)
9. [Verlet neighbor lists](https://github.com/ECP-copa/Cabana/wiki/Neighbor-Lists#verletlist)
9. [Tree-based neighbor lists (Experimental)](https://github.com/ECP-copa/Cabana/wiki/Neighbor-Lists#arborx-tree-list-experimental) through optional [ArborX](https://github.com/ECP-copa/Cabana/wiki/Optional-Build#arborx) library
10. [Parallel Loops](https://github.com/ECP-copa/Cabana/wiki/Parallel-Loops)
* [Particle MPI Communication](https://github.com/ECP-copa/Cabana/wiki/MPI-Communication):
11. [Migration](https://github.com/ECP-copa/Cabana/wiki/Migration)
12. [Halo Exchange](https://github.com/ECP-copa/Cabana/wiki/Halo-Exchange)

Note: these are likely best understood in this order.

## Particle-grid (Cajita)

The Cajita library for computations on logically rectilinear grids has been added to Cabana for particle-grid capabilities and will continue to be integrated.

* Uniform grid data structures
1. [Types](https://github.com/ECP-copa/Cabana/wiki/Cajita_Types)
2. [Global Mesh](https://github.com/ECP-copa/Cabana/wiki/Cajita_MeshGrid)
3. [Partitioners](https://github.com/ECP-copa/Cabana/wiki/Cajita-Partitioners)
4. Global Grid
5. [Index Space](https://github.com/ECP-copa/Cabana/wiki/Cajita-IndexSpace)
6. Local Grid
7. Local Mesh
8. [Array and Array Layout](https://github.com/ECP-copa/Cabana/wiki/Cajita_Array)

* Grid algorithms
9. Grid Parallel
10. [FFT (Experimental)](https://github.com/ECP-copa/Cabana/wiki/Cajita-FFT) through optional [heFFTe](https://github.com/ECP-copa/Cabana/wiki/Optional-Build#heffte) library
11. Structured solvers
11. Structured solvers through optional [HYPRE](https://github.com/ECP-copa/Cabana/wiki/Optional-Build#hypre) library

* Grid MPI communication
12. [Halo](https://github.com/ECP-copa/Cabana/wiki/Cajita-Halo)
13. [Load balancing through optional ALL library](https://github.com/ECP-copa/Cabana/wiki/Cajita-Loadbalancer)

* Particle-grid algorithms
14. [Splines](https://github.com/ECP-copa/Cabana/wiki/Cajita_Spline)
15. [Interpolation](https://github.com/ECP-copa/Cabana/wiki/Cajita-Interpolation)

* Sparse Grid (in progress)
1. [Sparse Index Space](https://github.com/ECP-copa/Cabana/wiki/Cajita_Sparse_IndexSpace)
2. [Sparse Partitioner](https://github.com/ECP-copa/Cabana/wiki/Cajita_Sparse_Partitioner)
