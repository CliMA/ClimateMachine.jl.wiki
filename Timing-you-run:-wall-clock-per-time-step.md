# Simple timing flag setup to return the wallclock time per time step:

mpirun -np 4 julia --project=$CLIMA_HOME $CLIMA_HOME/experiments/AtmosLES/dycoms-scaling.jl --monitor-timestep-duration 10steps   

...add more as needed