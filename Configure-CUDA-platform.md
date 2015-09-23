

* Add CUDA and OpenMM to path (add to `.bashrc`):

        export LD_LIBRARY_PATH="/usr/local/openmm/lib:/usr/local/cuda/lib64:$LD_LIBRARY_PATH"

* Find GPU number (on spinoza the Tesla is 0) no need to rerun this

        # copy samples from:
        /usr/local/cuda/
        # to home folder, cd into 1_Utilities/deviceQuery
        make run

* Set default GPU (add to `.bashrc`):

        export CUDA_VISIBLE_DEVICES="0"

* In python, set platform with:

        platform = mm.Platform.getPlatformByName('CUDA')
