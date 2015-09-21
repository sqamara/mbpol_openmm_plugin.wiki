

* Add CUDA to path:

        export LD_LIBRARY_PATH="/usr/local/cuda/lib64:$LD_LIBRARY_PATH"

* Find GPU number (on spinoza the Tesla is 0) no need to rerun this

        # copy deviceQuery from:
        /usr/local/cuda/samples/1_Utilities/
        # to home folder, in that folder run
        make run

* Set default GPU

        export CUDA_VISIBLE_DEVICES="0"

* In python, set platform with:

        platform = mm.Platform.getPlatformByName('CUDA')
