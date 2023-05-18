## Overview 

Grid data can be output from the BOV writer in Cajita.

### Implementation
[Cajita_BovWriter.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cajita_BovWriter.hpp)

#### Interface
```C++
    Cajita::Experimental::BovWriter::writeTimeStep()
```

#### Examples
- [BOV Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstBovWriter.hpp)

### Usage
```C++
    auto array = Cajita::createArray<double, device_type>( "label", node_layout );

    Cajita::Experimental::BovWriter::writeTimeStep( step, time, *array );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series