# Getting set up

1. Set up multifactor Duo access via the [Caltech Helpdesk](https://help.caltech.edu/)
    * IMSS > Information Security > Duo Request (Cell phone app)
    * IMSS > Information Security > Duo Request (Hardware Yubikey token)
2. Get added to our HPC account: contact Simon Byrne.

The cluster Login node is on Caltech's private network, and can only be accessed through a VPN connection to Caltech's network or through a [SSH jump host](https://en.wikipedia.org/wiki/Jump_server):

Steps:
* VPN
    * Connect to Caltech VPN
    * ssh (user)@login.hpc.caltech.edu
    * Password: (user password)
    * 2FA authentication
    * HPC login node
* SSH 
    * ssh (user)@ssh.caltech.edu
    * Password: <user password>
    * ssh (user)@login.hpc.caltech.edu
    * Password: (user password)
    * 2FA authentication
    * HPC login node

For more information regarding cluster login, consult the [Caltech HPC doucmentation](http://www.hpc.caltech.edu/documentation/faq/how-do-i-login-cluster).

# Cluster Documentation

See www.hpc.caltech.edu/documentation/

# Tips

## Enable sharing of SSH sessions
This lets SSH reuse existing connections: you only need to enter password and token once, and while that session stays connected, subsequent sessions can reuse the same connection.

Add the following to your `~/.ssh/config`:
```
Host login.hpc.caltech.edu
  ControlMaster auto
  ControlPath ~/.ssh/master-%r@%h:%p
```

## Connecting from outside Caltech

Access to the HPC Cluster is blocked from outside Caltech: to connect you can either 
1. use the [Caltech VPN](https://www.imss.caltech.edu/help/vpn), or 
2. tunnel via the [Caltech Unix Cluster](https://www.imss.caltech.edu/node/321): add the following to your `~/.ssh/config`:
```
Match host login.hpc.caltech.edu !exec "nc -z login.hpc.caltech.edu 22"
  ProxyJump ssh.caltech.edu

Host ssh.caltech.edu
  User <caltech username>
```
This experience can be further improved by adding your public key to the `ssh.caltech.edu`.

## Use with a password manager

Unfortunately, the HPC cluster doesn't support passwordless login via public/private keys due to the 2FA requirement. However combined with the trick above, you can integrate it with your password manager (such as LastPass)

1. Install the command-line utility for your password manager (`lastpass-cli` for LastPass)
  - figure out how to query it for your Caltech password (e.g. `lpass show --color=never --password caltech.edu` for LastPass).
2. (if on a Mac) install `util-linux` from homebrew

3. Make sure `~/bin` is in your PATH environment
  - if not, add `export PATH="$PATH:$HOME/bin"` to your `~/.profile`/`~/.bashrc` file.
4. Create the following files:
  - `~/bin/sshhpc`:
```
#! /usr/bin/env bash
set -euo pipefail

export DISPLAY=dummy
export SSH_ASKPASS=~/bin/sshhpc-password
export HPCPASS=`lpass show --color=never --password caltech.edu` # or whatever query string you use

rm -f ~/.nextprompt

# for macOS
/usr/local/opt/util-linux/bin/setsid ssh login.hpc.caltech.edu -fN
# for Linux
#setsid ssh hpc.caltech.edu -fN
```

  - `~/bin/sshhpc-password`:
```
#! /usr/bin/env bash
if [ -f ~/.nextprompt ]; then
    echo 1
    rm ~/.nextprompt
else
    echo "$HPCPASS"
    touch ~/.nextprompt
fi
```
5. Make `sshpc` and `sshpc-password` executable with `chmod +x <filepath>`.

Now you can run `sshhpc` which will start up a background ssh session, prompting for your password manager password and 2FA token. Subsequent calls to `ssh login.hpc.caltech.edu` should work without any prompts.

## Interactive sessions 

To get an interactive session with a GPU for 2 hours
```
srun --pty -t 02:00:00 -n 1 -N 1 --gres gpu:1 /bin/bash -l
```
Once the session has started, you should
```
unset SLURM_STEP_ID
```
if using Julia with MPI.

Note that you need Julia 1.3 or higher. 
v1.3.1 is currently the highest supported version. 

You can:
```
module load julia/1.3
```
(Caution: `module load julia` is linked to Julia v1.4 on the central-cluster)

## Sample `sbatch` script

```
#!/bin/bash

#SBATCH --time=1:00:00     # walltime
#SBATCH --nodes=1          # number of nodes
#SBATCH --mem-per-cpu=4G   # memory per CPU core

set -euo pipefail # kill the job if anything fails
set -x # echo script

module load julia/1.3.1
module load openmpi/4.0.1

# run instantiate/precompile serial
julia --project -e 'using Pkg; Pkg.instantiate(); Pkg.API.precompile()'
# run parallel jobs
mpiexec julia --project myscript.jl
```

Note: this is for serial jobs only, parallel tasks at present require a more involved setup to prevent concurrent memory access at the precompile/instantiation stage.

# Multiple GPU jobs

```
#!/bin/bash                                                                                                                    

#SBATCH --job-name=my-job                                                                                      
#SBATCH --nodes=1                                                                                                           
#SBATCH --gres=gpu:2                                                                                                           
#SBATCH --tasks-per-node=2                                                                                                     
#SBATCH --time=00:30:00                                                                                                        

#SBATCH --mail-user=user@caltech.edu                                                                                        
#SBATCH --mail-type=ALL                                                                                                        
#SBATCH --output=myjob-output.out                                                                                        

set -euo pipefail # kill the job if anything fails                                                                             

module load julia/1.3.1
module load cuda/10.0 openmpi/4.0.3_cuda-10.0   #for CUDA-aware MPI when available

julia --project=$CLIMA_HOME -e 'using Pkg; Pkg.instantiate(); Pkg.API.p\
recompile()'

mpirun -np 2 julia --project=$CLIMA_HOME $CLIMA_HOME/YOUR-TEST-DRIVER.jl
```