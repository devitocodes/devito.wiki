You have been granted access to the [Imperial College Research Computing Service](https://www.imperial.ac.uk/admin-services/ict/self-service/research-support/rcs/) systems.

If you have been granted access to the HPC service, please take the time to read our [Getting Started](https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/getting-started/) guide which is hosted on our [ICL RCS readthedocs site](https://icl-rcs-user-guide.readthedocs.io/).

Additional advice on using the HPC service may be found from the [main HPC user guide](https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/).

If you have been granted access to a Research Data Store project space, please take the time to read our [Research Data Store](https://icl-rcs-user-guide.readthedocs.io/en/latest/rds/) guide.

# Manual for running on HX1
https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/pilot/hx1/

# Installing Devito on HX1

```sh
# After completing the registration
# Do `ssh` to your login node (password only, no keys are used)
ssh -oPubkeyAuthentication=no gb4018@login.hx1.hpc.ic.ac.uk
```

```bash
# To quickly see the available versions of any software do not forget that you can do:
module avail -t 2>&1 | grep -i <keyword>
# e.g.
module avail -t 2>&1 | grep -i nvidia
```

```bash
# https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/applications/easybuild/
# First, load the production tools

module load tools/prod
# Load Python, create virtual env and activate it
module load Python/3.11.3-GCCcore-12.3.0
# ...create activate and then...
python3 -m pip install -e .
```

Load env nvidia-hpc sdk
```bash
module load tools/gpu-headnode
module load nvidia/hpc_sdk/21.3
# gets you:
```
_Loading nvidia/hpc_sdk/21.3_
  _Loading requirement: mpi/intel-2019_

```bash
# Installation of mpi4py completes file with the above
python3 -m pip install -r requirements-mpi.txt
```


```bash
# Requesting an interactive job
qsub -I -l walltime=01:30:00 -l select=1:ncpus=8:mem=32gb:ngpus=1

nvidia-smi --query-gpu=gpu_name --format=csv
# name
# NVIDIA A100-SXM4-80GB

module load tools/eb-dev
module load NVHPC/22.7-CUDA-11.7.0

# Should this be the right one for MPI?
module load intel/2023b
```

```bash
module load tools/eb-dev
module load NVHPC/22.7-CUDA-11.7.0
module load intel/2023b
module load Python/3.11.5-GCCcore-13.2.0 


DEVITO_LANGUAGE=openacc DEVITO_LOGGING=DEBUG DEVITO_PLATFORM=nvidiaX DEVITO_COMPILER=nvcc python examples/seismic/acoustic/acoustic_example.py -d 256 256 256 --tn 256
# ... 0.29 secs, 17.14 Gpts/s


```