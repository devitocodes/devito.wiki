Playing on RPi4  Cortex-A72, 8 GB of memory

Single-node:

```bash
export OMP_NUM_THREADS=4
export DEVITO_ARCH=arm
export DEVITO_LANGUAGE=openmp
export DEVITO_LOGGING=DEBUG


# Biggest benchmarks possible:
python examples/seismic/acoustic/acoustic_example.py -d 540 540 540 --tn 128 -so 4 -a aggressive
python examples/seismic/acoustic/acoustic_example.py -d 540 540 540 --tn 128 -so 8 -a aggressive
python examples/seismic/acoustic/acoustic_example.py -d 540 540 540 --tn 128 -so 12 -a aggressive

python examples/seismic/elastic/elastic_example.py -d 300 300 300 --tn 512 -so 4 -a aggressive
python examples/seismic/elastic/elastic_example.py -d 300 300 300 --tn 512 -so 8 -a aggressive
python examples/seismic/elastic/elastic_example.py -d 300 300 300 --tn 512 -so 12 -a aggressive




python examples/seismic/viscoelastic/viscoelastic_example.py -d 240 240 240 --tn 512 -so 4 -a aggressive
python examples/seismic/viscoelastic/viscoelastic_example.py -d 240 240 240 --tn 512 -so 8 -a aggressive
python examples/seismic/viscoelastic/viscoelastic_example.py -d 240 240 240 --tn 512 -so 12 -a aggressive

```