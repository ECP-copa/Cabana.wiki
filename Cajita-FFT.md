## Overview
Cajita enables computing fast Fourier transforms on grid data through an interface to the heFFTe library.

## Implementation
[Cajita_FastFourierTransform.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_FastFourierTransform.hpp)

## Examples
- [FFT Example](https://github.com/ECP-copa/Cabana/blob/master/example/cajita_tutorial/10_fft_heffte/heffte_fast_fourier_transform_example.cpp)
- [FFT Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstFastFourierTransform.hpp)

## Usage
```C++
    auto lhs = Cajita::createArray<double, device_type>( "lhs", vector_layout );

    Cajita::Experimental::FastFourierTransformParams params;
    auto fft = Cajita::Experimental::createHeffteFastFourierTransform<
        double, device_type>( *vector_layout, params );

    fft->forward( *lhs, Cajita::Experimental::FFTScaleFull() );
    fft->reverse( *lhs, Cajita::Experimental::FFTScaleNone() );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series
