## Dependencies

Cabana has a minimal number of dependencies:

|Dependency | Version | Required | Details|
|---------- | ------- |--------  |------- |
|CMake      | 3.9+    | Yes      | Build system
|Kokkos     | 3.4+    | Yes      | Portable on-node parallelism
|GoogleTest | 1.10+   | No       | Unit test framework
|CUDA       | 9+      | No       | Programming model for NVIDIA GPUs
|HIP        | 3.5+    | No       | Programming model for AMD GPUs
|SYCL       | nightly | No       | Programming model for Intel GPUs
|MPI        | GPU Aware if CUDA/HIP/SYCL Enabled | No     | Message Passing Interface
|ArborX     | master  | No       | (Experimental) Performance portable geometric search
|heFFTe     | 2.0.0   | No       | (Experimental) Performance portable fast Fourier transforms
|hypre      | 2.22.0  | No       | Preconditioners and solvers
|ALL        | master  | No       | (Experimental) Load balancing

* Please note that you should compile both Kokkos and Cabana with the same compiler (both family and version), as the Cabana build system inherits compile flags from Kokkos.
