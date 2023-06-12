# Installing Devito on Jade2

Before you start, important readings:\
https://docs.jade.ac.uk/en/latest/

```sh
# After completing the registration
# Do `ssh` to your login node (private key needed)
ssh -l your_username jade2.hartree.stfc.ac.uk
```

Load env nvidia-hpc sdk
```sh
module load use.dev
# This one works best
module load nvidia-hpc-sdk/21.9-cuda11.0
pip3 install --ignore-installed --no-cache-dir -r requirements-mpi.txt

#-bash-4.2$ module load nvidia-hpc-sdk/22.11-cuda11.8
#	GCC 5.4.0 environment now loaded
#
#	NVIDIA-HPC-SDK 21.9 with CUDA-11.0, OpenMPI-4.0.5 and GCC-5.4.0 loaded

module load python
# Create a python3 virtual env
# Activate it
module load python/3.8.6
module load gcc

# If devito is not cloned:
git clone https://github.com/devitocodes/devito
pip3 install -e .
CC=nvc CFLAGS="-noswitcherror -tp=px" pip install --ignore-installed --no-cache-dir mpi4py && rm -rf ~/.cache/pip

# ch-dir to work filesystem
# may look sth like: /jmain02/home/J2AD015/axfxx/xxgxxx-axfxx/devito
```

Interactive:
```sh
salloc --partition=devel --gres=gpu:1
srun --partition=devel --gres=gpu:1 --pty /bin/bash
```

Then you should be able to run a single-node kernel:
```bash
DEVITO_ARCH=nvc DEVITO_LOGGING=DEBUG DEVITO_PLATFORM=nvidiaX DEVITO_LANGUAGE=openacc python examples/seismic/acoustic/acoustic_example.py -d 1024 1024 1024 --tn 120
```



Trying:

```bash
DEVITO_MPI=1 DEVITO_ARCH=nvc DEVITO_LOGGING=DEBUG DEVITO_PLATFORM=nvidiaX DEVITO_LANGUAGE=openacc srun python examples/seismic/acoustic/acoustic_example.py -d 1024 1024 1024 --tn 120
```
