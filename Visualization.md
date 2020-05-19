# Run ClimaViz on Caltech Cluster 
- set up your HPC environment as in [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Caltech-Central-Cluster)

# Run ClimaViz on a Remote Server Using Local Browser
- ensure jupyterlab is installed on both local and remote machines
- download ClimateMachine.jl
- download ClimaViz.jl
- ```cd ClimaViz.jl```
- ```remotehost$ jupyter notebook --no-browser --port=XXXX```
- ```localhost$ ssh -N -f -L localhost:YYYY:localhost:XXXX remoteuser@remotehost```