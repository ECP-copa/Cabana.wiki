## Overview
*Cajita* provides the B-Spline related interfaces for uniform grids operations. The supported orders are: 
- 0 — Nearest Grid Point Interpolation
- 1 — Linear
- 2 — Quadratic
- 3 — Cubic

### Header File
[Cajita_Splines.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_Splines.hpp)

## Code Example
The following example shows how to achieve spline data calculation. One can use `sd_n.?[]` to get the needed value from the computed spline data.
```c++
using value_type = double;
constexpr int order = 2; //< quadratic spline
// eg: quadratic spline on grid nodes
Cajita::SplineData<value_type, order, Cajita::Node> sd_n;
Cajita::evaluateSpline(local_mesh, x, sd_n); //< given x, local_mesh, evaluate the spline data at this point and saved to sd_n
```

## Interfaces
### SplineData
`SplineData` serves as a container for spline related data at a given point
```c++
template <typename Scalar, int Order, std::size_t NumSpaceDim, class EntityType>
struct SplineData
```
- spline related data at a given point
    - `Scalar dx[NumSpaceDim]`: Physical cell size
    - 'Scalar rdx[NumSpaceDim]`: Inverse physical cell size
    - `Scalar x[NumSpaceDim]` : Logical position
    - `int s[NumSpaceDim][num_knot]` : Local interpolation stencil, `num_knot` is defined according to the spline order. 
    - `Scalar d[NumSpaceDim][num_knot]` : Physical distance
    - `Scalar w[NumSpaceDim][num_knot]` : Weight values
    - `Scalar g[NumSpaceDim][num_knot]` : Weight gradients
    
- Related Info
    - Scalar type.
    - Entity type.
    - Spline type.
    - Spline order.
    - The number of the knot.
```c++
using SD = Cajita::SplineData<value_type, order, num_space_dim, Cajita::Node>;
using scalar_type = SD::scalar_type;
using entity_type = SD::entity_type;
using spline_type = SD::spline_type;
static constexpr int order = SD::order;
static constexpr std::size_t num_space_dim = SD::num_space_dim;
static constexpr int num_knot = SD::num_knot;
```
### Evaluate Spline Data
Given a point position `p` (with given entity type) and a local mesh, compute the spline data at this point and saved to `data`. This fucntion will compute all the weights supported in `SplineData`.

```c++
template <typename Scalar, int Order, class Device, class EntityType>
KOKKOS_INLINE_FUNCTION void
evaluateSpline(const LocalMesh<Device, UniformMesh<Scalar>> &local_mesh,
               const Scalar p[3], SplineData<Scalar, Order, EntityType> &data)
```

### Spline
```c++
template <int Order>
struct Spline
```
- Related Info
    - Spline order.
    - The number of the knot.
```c++
constexpr int Order = ...;
using spline_type = Spline<Order>;

static constexpr int order = spline_type:: order;
static constexpr int num_know = spline_type::num_knot;
```


In general, after defining the `SplineData` instance, one could call the `evalulateSpline` to automatically compute all the related spline data. 
However, one can also compute the specified spline related data with the following interfaces defined in `Spline`.
1. Map a physical position to the logical primal grid in a single dimension.
    - `xp`: The coordinate to map to the logical space.
    - `rdx`: The inverse of the physical distance between grid locations.
    - `low_x`: The physical location of the low corner of the primal
      grid.
    - return value: The coordinate in the logical primal grid space.
```c++
    template <class Scalar>
    KOKKOS_INLINE_FUNCTION static Scalar
    mapToLogicalGrid(const Scalar xp, const Scalar rdx, const Scalar low_x)
```
2. Get the logical space stencil offsets of the spline.
    - `indices`: The stencil index offsets.
```c++
    KOKKOS_INLINE_FUNCTION
    static void offsets( int indices[num_knot] )
```
3. Compute the stencil indices for a given logical space location.
    - `x0`: The coordinate at which to evaluate the spline stencil.
    - `indices`: The indices of the stencil.
```c++
    template <class Scalar>
    KOKKOS_INLINE_FUNCTION static void stencil(const Scalar x0,
                                               int indices[num_knot])
```
4. Calculate the value of the spline at all knots
    - `x0`: The coordinate at which to evaluate the spline in the logical
       grid space.
    - `values`: Basis values at the knots. Ordered from lowest to highest
       in terms of knot location.
```c++
    template <typename Scalar>
    KOKKOS_INLINE_FUNCTION static void value(const Scalar x0,
                                             Scalar values[num_knot])
```
5. Calculate the value of the gradient of the spline in the physical frame.
    - `x0`: The coordinate at which to evaluate the spline in the logical
      grid space.
    - `rdx`: The inverse of the physical distance between grid locations.
    - `gradients`: Basis gradient values at the knots in the physical
      frame. Ordered from lowest to highest in terms of knot location.
```c++
    template <typename Scalar>
    KOKKOS_INLINE_FUNCTION static void
    gradient(const Scalar x0, const Scalar rdx, Scalar gradients[num_knot])
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/Programming-Guide) series