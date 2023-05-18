## Overview
Cajita provides the B-Spline related interfaces for interpolation with uniform grids. The supported orders are:
- 0 — Nearest Grid Point Interpolation
- 1 — Linear
- 2 — Quadratic
- 3 — Cubic

## Implementation
[Cajita_Splines.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_Splines.hpp)

## Examples
- [Spline Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstSplines.hpp)
- [Spline Evaluation Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstSplineEvaluation3d.hpp)

## Usage
```C++
    using value_type = double;
    constexpr int order = 2;

    Cajita::SplineData<value_type, order, Cajita::Node> sd_n;
    Cajita::evaluateSpline(local_mesh, x, sd_n);
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
