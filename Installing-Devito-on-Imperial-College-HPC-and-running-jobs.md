Useful:
- https://www.imperial.ac.uk/admin-services/ict/self-service/research-support/rcs/computing/job-sizing-guidance/high-throughput/

```sh
# Do `ssh` to your login node (Usually logs to AMD EPYC 7742 64-Core Processor)
ssh gb4018@login.hpc.imperial.ac.uk

# Load Anaconda personal
module load anaconda3/personal

# Load intel compilers (gcc, icc), tools..etc
module load gcc/11.2.0
//module load intel-suite
module load mpi

# Load git module
module load git

# Following instructions from https://github.com/opesci/devito
git clone https://github.com/devitocodes/devito.git
cd devito
conda env create -f environment-dev.yml
source activate devito
pip install -e .

# If everything went fine you should be able to run a typical operator. i.e.:
export DEVITO_LOGGING=DEBUG
export DEVITO_LANGUAGE=openmp
python examples/seismic/acoustic/acoustic_example.py
```
For MPI:
```
# Instal MPI requirements
pip install -r requirements-mpi.txt 
```


For interactive jobs:
```bash
qsub -I -l select=1:ncpus=2:mem=8gb -l walltime=02:00:00
```


