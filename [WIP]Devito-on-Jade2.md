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

Then you should be able to run a kernel:
```bash
DEVITO_ARCH=nvc DEVITO_LOGGING=DEBUG DEVITO_PLATFORM=nvidiaX DEVITO_LANGUAGE=openacc python examples/seismic/acoustic/acoustic_example.py -d 1024 1024 1024 --tn 120
```

Example script:

```
#!/bin/bash

# Slurm job options (job-name, compute nodes, job time)
#SBATCH --job-name=Example_GPU_Job
#SBATCH --time=0:20:0
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=8
#SBATCH --cpus-per-task=16

# Replace [budget code] below with your project code (e.g. t01)
#SBATCH --account=[budget code] 
#SBATCH --partition=standard
#SBATCH --qos=standard


# Set the number of threads to 16 and specify placement
#   There are 16 OpenMP threads per MPI process
#   We want one thread per physical core
export OMP_NUM_THREADS=16
export OMP_PLACES=cores

# Launch the parallel job
#   Using 32 MPI processes
#   8 MPI processes per node
#   16 OpenMP threads per MPI process
#   Additional srun options to pin one thread per physical core
srun --hint=nomultithread --distribution=block:block ./my_mixed_executable.x arg1 arg2

```

```
salloc --nodes=2 --ntasks-per-node=8 --cpus-per-task=16 --time=01:00:00 --partition=standard --qos=standard --account=d011
```

```bash
# In interactive job

# Allocated nodes
OMP_NUM_THREADS=16 DEVITO_MPI=1 DEVITO_ARCH=cray DEVITO_LANGUAGE=openmp DEVITO_LOGGING=DEBUG srun --distribution=block:block --hint=nomultithread python examples/seismic/acoustic/acoustic_example.py -d 1024 1024 1024 --tn 512 -so 12 -a aggressive

# Nodes 1
OMP_NUM_THREADS=16 DEVITO_MPI=1 DEVITO_ARCH=cray DEVITO_LANGUAGE=openmp DEVITO_LOGGING=DEBUG srun -n 8 --distribution=block:block --hint=nomultithread python examples/seismic/acoustic/acoustic_example.py -d 512 512 512 --tn 100

# Nodes 2
OMP_NUM_THREADS=16 DEVITO_MPI=1 DEVITO_ARCH=cray DEVITO_LANGUAGE=openmp DEVITO_LOGGING=DEBUG srun -n 16 --distribution=block:block --hint=nomultithread python examples/seismic/acoustic/acoustic_example.py -d 512 512 512 --tn 512 -so 8
```
!Add autotuning! Very important!

Notes: autotuning may lead to perf variance from runs to runs. Block shape selected not standard?
### For interactive jobs:
https://docs.archer2.ac.uk/user-guide/scheduler/#interactive-jobs

Notes:
```bash
export FI_OFI_RXM_SAR_LIMIT=524288
export FI_OFI_RXM_BUFFER_SIZE=131072
export MPICH_SMP_SINGLE_COPY_SIZE=16384
```

TO TRY:
```bash
module swap craype-network-ofi craype-network-ucx 
module swap cray-mpich cray-mpich-ucx 
```