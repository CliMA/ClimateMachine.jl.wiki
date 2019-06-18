# Caltech HPC cluster

## Enable sharing of SSH sessions
This lets SSH reuse existing connections: you only need to enter password and token once, and while that session stays connected, subsequent sessions can reuse the same connection.

Add the following to your `~/.ssh/config`:
```
Host login.hpc.caltech.edu
  ControlMaster auto
  ControlPath ~/.ssh/master-%r@%h:%p
```

## Interactive sessions 

To get an interactive session with a GPU for 2 hours
```
srun --pty -t 02:00:00 -n 1 -N 1 --gres gpu:1 /bin/bash -l
```
Once the session has started, you should
```
unset SLURM_STEP_ID
```
if using Julia with MPI.

Note that if you want to use GPUs, you should use the 1.2 prerelease of Julia from https://julialang.org/downloads/

## Sample `sbatch` script

```
#!/bin/bash

#SBATCH --time=1:00:00     # walltime
#SBATCH --nodes=1          # number of nodes
#SBATCH --mem-per-cpu=4G   # memory per CPU core

set -euo pipefail # kill the job if anything fails
set -x # echo script

module load julia/1.1.0 cmake/3.10.2 mpich/3.2.1

# run instantiate/precompile serial
julia --project -e 'using Pkg; Pkg.instantiate(); Pkg.API.precompile()'
# run parallel jobs
mpiexec julia --project myscript.jl
```

Note: this is for serial jobs only, parallel tasks at present require a more involved setup to prevent concurrent memory access at the precompile/instantiation stage.

# Multiple GPU jobs

```
#SBATCH --nodes=2            # number of nodes
#SBATCH --gres=gpu:4         # number of GPUs per node (max is 4)
#SBATCH --tasks-per-node=4   # 1 task/GPU
```