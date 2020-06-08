(under construction)

## Overview
*Cajita* is a performance-portable library for grid-based simulations, and can be generalized to particle-grid based applications when combined with *Cabana*. Before allocating grid fields for computation, one needs to specify the grid to work on. 

In general, there is a unique logical grid which would be divided into several partitions to save in different memory spaces. We use ***Global Mesh*** to specify the part of logical uniform rectilinear meshes one is going to work on. Once there is a logically identical mesh, one would like to decide how to divide and assign grids to different partitions. According to these information, we establish the ***Global Grid***. After that, one needs to know how to index each grid locally on each partition, i.e. to set up the ***Local Grid***. And there are also some operations (e.g., reduce and broadcast) needed for the halo grids to ensure the data correctness.

Here we list these grid-realted concepts in a more detailed way.
### Concepts
- Global Mesh: 
    - Global mesh is a partial specialization of the uniform mesh. 
    - Uniform meshes are rectilinear meshes where every cell in the mesh is identical.
    - Each cell is described by its width in every dimension.
- Global Grid
    - Global grid holds the information for both the logical uniform mesh and the global information of how the cells are going to be arranged on to each partition.
- Local Grid
    - Specify the grid index space and provide data access interfaces on each partition.

### Header Files
[Cajita_GlobalMesh.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_GlobalMesh.hpp)

[Cajita_GlobalGrid.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_GlobalGrid.hpp)

[Cajita_LocalGrid.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_LocalGrid.hpp)

## Code Example
The general ideas fro creating a grid andthe grid storage are:

1. Create a ***Global Mesh*** to represent the logically identical global rectilinear mesh
2. Create a ***Global Grid*** and analyze the partition/rank information
3. Create ***Local Grid*** to handle grid index related information
4. Create Array for grid data storage.

Following the ideas mentioned before, let's first look at an example to create a grid and grid storage. (See [Array and Array Layout](https://github.com/ECP-copa/Cabana/wiki/Cajita_Array) for more details about the array related interfaces.)
```c++
// Create the global mesh from mesh corner and cell number
auto global_mesh = Cajita::createUniformGlobalMesh(
        global_low_corner, global_high_corner, num_cell );
// Build the global grid from partition info
auto global_grid = Cajita::createGlobalGrid(
        comm, global_mesh, periodic, partitioner );
// Build the local grid
int halo_width = std::max( minimum_halo_cell_width, halo_cell_width );
auto local_grid = Cajita::createLocalGrid( global_grid, halo_width );
// create array layout
auto node_scalar_layout =
        Cajita::createArrayLayout( local_grid, 1, Cajita::Node() );
auto node_vector_layout =
        Cajita::createArrayLayout( local_grid, 3, Cajita::Node() );
// acllocate for grid storage
mass = Cajita::createArray<double,MemorySpace>( "mass", node_scalar_layout );
momentum = Cajita::createArray<double,MemorySpace>( "momentum", node_vector_layout );
```


## Interfaces

### GlobalMesh
```c++
template <class MeshType>
class GlobalMesh;
```
1. Possible MeshType 
    1. `UnifromMesh<Scalar>`
        - Uniform mesh has a fix cell size in each dimension
        - The cell size in each dimension can be different
    2. `NonUnifromMesh<Scalar>`;
        - Non-uniform mesh can have different cell size in each dimension
        - For each dimension, user needs to provide an edge array to specify the cell sizes along this dimension
    * `Scalar` represents the data type stored on this grid, `float` and `double` are supported.
2. Supported interfaces (given a specified dimension and get the global mesh related information):
    - Get gloabl low corner of the mesh
    ```c++
        Scalar lowCorner( const int dim ) const 
    ```
    - Get gloabl high corner of the mesh
    ```c++
        Scalar highCorner( const int dim ) const
    ```
    - Get the extent of a given dimension
    ```c++
        Scalar extent( const int dim ) const
    ```
    - Get global number of cells
    ```c++
        int globalNumCell( const int dim ) const
    ```
    - Uniform Grid: get the cell size in the given dimension
    ```c++
        Scalar cellSize( const int dim ) const
    ```
    - Non-Unifrom Grid: get the edge size array in the given dimension
    ```c++
        const std::vector<Scalar> &nonUniformEdge( const int dim ) const
    ```

### GlobalMesh Creation
#### Unifrom Mesh
- To create a uniform global mesh, one need to provide the following information:
    - The position of the global mesh represented by:
        - The lower corner of the global mesh
        - The higher corner of the global mesh
    - The cell size of the global mesh 
        - Each dimension can have different cell size
- We provide 3 creation interfaces with the above information provided by user.

1. Establish a global mesh with the same cell size in each dimension
```c++
    template <class Scalar>
    std::shared_ptr<GlobalMesh<UniformMesh<Scalar>>>
    createUniformGlobalMesh(const std::array<Scalar, 3> &global_low_corner,
                            const std::array<Scalar, 3> &global_high_corner,
                            const Scalar cell_size)
```
2. Establish a global mesh with the different cell size in each dimension, with a given 3D vector to represent the cell size.
```c++
    template <class Scalar>
    std::shared_ptr<GlobalMesh<UniformMesh<Scalar>>>
    createUniformGlobalMesh(const std::array<Scalar, 3> &global_low_corner,
                            const std::array<Scalar, 3> &global_high_corner,
                            const std::array<Scalar, 3> &cell_size)
```
3. Establish a global mesh with the different cell size in each dimension, with a given 3D vector to represent the cell number in each dimension.
```c++
    template <class Scalar>
    std::shared_ptr<GlobalMesh<UniformMesh<Scalar>>>
    createUniformGlobalMesh(const std::array<Scalar, 3> &global_low_corner,
                            const std::array<Scalar, 3> &global_high_corner,
                            const std::array<int, 3> &global_num_cell)
```

#### Non-unifrom Mesh
- To create a non-uniform global mesh, one need to provide the following information:
    - The cell structure in each dimension of the global mesh represented by:
        - The positions of the node points in each dimension
```c++
    template <class Scalar>
    std::shared_ptr<GlobalMesh<NonUniformMesh<Scalar>>>
    createNonUniformGlobalMesh(const std::vector<Scalar> &i_edges,
                               const std::vector<Scalar> &j_edges,
                               const std::vector<Scalar> &k_edges)
```


### GlobalGrid
```c++
template <class MeshType>
class GlobalGrid;
```
### GlobalGrid Creation

### LocalGrid

### LocalGrid Creation

