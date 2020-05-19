# Run ClimaViz on Caltech Cluster 
1. set up your HPC environment as in [here](https://github.com/CliMA/ClimateMachine.jl/wiki/Caltech-Central-Cluster)
2. set up Caltech OnDemand as in [here](https://www.hpc.caltech.edu/documentation/open-ondemand)
3. once your Central Desktop is running, 


# Run ClimaViz on a Remote Server Using Local Browser

- on both local and remote machines:
  * ensure JupyterLab is installed on both local and remote machines (check version of Python/Julia)

- remote host:
  * git clone ClimateMachine.jl, install and run the model to generate data ([instructions](https://clima.github.io/ClimateMachine.jl/latest/GettingStarted/Installation/))
  * git clone ClimaViz.jl
  * ```cd ClimaViz.jl```
  * ```jupyter notebook --no-browser --port=XXXX```

- local host:
  * ```ssh -N -f -L YYYY:localhost:XXXX <remoteuser>@<remote-cluster-node>```
  * in your local browser type ```localhost:YYYY```
  * you may get a prompt to authenticate using a token (printed when launched the notebook on the remote host), then you're good to go!  

## Available notebooks:
- as a basic test for Python 2.7-based LES and GCM notebooks, feel free to use this preliminary VizCLIMA branch: ```ln/GCM-basic-show``` after cloning
- a Julia-based notebook, coming out shortly ;)
- *please contribute with your own notebooks!*
