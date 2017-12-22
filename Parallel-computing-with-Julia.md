# Parallel programming with Julia and SLURM


# Shared Memory parallel computing (aka OpenMP-style) with SLURM 


```bash
#!/bin/bash
#SBATCH --job-name=julia
#SBATCH --output=output-%j-%N.out
#SBATCH --nodes=1
#SBATCH --ntasks=1

# call the function as
# sbatch --time=00:10:00  --cpus-per-task=6 --mem-per-cpu=1000 ~/bin/submit_julia_sharedmem.sh  ~/projects/Julia/share/test_shared_array.jl

# name of the script
export script="$1"
echo script $script

# start time
bt0=$(date +%s)

# run julia with multiple processes on a single node
julia -p $SLURM_CPUS_PER_TASK <<EOF
include("$script")
EOF

# end time
bt1=$(date +%s)

# print out run time
awk "BEGIN { print \"Run time (hours): \",($bt1 - $bt0)/3600 } "
```


```bash
sbatch --time=00:10:00  --cpus-per-task=6 --mem-per-cpu=1000 ~/bin/submit_julia_sharedmem.sh  ~/projects/Julia/share/test_shared_array.jl
```



# Distributed parallel computing (aka MPI-style) with SLURM 


## ClusterManager

* use ClusterManager and pmap
* using SharedArray and ClusterManager will lead to an error
* Example 
[here](https://render.githubusercontent.com/view/ipynb?commit=f7009012618fadb27b1642211a30dbd418e99316&enc_url=68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f416c6578616e6465722d42617274682f4a756c69615475746f7269616c2f663730303930313236313866616462323762313634323231316133306462643431386539393331362f4a756c6961253243253230612532306672657368253230617070726f616368253230746f253230746563686e6963616c253230636f6d707574696e672e6970796e62&nwo=Alexander-Barth%2FJuliaTutorial&path=Julia%2C+a+fresh+approach+to+technical+computing.ipynb&repository_id=78758380&repository_type=Repository#Julia-with-SLURM-(e.g.-nic4,...))
## MPI.jl

https://github.com/JuliaParallel/MPI.jl

# Troubleshooting

## Timed out 
```
ERROR: Timed out waiting to read host:port string from worker.
```

It might be necessary to the variable
[`JULIA_WORKER_TIMEOUT`](https://docs.julialang.org/en/stable/manual/environment-variables/#JULIA_WORKER_TIMEOUT-1)
This is the case on vega.


