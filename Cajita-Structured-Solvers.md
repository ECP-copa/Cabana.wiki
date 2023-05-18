## Overview
Cajita provides a conjugate gradient structured solver for use with grid field data.

## Implementation
[Cajita_ReferenceStructuredSolver.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_ReferenceStructuredSolver.hpp)

## Examples
- [Structured Solver Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstHypreStructuredSolver3d.hpp) (used to verify HYPRE solutions)

## Usage
```C++
    auto vector_layout = createArrayLayout( local_mesh, 1, Cell() );
    auto lhs = createArray<double, MemorySpace>( "lhs", vector_layout );
    auto rhs = createArray<double, MemorySpace>( "rhs", vector_layout );

    auto solver =
        createReferenceConjugateGradient<double, memory_space>( *vector_layout );
    solver->setMatrixStencil( stencil );
    solver->setMatrixValues( *matrix_entries );
    solver->setPreconditionerStencil( diag_stencil );
    solver->setTolerance( 1.0e-11 );
    solver->setPrintLevel( 1 );
    solver->setup();
    solver->solve( *rhs, *lhs );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
