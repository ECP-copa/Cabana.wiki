## Overview
The partitioner defines how the global mesh is decomposed into separate domains per MPI process. They can be computed as uniformly as possible or manually with user-chosen ranks per spatial dimension.

The figure below shows an example partion into 8 MPI ranks:
![Partitioner](./images/partitioner.png)

## Implementation
- [Cajita_Partitioner.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_Partitioner.hpp)
- [Cajita_ManualPartitioner.cpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_ManualPartitioner.cpp)
- [Cajita_UniformDimPartitioner.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_UniformDimPartitioner.hpp)

## Examples
- [Partitioner Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/03_partitioner/partitioner_example.cpp)

## Usage
```C++
    Cajita::DimBlockPartitioner<3> dim_block_partitioner;

    int comm_size;
    MPI_Comm_size( MPI_COMM_WORLD, &comm_size );
    std::array<int, 3> input_ranks_per_dim = { comm_size, 1, 1 };
    Cajita::ManualBlockPartitioner<3> manual_partitioner( input_ranks_per_dim );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series