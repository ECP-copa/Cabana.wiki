# Overview

The Cabana `Slice` is designed to represent single data members within an `AoSoA` as if they were a single multidimensional array. In most applications we will want to execute parallel kernels that operate on slices using the given hardware on a compute node (e.g. multicore CPUs, GPUs, or other accelerators). To realize the full benefit of using an `AoSoA` data structure in an application, different types of parallel loops will need to be deployed for different types of kernels. We identify two primary kernel types in an application:

1. Kernels that allow for sequential data access and therefore readily vector/coalesce using 2D indexing.
2. Kernels that do not easily vector/coalesce and therefore will possibly benefit from the maximum parallelism afforded by 1D indexing. 

Cabana handles both of these types of kernels by providing 1D and 2D indexing into the `Slice` data structure along with a new parallel for loop paradigm specifically for 2D indexing. Our concept builds directly on, and is complementary to, the Kokkos `parallel_for` concept (see the Kokkos [wiki](https://github.com/kokkos/kokkos/wiki/ParallelDispatch) for more details). In the examples below we will demonstrate using the Cabana `Slice` in parallel for loops with kernels of both types. Note that in the examples below we directly use existing Kokkos infrastructure (e.g. `KOKKOS_LAMBDA`) as a means of easily implementing the computational kernels. 

# Vectorized/Coalesced Kernels

If we have a kernel we know that will easily vectorize/coalesce then we want to use 2D indexing to access `Slice` data. On a CPU, this 2D indexing can be used to write a vector-length inner loop that will vectorize due to stride-1 access over the slice data while on a GPU a 2D thread layout is generated to promote coalescing.

Consider the following data structure:
```cpp
using DataTypes = Cabana::MemberTypes<double,double>;
using MemorySpace = Kokkos::HostSpace
const int VectorLength = 8;
const int num_tuple = 100;
Cabana::AoSoA<DataTypes,MemorySpace,VectorLength> aosoa( num_tuple );
auto slice_0 = aosoa.slice<0>();
auto slice_1 = aosoa.slice<1>();
```
Next we will write a simple kernel known to vectorize:
``

# Kernels that do not Vectorize/Coalesce