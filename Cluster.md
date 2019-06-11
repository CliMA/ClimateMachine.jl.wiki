# Caltech HPC cluster

## Enable sharing of SSH sessions
This lets SSH reuse existing connections: you only need to enter password and token once, and while that session stays connected, subsequent sessions can reuse the same connection.

Add the following to your `~/.ssh/config`:
```
Host login.hpc.caltech.edu
  ControlMaster auto
  ControlPath ~/.ssh/master-%r@%h:%p
```

# To use Julia with GPU 

To get an interactive session for 2 hours
```
srun --pty -t 02:00:00 -n 1 -N 1 --gres gpu:1 /bin/bash -l
```

Note that you'll also need to download the 1.2 prerelease of Julia from https://julialang.org/downloads/
