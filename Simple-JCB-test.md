```bash
git clone --recurse-submodules https://github.com/NOAA-EMC/RDASApp.git

cd RDASApp/sorc
git clone https://github.com/NOAA-EMC/jcb.git

cd RDASApp/parm
git clone https://github.com/NOAA-EMC/jcb-algorithms.git
git clone https://github.com/delippi/jcb-rdas.git

module use RDASApp/modulefiles
module load RDAS/hera.intel

# Make sure to use the full path for these!
setenv PYTHONPATH "RDASApp/sorc/jcb/src/:$PYTHONPATH" # for cshrc
export PYTHONPATH="RDASApp/sorc/jcb/src/:$PYTHONPATH" # for bash

cd RDASApp/parm/jcb-rdas/test/client_integration
python run.py
```