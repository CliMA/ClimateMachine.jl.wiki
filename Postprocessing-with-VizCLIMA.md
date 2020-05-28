``VizCLIMA`` can generate notebooks from Julia scripts, which can be adapted for quick testing and visualization of ``ClimateMachine`` output. Below we explain how to do this for various use cases.

# Post-processing with VizCLIMA notebooks on a remote server using a local browser
- On both local and remote machines:
  * ensure JupyterLab is installed on both local and remote machines (check version of Python/Julia and necessary packages for your notebook)

- Remote host:
  * git clone ClimateMachine.jl, install and run the model to generate data ([instructions](https://clima.github.io/ClimateMachine.jl/latest/GettingStarted/Installation/))
  * git clone VizCLIMA.jl
  * ```cd VizCLIMA.jl```
  * ```jupyter notebook --no-browser --port=XXXX```

- Local host:
  * ```ssh -N -f -L YYYY:localhost:XXXX <remoteuser>@<remote-cluster-node>```
  * In your local browser type ```localhost:YYYY```
  * You may get a prompt to authenticate using a token (printed when launched the notebook on the remote host), then you're good to go!  

# Post-processing on Caltech HPC Cluster's OnDemand Environment
- Set up your HPC environment as in [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Caltech-Central-Cluster)
- Set up Caltech OnDemand as in [here](https://www.hpc.caltech.edu/documentation/open-ondemand)
- Once your Central Desktop is running, you need to setup your Julia environment 

# Available VizCLIMA notebooks for post-processing:
- Default moist LES notebook
- Default dry GCM notebook
- *Please contribute with your own notebooks to VizCLIMA!*


# Example shell script for post-processing pipeline
Below we provide an example SLURM shell script that ties together ``ClimateMachine.jl`` and ``VizCLIMA.jl`` for an end-to-end analysis pipeline.

```
#!/bin/bash

#SBATCH --nodes=1
#SBATCH --job-name=les_bomex
#SBARCH --qos=debug
#SBATCH --time=02:00:00
#SBATCH --gres=gpu:1
#SBATCH --tasks-per-node=1
#SBATCH --output=les_bomex.out

# Experiment variables
USER='USERNAME'
RUNNAME='les_bomex'
CLIMA_HOME=$HOME'/CLIMA'
VIZCLIMA_HOME=$HOME'/VizCLIMA'

# Model setup variables
MODE='AtmosLES'
EXPERIMENT='bomex.jl'
PPSCRIPT='default_moist_les.jl'

# Directory variables
CLIMA_RUNFILE=$CLIMA_HOME'/experiments/'$MODE'/'$EXPERIMENT
CLIMA_OUTPUT='/central/scratch/'$USER'/'$RUNNAME
CLIMA_RESTART=$CLIMA_OUTPUT'/restart'
CLIMA_NETCDF=$CLIMA_OUTPUT'/netcdf'
CLIMA_ANALYSIS=$CLIMA_OUTPUT'/analysis'
VIZCLIMA_LITERATE=$VIZCLIMA_HOME'/src/utils/make_literate.jl'
VIZCLIMA_SCRIPT=$VIZCLIMA_HOME'/src/scripts/'$PPSCRIPT

# Create directoy structure
mkdir $CLIMA_OUTPUT
mkdir $CLIMA_RESTART
rm -rf $CLIMA_NETCDF # delete old data if present
mkdir $CLIMA_NETCDF
mkdir $CLIMA_ANALYSIS

# Make a copy of the originla runfile for reference
cp $CLIMA_RUNFILE $CLIMA_RESTART

echo 'Running '$CLIMA_RUNFILE''
echo 'Storing output at '$CLIMA_OUTPUT
echo ''

# Kill the job if anything fails
set -euo pipefail 

# Set up environment for ClimateMachine run
module purge
module load julia/1.3.1 hdf5/1.10.1 netcdf-c/4.6.1 cuda/10.0 openmpi/4.0.3_cuda-10.0 # CUDA-aware MPI

# Run climate model
julia --project=$CLIMA_HOME -e 'using Pkg; Pkg.instantiate(); Pkg.API.precompile()'
mpirun julia --project=$CLIMA_HOME $CLIMA_RUNFILE --diagnostics 10ssecs --monitor-courant-numbers 10ssecs --output-dir $CLIMA_NETCDF --checkpoint-at-end --checkpoint-dir $CLIMA_RESTART

# Set up environment for VizCLIMA
module unload julia/1.3.0
module load julia/1.4.0

# Post-process output data from ClimateMachine
julia --project=$VIZCLIMA_HOME -e 'using Pkg; Pkg.instantiate(); Pkg.API.precompile()'
julia --project=$VIZCLIMA_HOME $VIZCLIMA_LITERATE --input-file $VIZCLIMA_SCRIPT --output-dir $CLIMA_ANALYSIS 
```
