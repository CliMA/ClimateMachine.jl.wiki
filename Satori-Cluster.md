# Running ClimateMachine.jl on MIT Satori

The Satori user documentation is available at https://mit-satori.github.io/ and the below focuses on running
ClimateMachine.jl on Satori. If you run into troubles or have questions contact either @vchuravy or @christophernhill

## Installing ClimateMachine.jl on Satori

```
export HOME2 = /nobackup/users/`whoami`
cd ${HOME2}
git clone https://github.com/CliMA/ClimateMachine.jl ClimateMachine
```

## Annotated SLURM script

### Requesting resources
First we need to request resources from SLURM. Our configuration is to launch one MPI rank per available GPU.
Satori has 4 GPUs per node, so we ask for 4 tasks per node. To scale up you can increase the number of tasks
in multiplies of 4. 

```sh
!/bin/bash
# Begin SLURM Directives
#SBATCH --job-name=ClimateMachine
#SBATCH --time=30:00
#SBATCH --ntasks=4
#SBATCH --ntasks-per-node=4 
#SBATCH --gres="gpu:4" # GPUs per Node
#SBATCH --cpus-per-task=4
```

### Modules
Loading the necessary modules. We purge the previously loaded set of modules to prevent loading conflicts.
Currently we use `spectrum_mpi` to use CUDA-aware MPI, that requires adding `/home/cnh/modules` to the load path.
Julia 1.3 has an implicit dependency on GCC 8.3 so that we can load `libquadmath`, and CUDA 10.1 is the latest
currently supported CUDA on Satori.

```sh
# Clear the environment from any previously loaded modules
module purge > /dev/null 2>&1

module use /home/cnh/modules 
module load spack
module load gcc/8.3.0 # to get libquadmath
module load julia/1.3.0 cuda/10.1
module load spectrum_mpi/10.3.0.00rtm0 # TODO: Investigate openmpi-pmi-cuda
```

### Julia specific configuration
```sh
export JULIA_PROJECT=${HOME2}/ClimateMachine
export JULIA_DEPOT_PATH=${HOME2}/julia_depot

export JULIA_MPI_BINARY=system
export JULIA_CUDA_USE_BINARYBUILDER=false

export JULIA_NUM_THREADS=${SLURM_CPUS_PER_TASK}
julia -e 'using Pkg; pkg"instantiate"; pkg"build MPI"; pkg"precompile"' > /dev/null 2>&1
```

### Launching experiment
```sh
# Cleaning `CUDA_VISIBLE_DEVICES`
# This is needed to take advantage of faster local CUDA-aware communication
# Make sure that each rank uses the right GPU afterwards

cat > launch.sh << EoF_s
#! /bin/sh
export CUDA_VISIBLE_DEVICES=0,1,2,3
exec \$*
EoF_s
chmod +x launch.sh

EXPERIMENT=${HOME2}/ClimateMachine/experiments/AtmosLES/dycoms.jl

# Note this should use `srun --mpi` when using the OpenMPI module instead of Spectrum MPI
mpiexec ./launch.sh julia ${EXPERIMENT} --output-dir=${HOME2}/clima-${SLURM_JOB_ID}
```

## Example SLURM script
```sh
!/bin/bash
# Begin SLURM Directives
#SBATCH --job-name=ClimateMachine
#SBATCH --time=30:00
#SBATCH --ntasks=4
#SBATCH --ntasks-per-node=4
#SBATCH --gres="gpu:4" # GPUs per Node
#SBATCH --cpus-per-task=4

# Clear the environment from any previously loaded modules
module purge > /dev/null 2>&1

module use /home/cnh/modules 
module load spack git
module load gcc/8.3.0 # to get libquadmath
module load julia/1.3.0 cuda/10.1
module load spectrum_mpi/10.3.0.00rtm0 # TODO: Investigate openmpi-pmi-cuda

export HOME2=/nobackup/users/`whoami`

export JULIA_PROJECT=${HOME2}/ClimateMachine
export JULIA_DEPOT_PATH=${HOME2}/julia_depot

export JULIA_MPI_BINARY=system
export JULIA_CUDA_USE_BINARYBUILDER=false

export JULIA_NUM_THREADS=${SLURM_CPUS_PER_TASK}

julia -e 'using Pkg; pkg"instantiate"; pkg"build"; pkg"precompile"' > /dev/null 2>&1

# Cleaning `CUDA_VISIBLE_DEVICES`
# This is needed to take advantage of faster local CUDA-aware communication
# Make sure that each rank uses the right GPU afterwards

cat > launch.sh << EoF_s
#! /bin/sh
export CUDA_VISIBLE_DEVICES=0,1,2,3
exec \$*
EoF_s
chmod +x launch.sh

EXPERIMENT=${HOME2}/ClimateMachine/experiments/AtmosLES/dycoms.jl

# Note this should use `srun --mpi` when using the OpenMPI module instead of Spectrum MPI
mpiexec ./launch.sh julia ${EXPERIMENT} --output-dir=${HOME2}/clima-${SLURM_JOB_ID}
```

