The plot below shows performance of the `VerletList` on ORNL's Frontier supercomputer. Both CPU and GPU performance are compared as a function of total particle count (with a single MPI rank).

Creation refers to construction of the `VerletList` object, searching for neighbors. Iteration refers to looping over all particle neighbors (in an extremely simple summation kernel). Each line represents a single hardware and neighbor cutoff distance (where the larger cutoffs result in more total work and more time).

## Frontier
<img src="./images/benchmark_verlet_frontier.png" width="1400">

## Implementation
Default parameters with the commandline "large" setting were used for these results.

 - [Neighbor benchmark](https://github.com/ECP-copa/Cabana/tree/master/benchmark/core/Cabana_NeighborVerletPerformance.cpp)
