``VizCLIMA`` can generate notebooks from Julia scripts, which can be adapted for quick testing and visualization of ``ClimateMachine`` output. Below we explain how to do this for various use cases.

# 1. Post-processing with VizCLIMA notebooks on a remote server using a local browser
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

# 2. Post-processing on Caltech HPC Cluster's OnDemand Environment
- Set up your HPC environment as in [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Caltech-Central-Cluster)
- Set up Caltech OnDemand as in [here](https://www.hpc.caltech.edu/documentation/open-ondemand)
- Once your Central Desktop is running, you need to setup your Julia environment 
- In this pipeline, we automated the process of aggregation and plotting [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Postprocessing-Example-Pipeline)

## Available VizCLIMA notebooks for post-processing:
- Default moist LES notebook
- Default dry GCM notebook
- *Please contribute with your own notebooks to VizCLIMA!*
