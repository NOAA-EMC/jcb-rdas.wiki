```bash
# Clone a fresh copy of RDASApp
git clone --recurse-submodules https://github.com/NOAA-EMC/RDASApp.git
setenv RDASApp "/path/to/where/you/cloned/RDASApp" # for csh
export RDASApp="/path/to/where/you/cloned/RDASApp" # for bash

# Load RDAS for your machine (e.g., hera is used here as an example).
module use $RDASApp/modulefiles
module load RDAS/hera.intel

# Install the jcb clients from jcb_clients.yaml
cd $RDASApp/sorc/jcb
python jcb_client_init.py

# Add the full path to jcb/src to PYTHONPATH to add jcb module to environment. Make sure to use the full path!
setenv PYTHONPATH "${PYTHONPATH}:$RDASApp/sorc/jcb/src/:$RDASApp/build/lib/python3.*:${RDASApp}/sorc/wxflow/src" # for csh
export PYTHONPATH="${PYTHONPATH}:$RDASApp/sorc/jcb/src/:$RDASApp/build/lib/python3.*:${RDASApp}/sorc/wxflow/src" # for bash

# Run the example python script. This script is based on global-workflow/ush/python/pygfs/task/analysis.py
cd $RDASApp/parm/jcb-rdas/test/client_integration
python run.py

# The resulting file is
jedi.yaml

# The jedi.yaml is built from
$RDASApp/sorc/jcb/src/jcb/configuration/algorithms
$RDASApp/sorc/jcb/src/jcb/configuration/apps/rdas/observations/atmosphere

# and the information provided by the configuration file
rdas-atmosphere-templates.yaml
```