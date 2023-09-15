## Overview
Cabana::Grid enables computing fast Fourier transforms on grid data through an interface to the heFFTe library.

## Implementation
[Cabana_Grid_FastFourierTransform.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_FastFourierTransform.hpp)

## Examples
- [FFT Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/10_fft_heffte/heffte_fast_fourier_transform_example.cpp)
- [FFT Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstFastFourierTransform.hpp)

## Usage
```C++
    auto lhs = Cabana::Grid::createArray<double, memory_space>( "lhs", vector_layout );

    Cabana::Grid::Experimental::FastFourierTransformParams params;
    auto fft = Cabana::Grid::Experimental::createHeffteFastFourierTransform<
        double, device_type>( *vector_layout, params );

    fft->forward( *lhs, Cabana::Grid::Experimental::FFTScaleFull() );
    fft->reverse( *lhs, Cabana::Grid::Experimental::FFTScaleNone() );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
