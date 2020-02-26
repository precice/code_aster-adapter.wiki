Now that you have [Code_Aster](https://github.com/precice/code_aster-adapter/wiki/Installation-instructions-for-Code_Aster), [preCICE](https://github.com/precice/precice), the [preCICE Python bindings](https://github.com/precice/python-bindings), and the [Code_Aster adapter](https://github.com/precice/code_aster-adapter/wiki/Code_Aster-Adapter-Installation-Instructions) up and running, it is time to run our first coupling tutorial. In this tutorial we will simulate flow over a heated plate with a fluid and a solid solver. We will use Code_Aster for solving the heat transfer in the solid domain, and OpenFOAM for solving the heat transfer in the fluid domain. Therefore, please also install [OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Notes-on-OpenFOAM) and the [openfoam-adapter](https://github.com/precice/openfoam-adapter/wiki/Building) before continuing with this tutorial.

This tutorial is meant to also give some insight in the workflows of Code_Aster and preCICE. For those who wish to get a quick coupling working, please jump to [Quick Tutorial](#Quick-Tutorial).

## Case Description

The setup for this tutorial is identical to the flow over [heated plate using OpenFOAM](https://github.com/precice/openfoam-adapter/wiki/Tutorial-for-CHT:-Flow-over-a-heated-plate#case-setup). In  this tutorial OpenFOAM is used as the solver for the fluid domain, and Code-Aster is the solver for the solid domain.

## Required Files
You can find the tutorial files in the tutorial repository (**TODO:** Move case and add link).
This directory contains, among others, the following files:

* `solid.astk`: In a Code_Aster case, there is always an export file that links all the separate case files, specifying their functionality and their location. The export file also sets additional, system-dependent variables therefore it must be generated from `solid.astk`. The export file is to be generated from the `solid.astk` file, which can be done in ASTK as described below.

* `solid.mmed`: This is the file that contains the mesh of the solid domain for Code_Aster. It can be opened and adapted with [Salome Meca](https://www.code-aster.org/spip.php?article303).

Code_Aster works with _command files_, which are the basis of every simulation case. The command files define the problem, the boundary conditions, the mesh that is used, and more parameters. In the Code_Aster-Adapter, we use three command files:

* `adapter.comm`: This is the main command file of a Code_Aster coupling. Code_Aster starts at this command file, which wraps the solver call in a loop and triggers the coupling operations. Through the INCLUDE command, invoked at the beginning, the other command files are included. This file is part of the [Code_Aster adapter](https://github.com/precice/code_aster-adapter/wiki/Code_Aster-Adapter-Installation-Instructions).

* `def.comm`: The test-case is defined in this command file. It is in charge of setting the mesh, model, materials, initial and boundary conditions. This file is case specific and is found in the tutorial repository (**TODO:** Move case and add link).

* `config.comm`: This file is used to configure the coupling. This file is part of the [Code_Aster adapter](https://github.com/precice/code_aster-adapter/wiki/Code_Aster-Adapter-Installation-Instructions)


Additionally, the following files are created when the coupling is run:

* `solid.mess`: An output (message) file, which contains the Code_Aster log of a run.

* `solid.rmed`: This file is the 'result mesh' file, and has the same format as the mesh file `solid.mmed`. It contains the result of the solid domain after a run, and can be opened with [Salome Meca](https://www.code-aster.org/spip.php?article303).

## Configuration

### Generating the Export file

The `solid.export` file that is included in the tutorial needs to be configured for your local system. You can generate this file using ASTK:
1. Start `astk` from your terminal.
2. Click "File > Open..." and select the file `solid/solid.astk`.
3. In the Base path field, set the path to your `solid/` directory.
4. Select under `D` (input) the files `adapter.comm`, `solid.mmed`, `config.comm`, `def.comm`. Select under `R` (output) the files `solid.mess`, `solid.rmed`, `solid.resu`.
5. For the `.comm` files, make sure that `adapter.comm` is assigned to `UNIT=1`, `def.comm` is assigned to `UNIT=91`, and `config.comm` has `UNIT=90`. The `adapter.comm` is the command file that comes with the [Code_Aster adapter](Code_Aster-Adapter-Installation-Instructions). For the rest of the files, ASTK will give the default UNIT values. Make sure that these correspond to the values in the image below. Lastly, make sure that in ASTK, the `nodebug` mode is selected.
6. Lastly, add a new field of type "repe", by pressing the "add page" button on the right. In this field add the folder `REPE_OUT` located in the solid folder as shown in the image below. Consequentially create this folder on your system inside the solid folder. This `REPE_OUT` folder will hold the `rmed` output files of Code_Aster.
7. Now that you have updated the `solid.astk` file, save and export it.
8. Click "Run" to generate the rest of the files. You can then quit ASTK.

![ASTK configuration](https://github.com/precice/code_aster-adapter/wiki/images/astk-settings-2.png)

### Adjusting the adapter configuration file

Before you can run the test-case, you need an additional change: In `config.comm`, change the `base-path` in line 2 to the path of the tutorial folder on your local system. For example:
   ```
   {'base-path': '/home/tester/code_aster-adapter/tutorials/buoyantSimpleFoam-aster',
   ```

## Running the coupled simulation

Everything is now set for your first OpenFOAM-Code_Aster coupling. Run `runFluid.sh` and `runSolid.sh` in two separate terminals to start the coupled simulation.

The `runFluid.sh` prepares and runs the OpenFOAM case, as described in the respective [OpenFOAM-OpenFOAM tutorial](https://github.com/precice/openfoam-adapter/wiki/Running-the-simulation). The `runSolid.sh` scripts starts Code_Aster:
```
as_run --run solid/solid.export
```

## Post-processing
There are two methods to visualize the results for Code_Aster:
* Salome-Meca is a intergated graphical interface which also offers a post-processing unit called ParaViS. The nice thing about ParaViS, is that it can open both the results of OpenFOAM and Code-Aster at the same time. It can be downloaded from [code-aster.org](https://www.code-aster.org/spip.php?article303). Please make sure to have salome-meca 2018 or newer, otherwise the med files cannot be opened. Before installing Salome-Meca, please make sure that the environment on your system uses python 2.7 (see issue [here](https://code-aster.org/forum2/viewtopic.php?id=23294)).
* GMSH is a stand-alone visualization tool that can open files of `med` format. It can be installed [here](http://gmsh.info/). Please make sure to get a version that is compatible with med 4.0 (e.g. GMSH 4.5.2).

## Using Paravis

Firstly, please toggle the ParaViS view in Salome-Meca by selecting the icon in the top of the screen. For visualizing the results of the fluid solver, go to `file -> Open ParaView File` and select `Fluid.OpenFOAM`. If you're asked to choose a reader, please select "OpenFOAMReader" and press press apply to visualize the result. For visualizing the result of the solid solver, again press `Open ParaView File` and select the `output-..rmed` group. Again press apply to visualize the result. After setting the temperature scale for both domains to 300-310 K, the following result is given for timestep 200.

![ParaViS Post-processing](https://github.com/precice/code_aster-adapter/wiki/images/Post-processing.png)

## Quick Tutorial

Clone this repository, and generate a `solid.export` file by exporting the `solid.astk` file as an export file in ASTK. Then open two terminals and navigate to the `buoyantSimpleFoam-aster/` folder. In here run `./runSolid.sh` in one terminal, and `./runFluid.sh` in the second terminal.
