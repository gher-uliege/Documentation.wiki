# Loading Julia:

After loading the module, julia will be available:

```bash
module load Julia/1.6.1-linux-x86_64
```
Check the latest installed version with `module spider julia`.


# Julia with Revise.jl


`Revise.jl` allows to automatically reload module and files with functions you are editing. Since the home directory is on a network file system, it is necessary to set the [`JULIA_REVISE_POLL`](https://timholy.github.io/Revise.jl/v3.1/config/#Polling-and-NFS-mounted-code-directories:-JULIA_REVISE_POLL-1)  environment variable.
  
```bash
export JULIA_REVISE_POLL=1
```

# Julia with Python and matplotlib

Julia can call Python function using the `PyCall.jl` package.
In particular, one can use `matplotlib` for plotting using `PyPlot.jl`. Here is an example for using the graphical back-end `TkAgg`. 
 
```bash
module load releases/2021a matplotlib/3.4.2-foss-2021a Tkinter/3.9.5-GCCcore-10.3.0
export MPLBACKEND=TkAgg
export PYTHON=$(which python) # sets the path to the full python interpreter for the installation of PyCall
```
Julia

```julia
using Pkg
Pkg.add(["PyCall","PyPlot"])
```

Testing:

```julia
using PyCall
using PyPlot
# should use packages from easybuild
@show PyCall.libpython;
@show PyPlot.matplotlib;
plot(1:10) # should show a plot in a new window
```

# Parallel computing with Julia

General information is available at:
https://docs.julialang.org/en/v1/manual/distributed-computing/

## Multithreading

Multithreading is equivalent to OpenMP-style programming. To start an interactive session with 4 threads one can use:

```bash
srun --cpus-per-task=4 --mem-per-cpu=1000  --time=1:00:00 --pty julia --threads=4
```

The `--cpus-per-task` should match the `--threads`. In a submission script, this can automatically be achieved by using `$SLURM_CPUS_PER_TASK`:

```bash
export JULIA_NUM_THREADS="$SLURM_CPUS_PER_TASK"
```

Test julia script:
```julia
@show Threads.nthreads() # should match $SLURM_CPUS_PER_TASK
Threads.@threads for i = 1:8
   println("Hello from $(Threads.threadid())")
end
```

## Multiprocessing

Multiprocessing is possible with the build-in module `Distributed`. One can use the [ClusterManagers.jl](https://github.com/JuliaParallel/ClusterManagers.jl) which integrates nicely with SLURM. 
To start an interactive session with 4 tasks/CPUs:

```bash
srun --ntasks=4 --mem-per-cpu=1000  --time=1:00:00 --pty julia
```

```julia
using Distributed
using ClusterManagers
addprocs(SlurmManager(parse(Int,ENV["SLURM_NTASKS"])))
for i in workers()
   host, pid = fetch(@spawnat i (gethostname(), getpid()))
   println("Hello from $host (pid=$pid)")
end
```
A typical output would be:

```
Hello from nic5-w007 (pid=184570)
Hello from nic5-w010 (pid=1495291)
Hello from nic5-w010 (pid=1495292)
Hello from nic5-w010 (pid=1495293)
```

> **_NOTE:_** `addprocs` will setup a connection between all workers (which can be very slow if there are many workers).
With the parameter`topology = :master_worker`, only the driver process, i.e. pid 1 connects to the workers. The workers do not connect to each other. See `?addprocs` for more information.

### MPI

Multiprocessing using the system MPI libraries.

#### Installation

Before starting Julia set the following commands (for more information visit
https://juliaparallel.github.io/MPI.jl/stable/configuration/).


```bash
module load OpenMPI
export JULIA_MPI_PATH="$EBROOTOPENMPI"
export JULIA_MPI_BINARY=system
export JULIA_MPIEXEC=srun
```
Then start julia and install the julia MPI package:

```julia
using Pkg
Pkg.add("MPI")
Pkg.build("MPI"; verbose=true)
```

Output should be similar to:

```bash
    Building MPI → `~/.julia/scratchspaces/44cfe95a-1eb2-52ea-b672-e2afdf69b78f/e4549a5ced642a73bd8ba2dd1d3b1d30b3530d94/build.log`
[ Info: using system MPI                             ]  0/1
┌ Info: Using implementation
│   libmpi = "/opt/cecisw/arch/easybuild/2020a/software/OpenMPI/4.0.5-GCC-9.3.0/lib/libmpi"
│   mpiexec_cmd = `srun`
└   MPI_LIBRARY_VERSION_STRING = "Open MPI v4.0.5, package: Open MPI soft@nic5-login1 Distribution, ident: 4.0.5, repo rev: v4.0.5, Aug 26, 2020\0"
┌ Info: MPI implementation detected
│   impl = OpenMPI::MPIImpl = 2
│   version = v"4.0.5"
└   abi = "OpenMPI"
```
#### Test script

File `submit_julia_mpi.sh`:

```bash
#!/bin/bash                                                                                                                                                                                                                                                                                                      
module load Julia/1.6.1-linux-x86_64                                                                                                                                  
module load OpenMPI/4.0.5-GCC-9.3.0                                                                                                                                   
# note: srun fails here on nic5
mpirun julia "$@"
```

Julia script `hello.jl`:

```julia
using MPI                                                                                                                                                             
MPI.Init()                                                                                                                                                            
                                                                                                                                                                      
comm = MPI.COMM_WORLD                                                                                                                                                 
print("Hello world, I am rank $(MPI.Comm_rank(comm)) of $(MPI.Comm_size(comm))\n")                                                                                    
MPI.Barrier(comm)     
```

Run as:

```bash
sbatch --ntasks=4 --time=1:00:00 --mem-per-cpu=1000 submit_julia_mpi.sh hello.jl
```

Expected output:

```
Hello world, I am rank 3 of 4
Hello world, I am rank 2 of 4
Hello world, I am rank 0 of 4
Hello world, I am rank 1 of 4
```



## CUDA

Start a shell with on a node with a GPU:

```bash
srun --account=dincae --job-name=install --partition gpu --gres=gpu:1 --time=1:00:00  --mem-per-cpu=20000  --ntasks=1 --cpus-per-task=4 --pty bash -i
```

Then start a julia session and install the packages your need e.g. `]add CUDA cuDNN NCDatasets`.
To make good use a GPU, one need to use [multiple threads](https://docs.julialang.org/en/v1/manual/multi-threading/) in julia by starting julia with e.g. `julia -t 4` for 4 threads.




# Issues


## curl_easy_setopt: 48

The following error is without consequences and can be safely ignored.
```
┌ Error: curl_easy_setopt: 48
└ @ Downloads.Curl /buildworker/worker/package_linux64/build/usr/share/julia/stdlib/v1.6/Downloads/src/Curl/utils.jl:36
```


## Timed out

```
ERROR: Timed out waiting to read host:port string from worker.
```

It might be necessary to the variable
[`JULIA_WORKER_TIMEOUT`](https://docs.julialang.org/en/stable/manual/environment-variables/#JULIA_WORKER_TIMEOUT-1)
This is the case on vega.

## Error: CUDA.jl could not find an appropriate CUDA runtime to use.

```
┌ Error: CUDA.jl could not find an appropriate CUDA runtime to use.
│ 
│ This can have several reasons:
│ * you are using an unsupported platform: this version of CUDA.jl
│   only supports Linux (x86_64, aarch64, ppc64le) and Windows (x86_64),
│   while your platform was identified as x86_64-linux-gnu-libgfortran5-cxx11-libstdcxx30-cuda+none-julia_version+1.10.2-cuda_local+false;
│   was not available (i.e., a container, or an HPC login node).
│   in that case, you need to specify which CUDA version to use
│   by calling `CUDA.set_runtime_version!`;
│ * you requested use of a local CUDA toolkit, but not all
│   required components were discovered. try running with
│   JULIA_DEBUG=all in your environment for more details.
│ 
│ For more details, refer to the CUDA.jl documentation at
│ https://cuda.juliagpu.org/stable/installation/overview/
└ @ CUDA ~/.julia/packages/CUDA/htRwP/src/initialization.jl:82
```

Set the runtime manually:
```
julia> CUDA.set_runtime_version!(v"12.1.0") 
[ Info: Configure the active project to use CUDA 12.1; please re-start Julia for this to take effect.
```

References:

https://discourse.julialang.org/t/cuda-could-not-find-an-appropiate-cuda-runtime-to-use/97201/5


# Help

For help and question contact the friendly folks at https://discourse.julialang.org/.
If you get an error, please make sure to read the documentation of the relevant package.

