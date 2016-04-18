Once **ScalIT** has been cloned, one can compile quickly, assuming all software requirements are met.  First, the Makefile.setup file must be altered to reflect the required software installed.  The following parameters must be set appropriately:

- `FC` - Fortran compiler
- `MPIFC` - MPI wrapper for Fortran compiler
- `AR` - archiver

If FC is set to gfortran, the following must also be set:

- `LIBTYPE` - type of linked libraries
- `STATIC_LAPACK` - location of the LAPACK library (if LIBTYPE=a)
- `STATIC_BLAS` - location of the BLAS library (if LIBTYPE=a)

Once Makefile.setup has been configured, simply enter the following command to build:

    make 

The following make options can also be used:

- `make clean` - for cleaning all but built executables 
- `make pristine` - for cleaning all built files, including executables

Currently, **ScalIT** has been built and tested on the following platforms:

* Lonestar5 at University of Texas at Austin:
    - compiler:           ifort/16.0.1
    - mpich:              cray_mpich/7.3.0
    - submission engine:  [slurm/15.08.7](http://slurm.schedmd.com/overview.html)
* Robinson at Texas Tech University:
    - compiler:           ifort, gfortran
    - mpich:              openMPI, mvapich2
    - submission engine:  SGE
* Hrothgar at Texas Tech University:
    - compiler:           ifort, gfortran
    - mpich:              openMPI, mvapich2
    - submission engine:  [SGE](https://en.wikipedia.org/wiki/Oracle_Grid_Engine)
* Eter at Instituto Tecnologico de Aeronautica
    - compiler:           ifort/16.0
    - mpich:              impi/5.1
    - submission engine:  [PSB](https://en.wikipedia.org/wiki/Portable_Batch_System)
* Personal computers with any combination of the above softwares.