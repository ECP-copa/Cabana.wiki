## Overview 

Grid data can be output from the BOV writer in Cabana_Grid.

### Implementation
[Cabana_Grid_BovWriter.hpp](https://github.com/ECP-copa/Cabana/blob/master/cajita/src/Cabana_Grid_BovWriter.hpp)

#### Interface
```C++
    Cabana::Grid::Experimental::BovWriter::writeTimeStep()
```

#### Examples
- [BOV Unit Test](https://github.com/ECP-copa/Cabana/blob/master/cajita/unit_test/tstBovWriter.hpp)

### Usage
```C++
    auto array = Cabana::Grid::createArray<double, device_type>( "label", node_layout );

    Cabana::Grid::Experimental::BovWriter::writeTimeStep( step, time, *array );
```

This is part of the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) series