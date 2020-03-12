
`julia --project PATH/TO/YOUR/problem.jl [--OPTIONS] --output-dir="PATH/TO/YOUR/OUTPUT/DIR/"`

where the available options are:


                 [--disable-gpu] 
                 [--mpi-knows-cuda] 
                 [--no-show-updates] 
                 [--update-interval UPDATE-INTERVAL-IN-WALLCLOCK-SECONDS] 
                 [--disable-diagnostics]
                 [--diagnostics-interval DIAGNOSTICS-INTERVAL-IN-NUMBER-OF-TIMESTEPS]
                 [--enable-vtk] [--vtk-interval VTK-INTERVAL-IN-NUMBER-OF-TIMESTEPS]
                 [--log-level LOG-LEVEL] [--output-dir OUTPUT-DIR]
                 [--integration-testing]

Or, running specific unit tests:

`julia --project test/runtests.jl Common`

Some examples:
*  `Dycoms` without `vtk` output:

    `julia --project ./experiments/Atmos_LES/dycoms.jl --diagnostics-interval 10000 --output-dir="PATH/TO/YOUR/OUTPUT/DIR/" --update-interval 10000`

* `RTB` with `vtk` output and no diagnostics:

   `julia --project ./experiments/Atmos_LES/risingbubble.jl --disable-diagnostics --enable-vtk --vtk-int\
erval 1000 --output-dir="PATH/TO/YOUR/OUTPUT/DIR/" --update-interval 1000`


**NOTICE**: Clima will create the `OUTPUT/DIR/` if it does not exist yet.