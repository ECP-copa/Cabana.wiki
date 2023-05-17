The plots below show performance of particle communication on the ORNL Summit supercomputer. Both CPU and GPU performance are compared as a function of total particle count (with a single MPI rank). These are the only core library benchmarks intended to run with multiple MPI ranks.

Creation refers to construction of the `Distributor` and `Halo` object (building the communication steering vectors) and `migrate`/`gather` refers to executing the communication (sending particles to a new unique destination and copying ghosted particles on neighboring ranks, respectively). Each point represents a single hardware and fraction of particles communicated. CPU results are shifted on the x-axis artificially to better distinguish hardware results.

![Migrate performance](./images/benchmark_migrate.png)
![Gather performance](./images/benchmark_gather.png)

## Implementation
Default parameters with the commandline "large" setting were used for these results.

 - [Communication benchmark](https://github.com/ECP-copa/Cabana/tree/master/benchmark/core/Cabana_CommPerformance.cpp)
