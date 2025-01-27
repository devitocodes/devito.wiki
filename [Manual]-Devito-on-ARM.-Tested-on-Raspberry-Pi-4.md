Playing on RPi4  Cortex-A72

Single-node:

```bash
export OMP_NUM_THREADS=4
export DEVITO_ARCH=arm
export DEVITO_LANGUAGE=openmp
export DEVITO_LOGGING=DEBUG
python examples/seismic/acoustic/acoustic_example.py -d 1024 1024 1024 --tn 512 -so 12 -a aggressive
```