#### Prerequisites
Make sure that you have already installed [preCICE](https://github.com/precice/precice/wiki/Get-preCICE), the [preCICE Python bindings](https://github.com/precice/python-bindings), and [Code_Aster](https://github.com/precice/code_aster-adapter/wiki/Installation-instructions-for-Code_Aster). Currently the adapter supports preCICE V2.0 and Code_Aster V14.4. 

#### Get the Code_Aster adapter

1. [Download the adapter code](https://github.com/precice/code_aster-adapter/archive/master.zip) or, even better, clone the repository `https://github.com/precice/code_aster-adapter.git`
2. Place the file `cht/adapter.py` in the Code_Aster directory, under `$ASTER_ROOT/14.4/lib/aster/Execution`.

Now you are ready to run the [flow-over-plate CHT tutorial](https://github.com/precice/code_aster-adapter/wiki/Flow-over-plate-Code_Aster-Tutorial).
