This page aims to capture some of the thinking and design decisions behind the Cabana implementation

## AoSoA

## Buffered Parallel For

### Problem:

Some codes want to simulate more particles than can concurrently fit in device memory. 

### Solution:

Offer a transparent interface to users that can take objects stored in host memory, and ship it to/from the device in a buffer (chunked) fashion. 

### Design Details:

The design pattern can look a lot like a Kokkos [ScatterView](https://github.com/kokkos/kokkos/blob/master/containers/src/Kokkos_ScatterView.hpp), where a call to `access()` can ensure the lambda body sees the right "buffer"

Slices *may* have to be captured inside the loop (usually this is done outside the loop, to avoid incurring the cost every loop iteration) to ensure they point to the right underlying buffer

When moving data to the device, we are given a chance to also apply additional operations (such as a data transpose). For an efficient implementation, it is key that we utilize this. Most notably this will include:

1. Only transporting the data slices which are required, thus minimizing data transfer. Practically this means a user will have to explicitly express a read/write mask as part of the loop input
2. Optionally transposing the data such that it is as device-friendly as possible.


