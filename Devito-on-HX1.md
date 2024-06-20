Before you start, important readings:\
https://docs.jade.ac.uk/en/latest/

# Manual for running on HX1

# WIP
# Installing Devito on HX1



```sh
# After completing the registration
# Do `ssh` to your login node (private key needed)
ssh -l your_username jade2.hartree.stfc.ac.uk
```

```bash
# Create a python3 virtual env and activate it
module load python/3.8.6
```

Load env nvidia-hpc sdk
```bash
module load use.dev
# This one works best
module load nvidia-hpc-sdk/22.11-cuda11.8

#-bash-4.2$ module load nvidia-hpc-sdk/21.9-cuda11.0
#	GCC 5.4.0 environment now loaded
#
#	NVIDIA-HPC-SDK 21.9 with CUDA-11.0, OpenMPI-4.0.5 and GCC-5.4.0 loaded
# [ggb92-axf03@dgk328 ~]$ module load nvidia-hpc-sdk/22.11-cuda11.8 
#	NVIDIA-HPC-SDK 21.9 with CUDA-11.0 and OpenMPI-4.0.5 loaded
# [ggb92-axf03@dgk328 ~]$ 


