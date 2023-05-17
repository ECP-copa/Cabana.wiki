Multiple proxy applications have been created to exhibit, test, and explore with Cabana. These proxies integrate the features of Cabana shown in the [Programming Guide](https://github.com/ECP-copa/Cabana/wiki/2-Programming-Guide) into full simulations and include the following. Notable features of each are noted:

* [CabanaMD](https://github.com/ECP-copa/CabanaMD) - Classical molecular dynamics
    - Represents the LAMMPS production code
    - Run-time flexible number of AoSoAs for combined or separate particle properties
    - Lennard-Jones and neural network interatomic potentials
* [CabanaPIC](https://github.com/ECP-copa/CabanaPIC) - Structured Particle-In-Cell
    - Represents the VPIC production code
    - Shares motifs with other plasma PIC codes
    - Relies heavily on atomics for particle deposition 
* [ExaMPM](https://github.com/ECP-copa/ExaMPM) - Material point method
    - Represents the ExaAM production code
    - Kernel fusion for performance improvement
    - Integration of Cabana particle-grid and particle specific motifs
* [HACCabana](https://github.com/ECP-copa/HACCabana) - N-body cosmology
    - Represents the HACC production code
    - Exploration of short and long-range interaction kernels