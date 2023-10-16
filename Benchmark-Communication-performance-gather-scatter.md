The plots below show performance of particle (gather and scatter) communication on the ORNL Frontier supercomputer. Both CPU and GPU performance are compared as a function of total particle count (with 8 MPI ranks). These are the only core library benchmarks intended to run with multiple MPI ranks.

“create” refers to construction of the “Halo” object (building the communication steering vectors) and “gather" and "scatter” refer to executing the communication (copying particles to new ranks and updating particles copied to new ranks, respectively). Each point represents a single hardware and fraction of particles communicated.


## Frontier 
### Device-Device (gather/scatter)
<img src="./images/CommPerformance_device_device_create_gather.png" width="1400">
<img src="./images/CommPerformance_device_device_create_scatter.png" width="1400">

### Device-Host (gather/scatter)
<img src="./images/CommPerformance_device_host_create_gather.png" width="1400">
<img src="./images/CommPerformance_device_host_create_scatter.png" width="1400">

### Host-Host (gather/scatter)
<img src="./images/CommPerformance_host_host_create_gather.png" width="1400">
<img src="./images/CommPerformance_host_host_create_scatter.png" width="1400">

## Implementation
Default parameters with the commandline "large" setting were used for these results.

 - [Communication benchmark](https://github.com/ECP-copa/Cabana/tree/master/benchmark/core/Cabana_CommPerformance.cpp)
