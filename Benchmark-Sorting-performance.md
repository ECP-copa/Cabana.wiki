The plots below show performance of sorting (top) and binning (bottom) of particle `AoSoA` data on the ORNL Frontier supercomputer. Both CPU and GPU performance are compared as a function of total particle count (with a single MPI rank).

## Frontier
### Sorting
<img src="./images/BinSortPerformance_output_n_1_sort.png" width="1400">

### Binning
<img src="./images/BinSortPerformance_output_n_1_bin.png" width="1400">

## Implementation
Default parameters with the commandline "large" setting were used for these results.

 - [Sorting benchmark](https://github.com/ECP-copa/Cabana/tree/master/benchmark/core/Cabana_BinSortPerformance.cpp)
