## Overview
An `Array` holds an array of a grid field with a specified `ArrayLayout` in a contiguous memory domain. One can use `CreateArray` to create a grid field array with the given array layout, and the array data is allocated by the `Kokkos::View` over the ghosted index space of the array layout. There are also interfaces for array related static type checkers implemented.

## Implementation

Header File: [Cajita_Array.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_Array.hpp)

Usage: Access and use data on a logical grid.

## Code Example
Before going into details, let's look at an example. For more details about the supported interfaces, please refer to [Interfaces](https://github.com/ECP-copa/Cabana/wiki/Cajita_Array/#Interfaces).

Suppose you are going to allocate *two grid fields* on *a uniform grid mesh*. These two fields 
are:

1. A 3-dimensional velocity field on grid nodes.
2. A density (scalar) field on grid centers.

What you should do with *Cajita* is:

1. Create a local grid on which the grid-related quantities are located (more details about mesh and grids see [Mesh and Grid](https://github.com/ECP-copa/Cabana/wiki/Cajita_MeshGrid.md)).
2. Generate array layout with required degree-of-freedom (i.e. in our case, 3 for the vector field, 1 for the scalar field).
3. Create arrays to store your grid field data (i.e. in our case, a velocity field on grid nodes, and a density field on cell centers).
4. Get views and do operations on your grid fields!

Here shows the corresponding code. 
```c++
using value_type = double;
using MemorySpace = Kokkos::HostSpace;
// create local grid on which the grid-related quantities are located
std::shared_ptr<Cajita::LocalGrid<Cajita::UniformMesh<value_type>>> local_grid;
auto global_grid = Cajita::createGlobalGrid(...); //< pass, details later
auto local_grid = Gajita::createLocalGrid(global_grid, halo_width);
// generate array layout, DOF:vector-3, scalar-1
auto layout_node_vector =
  Cajita::createArrayLayout( _mesh->localGrid(), 3, Cajita::Node() );
auto layout_cell_scalar =
  Cajita::createArrayLayout( _mesh->localGrid(), 1, Cajita::Cell() );
// create arrays, eg: velocity on grid nodes
using array_OnNode = Cajita::Array<value_type,
                                   Cajita::Node,
                                   Cajita::UniformMesh<value_type>,
                                   MemorySpace>;
array_OnNode velocities;
velocities = Cajita::createArray<value_type, MemorySpace>("velocity", layout_node_vector);
// create arrays, eg: density on cell center
using array_OnCell = Cajita::Array<value_type,
                                   Cajita::Node,
                                   Cajita::UniformMesh<value_type>,
                                   MemorySpace>;
array_OnCell densities;
densities = Cajita::createArray<value_type, MemorySpace>("density", layout_cell_scalar);
// get views of the array
auto n_v = velocities -> view();
auto c_d = densities -> view();
// ... further operations
```

## Interfaces
### Array
```c++
template <class Scalar, class EntityType, class MeshType, class... Params>
class Array 
```
- Constructors
    1. With a given layout: 
        - create an array with the given layout
        - the grid data are allocated by `createView` implemented in Cajita, which is a wrapper of `Kokkos::view`.
    ```c++
        Array(const std::string &label,
              const std::shared_ptr<array_layout> &layout)
    ```
    2. With a given layout and a view: 
        - create an array with the given layout and view
        - the given view should match the array index space of the given layour in size
    ```c++
        Array(const std::shared_ptr<array_layout> &layout,
              const view_type &view)
    ```
- Template Parameters
    - `Scalar`: The data value type that stored on each entity.
    - `EntityType`: The type of each entity that forms the grid. (Cell/Node/Face/Edge)
    - `MeshType`: The mesh type of the grid, based on which the entities are defined. (UniformMesh/NonUniforMesh)
    - `Params`: Other template parameters needed for creating a `Kokkos::view` . (eg: Memory space related template parameters)
- Member Functions
    - get the layout of the array
        ```
        std::shared_ptr<array_layout> layout() const
        ```
    - get the view of the array data
        ```
        view_type view() const
        ```
    - get the array label
        ```
        std::string label() const
        ```

### Array Layout
```c++
template <class EntityType, class MeshType>
class ArrayLayout
```
- Constructor
    ```c++
     ArrayLayout(const std::shared_ptr<LocalGrid<MeshType>> &local_grid,
                 const int dofs_per_entity)
    ```
- Template Parameters
    - `EntityType`: The type of each entity that forms the grid. (`Cell`/`Node`/`Face`/`Edge`)
    - `MeshType`: The mesh type of the grid, based on which the entities are defined. (`UniformMesh`/`NonUniforMesh`)
- Member Functions
    - Get the local grid over which this layout is defined
     ```c++
      const std::shared_ptr<LocalGrid<MeshType>> localGrid()
     ```
    - Get the number of degrees-of-freedom on each grid entity
     ```c++
      int dofsPerEntity() const
     ```
    - Get the index space of the array elements in the given decomposition
     ```c++
      template <class DecompositionTag, class IndexType>
      IndexSpace<4> indexSpace(DecompositionTag decomposition_tag,
                               IndexType index_type) const
     ```
    - Get the local index space of the array elements we shared with the given neighbor in the given decomposition. Optionally provide a halo width for the shared space. This halo width must be less than or equal to the halo width of the local grid. The default behavior is to use the halo width of the local grid.
     ```c++
      template <class DecompositionTag>
      IndexSpace<4> sharedIndexSpace(DecompositionTag decomposition_tag,
                                     const int off_i, const int off_j,
                                     const int off_k,
                                     const int halo_width = -1 ) const
     ```
### Array/Array Layout Creation
- Create Array: Create an array with the given array layout and the view label
    ```c++
        template <class Scalar, class... Params, class EntityType, class MeshType>
        std::shared_ptr<Array<Scalar, EntityType, MeshType, Params...>>
        createArray(const std::string &label,
                    const std::shared_ptr<ArrayLayout<EntityType, MeshType>> &layout)
    ```
- Create Sub_array: Create a subarray from DOF of [dof_min, dof_max]
    ```c++
        template <class Scalar, class EntityType, class MeshType, class... Params>
        std::shared_ptr<Array<
            Scalar, EntityType, MeshType,
            typename Array<Scalar, EntityType, MeshType, Params...>::subview_layout,
            typename Array<Scalar, EntityType, MeshType, Params...>::device_type,
            typename Array<Scalar, EntityType, MeshType,
                        Params...>::subview_memory_traits>>
        createSubarray(const Array<Scalar, EntityType, MeshType, Params...> &array,
                       const int dof_min, const int dof_max)
    ```
- Create Array Layout from local grid
    ```c++
        template <class EntityType, class MeshType>
        std::shared_ptr<ArrayLayout<EntityType, MeshType>>
        createArrayLayout(const std::shared_ptr<LocalGrid<MeshType>> &local_grid,
                          const int dofs_per_entity, EntityType)
    ```
- Create Array Layout from global grid and halo info
    ```c++
        template <class EntityType, class MeshType>
        std::shared_ptr<ArrayLayout<EntityType, MeshType>>
        createArrayLayout(const std::shared_ptr<GlobalGrid<MeshType>> &global_grid,
                          const int halo_cell_width, const int dofs_per_entity,
                          EntityType )
    ```
### Array Operation
- Defined in namespace `ArrayOp`

    - Operations:
        - clone: output a new OutArray based only on the view label and the array layout of the InArray. The OutArray is not initialized.
        ``` c++
            template <class Scalar, class... Params, class EntityType, class MeshType>
            std::shared_ptr<Array<Scalar, EntityType, MeshType, Params...>>
            clone(const Array<Scalar, EntityType, MeshType, Params...> &array)
        ```
        - assign: assign the given scalar(alpha) to every element (with the same tag) of the given array
        ```c++
            template <class Array_t, class DecompositionTag>
            void assign(Array_t &array, const typename Array_t::value_type alpha,
                        DecompositionTag tag )
        ```
        - scale -- by a scalar: ![f1](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cforall%7Bi%2Cj%2Ck%7D%3B%5Cforall%7Bd%7D%5Cin%5B0%2C%20dof%29%2Carray%28i%2Cj%2Ck%2Cd%29%3D%5Calpha%5Ccdot%20array%28i%2Cj%2Ck%2Cd%29).
        ```c++
            template <class Array_t, class DecompositionTag>
            void scale(Array_t &array, const typename Array_t::value_type alpha,
                       DecompositionTag tag)
        ```
        - scale -- by a dof-dim vector: ![f2](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cforall%20i%2Cj%2Ck%3B%20%5Cforall%20d%20%5Cin%20%5B0%2C%20dof%29%2C%20array%28i%2Cj%2Ck%2Cd%29%20%3D%20%5Calpha%5Bd%5D%5Ccdot%20array%28i%2Cj%2Ck%2Cd%29)
        ```c++
            template <class Array_t, class DecompositionTag>
            void scale(Array_t &array,
                       const std::vector<typename Array_t::value_type> &alpha,
                       DecompositionTag tag)
        ```
        - copy: Copy all elements with tag from `InArray` to `OutArray`
        ```c++
            template <class Array_t, class DecompositionTag>
            void copy(Array_t &OutArray, const Array_t &InArray, DecompositionTag tag)
        ```
        - cloneCopy: clone+copy elements with tag
        ```c++
            template <class Array_t, class DecompositionTag>
            std::shared_ptr<Array_t> cloneCopy(const Array_t &array, DecompositionTag tag)
        ```
        - update: update OutArray ![f3](https://latex.codecogs.com/gif.latex?%5Cinline%20a) (with tag) by InArray ![f4](https://latex.codecogs.com/gif.latex?%5Cinline%20b) and two scalars ![f5](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Calpha%2C%20%5Cbeta); ![f6](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cforall%20i%2Cj%2Ck%3B%20%5Cforall%20d%20%5Cin%20%5B0%2C%20dof%29%2C%20a%28i%2Cj%2Ck%2Cd%29%20%3D%20%5Calpha%5Ccdot%20a%28i%2Cj%2Ck%2Cd%29&plus;%5Cbeta%5Ccdot%20b%28i%2Cj%2Ck%2Cd%29)
        ```c++
            template <class Array_t, class DecompositionTag>
            void update(Array_t &a, const typename Array_t::value_type alpha,
                        const Array_t &b, const typename Array_t::value_type beta,
                        DecompositionTag tag)
        ```
        - Dotproduct: compute dot product of each DOF. `products` should be init as size of DOF. ![f7](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cforall%20d%20%5Cin%20%5B0%2C%20dof%29%2C%20products%5Bd%5D%20%3D%20%5Csum_%7Bi%2Cj%2Ck%7Da%28i%2Cj%2Ck%2Cd%29%5Ccdot%20b%28i%2Cj%2Ck%2Cd%29)
        ```c++
            template <class Array_t>
            void dot(const Array_t &a, const Array_t &b,
                     std::vector<typename Array_t::value_type> &products )
        ```
        - Norm: compute the correspoinding norm of each DOF. `norm` should be init as the size of DOF
            - 1-norm: `norm1`
            - 2-norm: `norm2`
            - inf-norm: `normInf`

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series