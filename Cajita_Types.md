## Overview
Cajita holds types for the various features of a rectilinear mesh.

## Implementation
Header File: [Cajita_Types.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_Types.hpp)

## Categories

- Logical dimension index: label the x/y/z dimension
- Entity type: specify the logical place where grid-related quantities locate
- Decomposition type: indicate whether the quantities are owned by grid or ghosted
- Index type: indicate whether to use global or local index
- Mesh type: indicate uniform/non-uniform mesh type

## Details
- Logical Dimension Index
    ```c++
    Dim::I;     //< X-dimension
    Dim::J;     //< Y-dimension
    Dim::K;     //< Z-dimension
    ```
- Entity Type: 
    - Types
        - `Cell`: grid quantities locate at the **cell centers**
        - `Node`: grid quantities locate at the **grid nodes**
        - `Face<int D>`: grid quantities locate at the **grid faces**
            ```c++
            Face<Dim::I>; //< X-face tag
            Face<Dim::J>; //< Y-face tag
            Face<Dim::K>; //< Z-face tag
            ```
        - `Edge<int D>`: grid quantities locate ate the **grid edges**
             ```c++
             Edge<Dim::I>; //< X-Edge tag
             Edge<Dim::J>; //< Y-Edge tag
             Edge<Dim::K>; //< Z-Edge tag
             ```
    - Type checkers
        - `template<class T> struct isCell { }`;
        - `template<class T> struct isNode { }`;
        - `template<class T> struct isFace { }`;
        - `template<class T> struct isEdge { }`;
- Decomposition Type
    - `Own`
    - `Ghost`
- Index Type
    - `Local`
    - `Global`
- Mesh type
    - Type
        - 'template <class Scalar> UniformMesh`
        - 'template <class Scalar> NonUniformMesh`
    - Type checkers
        - `template <class T> struct isUniformMesh { }`
        - `template <class T> struct isNonUniformMesh { }`

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series