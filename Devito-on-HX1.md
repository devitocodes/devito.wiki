You have been granted access to the [Imperial College Research Computing Service](https://www.imperial.ac.uk/admin-services/ict/self-service/research-support/rcs/) systems.

If you have been granted access to the HPC service, please take the time to read our [Getting Started](https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/getting-started/) guide which is hosted on our [ICL RCS readthedocs site](https://icl-rcs-user-guide.readthedocs.io/).

Additional advice on using the HPC service may be found from the [main HPC user guide](https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/).

If you have been granted access to a Research Data Store project space, please take the time to read our [Research Data Store](https://icl-rcs-user-guide.readthedocs.io/en/latest/rds/) guide.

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


