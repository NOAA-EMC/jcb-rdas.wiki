```bash
# Clone a fresh copy of RDASApp
git clone --recurse-submodules https://github.com/NOAA-EMC/RDASApp.git
setenv RDASApp "/path/to/where/you/cloned/RDASApp" # for csh
export RDASApp="/path/to/where/you/cloned/RDASApp" # for bash

# Since JCB isn't a submodule yet, let's clone it to where it would normally go
cd $RDASApp/sorc
#git clone https://github.com/NOAA-EMC/jcb.git #I need to make a PR in NOAA-EMC/jcb for this.
# Here is temporary solution #1. Just copy my clone of jcb.
cp -r /scratch2/NCEPDEV/fv3-cam/Donald.E.Lippi/RRFSv2/PRs/RDASApp.20241209.jcb/sorc/jcb .
# Here is temporary solution #2. Clone my fork of jcb.
git clone --branch feature/add_rdas https://github.com/delippi/jcb.git
module use $RDASApp/modulefiles
module load RDAS/hera.intel
cd $RDASApp/sorc/jcb
python jcb_client_init.py # kill the process if it takes longer than a few seconds.

# Same with JCB algorithms and RDAS. Those would normally be checked out with the initial clone.
cd $RDASApp/parm
git clone https://github.com/NOAA-EMC/jcb-algorithms.git
git clone --branch feature/initial_setup https://github.com/delippi/jcb-rdas.git

# Load the RDAS modules; there are python modules we need in our environment (e.g., jinja2)
module use $RDASApp/modulefiles
module load RDAS/hera.intel

# Add the full path to jcb/src to PYTHONPATH to add jcb module to environment. Make sure to use the full path!
setenv PYTHONPATH "$RDASApp/sorc/jcb/src/:$PYTHONPATH" # for csh
export PYTHONPATH="$RDASApp/sorc/jcb/src/:$PYTHONPATH" # for bash

# Run the example python script. This script is based on global-workflow/ush/python/pygfs/task/analysis.py
cd $RDASApp/parm/jcb-rdas/test/client_integration
python run.py
```