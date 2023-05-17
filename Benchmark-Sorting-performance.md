The plot below shows performance of sorting and binning of particle `AoSoA` data on the ORNL Summit supercomputer. Both CPU and GPU performance are compared as a function of total particle count (with a single MPI rank).

Creation building the permutation vector, while permuting refers to actually sorting (or binning) the particles. Each line represents a single hardware and binning density (if binning).

![Sorting/binning performance](./images/benchmark_sort.png)

## Implementation
Default parameters with the commandline "large" setting were used for these results.

 - [Sorting benchmark](https://github.com/ECP-copa/Cabana/tree/master/benchmark/core/Cabana_BinSortPerformance.cpp)
