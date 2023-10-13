The plots below show performance of sorting (top) and binning (bottom) of particles on the ORNL Frontier supercomputer. Both CPU and GPU performance are compared as a function of total particle count (with a single MPI rank).

`Create` refers to building the permutation vector (construction of the binning object), while `sort` refers to actually sorting (or binning) the particles. Each line represents a single hardware and binning density (where sort uses a bin size of ones), as well as sorting a single property (slice) or all particle properties (AoSoA).

## Frontier
### Sorting
<img src="./images/BinSortPerformance_output_n_1_sort.png" width="1400">

### Binning
<img src="./images/BinSortPerformance_output_n_1_bin.png" width="1400">

## Implementation
Default parameters with the commandline "large" setting were used for these results.

 - [Sorting benchmark](https://github.com/ECP-copa/Cabana/tree/master/benchmark/core/Cabana_BinSortPerformance.cpp)
