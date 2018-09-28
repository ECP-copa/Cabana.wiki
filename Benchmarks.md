# A simple performance kernel for peakflops
We use  performance microkernels for benchmarking the library and its underlying data structure. We start with a kernel abstracted from a type of particle pushing routine. It is mimicing what is sometimes called particle substepping or subcycling.  What it means is that each particle is pushed under a given filed for many times (e.g. a loop for(i=0; i<nstep; i++) ). This is one possible scenario that could happen in a PIC code when a large time step is taken for the field advance, while smaller timesteps are needed for particle pushes. Essentially a simplified but close version of particle sub-cycling, the particle loop is written as
````cpp
for( i = 0; i < nstep; i++){
  for( j = 0; j < VECLEN; j++){
    p0->v[j] = a->v[j] * p0->v[j] + c->v[j];
    ....
    p9->v[j] = a->v[j] * p9->v[j] + c->v[j];
   }
}
````
where we have used an SOA defined as
````cpp
struct Particle{
  float v[VECLEN];
  ....
};
````
for all quantities in the loop. Note that we have essentially unrolled a particle loop 10 times, which is to overcome some of the operation latencies and to improve instruction-level parallelism, so that the floating-point units of the CPU always have some work to do without waiting for data or instructions.

Such a kernel can be used to reach the peak flops of a CPU core. This is done by a simple function call of the above kernel with large enough nsteps. An example is shown by the figure below.

| ![peakflops-1.jpg](imiages/peakflops-ns.png) | 
|:--:| 
| *Number of Flops per clock cycle as a function of nstep. Produed on a Intel(R) Xeon(R) CPU E5-2660 v3 (Haswell), using intel c++ compiler version 17.0.6, with compiler options -march=core-avx2 -O3.* |

 

