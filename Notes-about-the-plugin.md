Information about the plugin for developers.

## Support

* Support for `OpenMM` is available in the forums at: https://simtk.org/forums/viewforum.php?f=161

## Notes about CUDA

* CUDA kernels are assembled and compiled at runtime, so cannot be debugged with Eclipse
* for `cuda` debugging instead of eclipse better run from the command line with `cuda-gdb`, before using `run` to execute the code, use `set cuda memcheck on` to activate boundary checking in the kernel code, very useful to identify bugs.

## Build inside a conda environment

Requirements:

    conda create -n mbpol anaconda==2.4 python==3.5 gcc cmake swig=3.0.7 openmm
