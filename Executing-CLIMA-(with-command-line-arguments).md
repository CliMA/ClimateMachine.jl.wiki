
`julia --project PATH/TO/YOUR/problem.jl [--OPTIONS] --output-dir="PATH/TO/YOUR/OUTPUT/DIR/"`

where the available options are:


                 [--disable-gpu] 
                 [--mpi-knows-cuda] 
                 [--no-show-updates] 
                 [--update-interval UPDATE-INTERVAL-IN-WALLCLOCK-SECONDS] 
                 [--enable-diagnostics] (now requires diagnostics specification within experiment)
                 [--diagnostics-interval DIAGNOSTICS-INTERVAL-IN-NUMBER-OF-TIMESTEPS]
                 [--enable-vtk] [--vtk-interval VTK-INTERVAL-IN-NUMBER-OF-TIMESTEPS]
                 [--log-level LOG-LEVEL] [--output-dir OUTPUT-DIR]
                 [--integration-testing]

Or, running specific unit tests:

`julia --project test/runtests.jl Common`

Open `src/Driver/Driver.jl` to see where these are parsed. 

Some examples:
We use `Dycoms` to demonstrate usage of the diagnostics module. Note that the specification (i.e. the default diagnostic configuration is specified in the experiment file `dycoms.jl` itself)
*  `Dycoms` without `vtk` output but with with `diagnostics` at every 10000 timesteps, with `updates` at every 30 seconds of wall-clock time:

    `julia --project ./experiments/Atmos_LES/dycoms.jl --enable-diagnostics --diagnostics-interval 10000 --output-dir="PATH/TO/YOUR/OUTPUT/DIR/" --update-interval 30`

* `RTB` with `vtk` output at every 1000 timesteps and no diagnostics, updates at every 30 wall-clock seconds:

   `julia --project ./experiments/Atmos_LES/risingbubble.jl --enable-vtk --vtk-int\
erval 1000 --output-dir="PATH/TO/YOUR/OUTPUT/DIR/" --update-interval 30`


**NOTICE**: Clima will create the `OUTPUT/DIR/` if it does not exist yet.