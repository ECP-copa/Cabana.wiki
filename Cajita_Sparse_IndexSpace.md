## Overview

`Cajita_SparseIndexSpace` creates an index space for a sparse grid during each simulation iteration, in which way one can store data from the activated grid only. One can register(insert) occupied grid tiles in each simulation iteration in the sparse index space, which will map a 3D grid index `(i, j, k)` to a 1D value in either Lexicographical order or Morton curve order. One can also search if a given tile is touched.

## Implementation

Header File: [Cajita_SparseIndexSpace.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_SparseIndexSpace.hpp)

Usage: Store information of valid/occupied grid tiles; insert and search for specific tiles/cells.