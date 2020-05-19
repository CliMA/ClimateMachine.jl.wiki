# Run ClimaViz on Caltech Cluster 
1. set up your HPC environment as in [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Caltech-Central-Cluster)
2. set up Caltech OnDemand as in [here](https://www.hpc.caltech.edu/documentation/open-ondemand)
3. once your Central Desktop is running, 


# Run ClimaViz on a Remote Server Using Local Browser
- on both local and remote machines:
  * ensure jupyterlab is installed on both local and remote machines
  * download ClimateMachine.jl
  * download ClimaViz.jl
  * ```cd ClimaViz.jl```
- ```remotehost$ jupyter notebook --no-browser --port=XXXX```
- ```localhost$ ssh -N -f -L YYYY:localhost:XXXX <remoteuser>@<remote-cluster-node>```
- In your local browser type ```localhost:YYYY```
- You may get a prompt to authenticate 
