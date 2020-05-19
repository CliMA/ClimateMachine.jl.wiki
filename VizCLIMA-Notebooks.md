VizCLIMA currently contains basic notebooks, which can be used/adapted for quick testing of your output. There are two options for running notebooks on VizCLIMA on a remote server and viewing them on your local machine: 

# 1. Caltech Cluster's OnDemand Environment
-  set up your HPC environment as in [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Caltech-Central-Cluster)
-  set up Caltech OnDemand as in [here](https://www.hpc.caltech.edu/documentation/open-ondemand)
-  once your Central Desktop is running, you need to setup your julia env 
- ...
- in this pipeline, we automated the process of aggregation and plotting [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Automated-Pipeline)


# 2. Running on Any Remote Server Using a Local Browser
- on both local and remote machines:
  * ensure JupyterLab is installed on both local and remote machines (check version of Python/Julia and necessary packages for your notebook)

- remote host:
  * git clone ClimateMachine.jl, install and run the model to generate data ([instructions](https://clima.github.io/ClimateMachine.jl/latest/GettingStarted/Installation/))
  * git clone VizCLIMA.jl
  * ```cd VizCLIMA.jl```
  * ```jupyter notebook --no-browser --port=XXXX```

- local host:
  * ```ssh -N -f -L YYYY:localhost:XXXX <remoteuser>@<remote-cluster-node>```
  * in your local browser type ```localhost:YYYY```
  * you may get a prompt to authenticate using a token (printed when launched the notebook on the remote host), then you're good to go!  

## Available notebooks:
- as a basic test for Python 2.7-based LES and GCM notebooks (using xarray and iris, respectively), feel free to use this preliminary VizCLIMA branch after cloning: ```ln/GCM-basic-show```
- a Julia-based notebook coming out shortly ;)
- *please contribute with your own notebooks!*
