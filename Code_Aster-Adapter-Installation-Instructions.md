#### Prerequisites
First you need to install [PreCICE](https://github.com/precice/precice/wiki), [OpenFOAM](https://openfoam.org/version/5-0/), the [OpenFOAM adapter](https://github.com/precice/openfoam-adapter/wiki/Building) and [Code_Aster](https://github.com/precice/code_aster-adapter/wiki/Installation-instructions-for-Code_Aster). Currently the adapter supports PreCICE v4.1, OpenFOAM 5 and Code_Aster v14.4. 

#### Getting the Code_Aster adapter
Please download, or clone the repository from the [Github repository](https://github.com/precice/code_aster-adapter). Before the adapter can be used, you have to follow the following steps:

* Place adapter.py in the Code_Aster directory under `Code_Aster-14.4/14.4/lib/aster/Execution`. In this folder, the python files for executing a Code_Aster run are plased.
* In solid/solid.export change the paths in lines 38 to 44 respectively to your local system. Make sure to leave the codes after the paths (e.g. D 20, R 6, etc.).
* In config.comm change the base-path in line 2 to the path of the tutorial folder on your local system.

Now you're set to run the flow-over-plate CHT [tutorial](https://github.com/precice/code_aster-adapter/wiki/Flow-over-plate-Code_Aster-Tutorial).
