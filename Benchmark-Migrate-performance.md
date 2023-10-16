The plots below show performance of particle (migrate) communication on the ORNL Frontier supercomputer. Both CPU and GPU performance are compared as a function of total particle count (with 8 MPI ranks). These are the only core library benchmarks intended to run with multiple MPI ranks.

“create” refers to construction of the “Distributor” object (building the communication steering vectors) and “migrate” refers to executing the communication (sending particles to new ranks). Each point represents a single hardware and fraction of particles communicated.


## Frontier
### Device-Device (migrate)
<img src="./images/CommPerformance_device_device_create_migrate.png" width="1400">

### Device-Host (migrate)
<img src="./images/CommPerformance_device_host_create_migrate.png" width="1400">

### Host-Host (migrate)
<img src="./images/CommPerformance_host_host_create_migrate.png" width="1400">

## Implementation
Default parameters with the commandline "large" setting were used for these results.

 - [Communication benchmark](https://github.com/ECP-copa/Cabana/tree/master/benchmark/core/Cabana_CommPerformance.cpp)
