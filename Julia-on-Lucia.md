# MPI issue


Some version of NetCDF and HDF5 depend on MPI

```bash
module load EasyBuild/2023a OpenMPI/4.1.5-NVHPC-23.7-CUDA-12.2.0 cuDNN/8.9.2.26-CUDA-12.2.0
```

Error message
```bash
 srun julia --project=. ~/Julia/share/test_mpi_nc.jl
/gpfs/home/acad/ulg-gher/abarth/.julia/juliaup/julia-1.11.4+0.x64.linux.gnu/bin/julia: symbol lookup error: /gpfs/home/acad/ulg-gher/abarth/.julia/artifacts/d2e95c5d3bdb3489102b88bca6b38de65f82db3e/lib/openmpi/mca_pmix_pmix3x.so: undefined symbol: opal_libevent2022_evthread_use_pthreads
srun: error: cna049: task 0: Exited with exit code 127
```

Workaround

```julia
]add NetCDF_jll@400.902.5
```