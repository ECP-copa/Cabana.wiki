# Overview

MPI communication in Cabana is provided through several high-level algorithms and their associated communications plans for migrating data and performing halo exchanges. When GPU data is communicated, a GPU-aware MPI implementation is required as Cabana will directly communication buffers allocated in GPU memory.

## Migration

Migration is the movement of data using MPI from one uniquely owned decomposition to another uniquely owned decomposition. Migration is a broadly used communication paradigm with applications including load balancing and particle redistribution. In Cabana, the communication plan for migration is encapsulated in the `Distributor` class.

## Halo Exchange

A halo allows for the management of data uniquely owned by one rank that is shared on potentially multiple other ranks as ghost data.