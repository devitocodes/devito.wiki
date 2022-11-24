First, source necessary stuff

```
source /opt/intel/oneapi/compiler/latest/env/vars.sh intel64
source /opt/intel/oneapi/mpi/latest/env/vars.sh
source /opt/intel/oneapi/itac/latest/env/vars.sh
```

By default, Trace Collector will produce a large number of files along with the .stf file, which is the primary collection database. However, Trace Collector can consolidate the entire database into a single .stf file by using the following environment variable:

Then, to include everything in one file, instead of producing several files
```
export VT_LOGFILE_FORMAT=STFSINGLE
```
To report OpenMP time as well (needs to compiler with icc)
```
export INTEL_LIBITTNOTIFY64=/opt/intel/oneapi/itac/latest/slib/libVT.so
export KMP_FORKJOIN_FRAMES_MODE=0
```

```
OMP_PLACES=threads DEVITO_LOGGING=DEBUG DEVITO_LANGUAGE=openmp DEVITO_MPI=full mpiexec.hydra -trace "libVT.so libmpi.so" -n 1 python3 examples/seismic/acoustic/acoustic_example.py -d 100 100 100 --tn 5000
```

Sources:
[1] https://docs.nersc.gov/tools/performance/itac/#capturing-openmp-behavior