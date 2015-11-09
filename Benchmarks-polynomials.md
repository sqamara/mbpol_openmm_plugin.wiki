Collecting some performance tests for polynomial evaluation.

## water-water 2-body polynomials

Ran polynomial evaluations for a dimer of water molecules, see https://github.com/paesanilab/mbpol_openmm_plugin/issues/84.

Compared a direct implementation of the polynomials (1153 terms, 31 variables) and Maple generated code.

Testing on Spinoza, Intel(R) Xeon(R) CPU E5640  @ 2.67GHz.
Maple generated code is about 2x faster for energy and more than 3x faster for energy + gradients:

```
CPU Direct no gradients
 0.161646s wall, 0.160000s user + 0.000000s system = 0.160000s CPU (99.0%)

CPU Maple no gradients
 0.097210s wall, 0.100000s user + 0.000000s system = 0.100000s CPU (102.9%)

CPU Direct
 0.837584s wall, 0.830000s user + 0.000000s system = 0.830000s CPU (99.1%)

CPU Maple
 0.255172s wall, 0.260000s user + 0.000000s system = 0.260000s CPU (101.9%)

CUDA Direct
 36.322605s wall, 31.390000s user + 4.930000s system = 36.320000s CPU (100.0%)

CUDA Maple
 23.394607s wall, 20.230000s user + 3.160000s system = 23.390000s CPU (100.0%)
```

### Repository with benchmark code

This also has the last results and is what we sent to NVIDIA:

https://github.com/paesanilab/mbpol_benchmark_polynomials

## Counting pairs and triplets

Sebastian created a script to count pairs and triplets taking into account cutoff:

```
256 Water:

cutoff periodic
pairs: 6139
triplets: 2046

cutoff non-periodic
pairs: 4270
triplets: 1400

512 Water:

cutoff periodic
pairs: 28091
triplets: 34690

cutoff non-periodic
pairs: 11013
triplets: 4445
```

gist: https://gist.github.com/sqamara/f714e69db80f48634f00
