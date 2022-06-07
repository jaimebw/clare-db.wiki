## Introduction
Open Foam is an open-source CFD software that is widely used in many industries. It is made up of many different utilities that encompass everything that is necessary to run your own CFD simulations. The main "problem" of Open Foam is the steep learning curve, as it does not have a fancy interface like Fluent or other CFD applications.
In this project, Open Foam is used to obtain the behaviors of fluids around 4 digits [NACA airfoils](https://en.wikipedia.org/wiki/NACA_airfoil) in a wide parametric space.

## Tools used in the simulations
The tools used utilities are [blockMesh](https://www.openfoam.com/documentation/user-guide/4-mesh-generation-and-conversion/4.3-mesh-generation-with-the-blockmesh-utility) and [snappyHexMesh](https://www.openfoam.com/documentation/guides/latest/doc/guide-meshing-snappyhexmesh.html).
BlockMesh is in charge of creating the mesh that contains the airfoil, and positioning the airfoil's mesh inside it. snappyHexMesh creates a mesh from a geometry file (e.i: .stl or .obj). Brief tutorials of the inner workings of blockMesh and snappyHexMesh can be found in this wiki.

## Running the simulations

To run the simulations it is necessary to [install Open Foam](https://develop.openfoam.com/Development/openfoam/-/wikis/precompiled) (it is recommended to install on a Linux env). 

Then run the next commands:
```shell
mkdir -p $FOAM_RUN #creates dir for the running the simulations
cp -r $FOAM_TUTORIALS/compressible/rhoSimpleFoam/aerofoilNACA0012 # tutorial with a 2D profile
```
Next step is to navigate to the dir. The dir will have many dirs, the important ones are ```system``` and ```constant```.
```System``` contains the control dicts for the simulations and ```constant``` contains the geometry files for the simulation.
If the command: ```shell ./Allrun``` was to be executed, the simulation would start for the NACA0012 profile.
To change the .stl file, you have to navigate to ```constant/geometry/``` and put your .stl file inside the dir. Then, you would have to change the blockMeshdict inside the ```system```dir to the one you have just added.
```cpp
 50  geometry
 51 {
 52     aerofoil
 53     {
 54         type   triSurfaceMesh;
 55         file   "naca2412.stl"; \\ change this
 56     }
 57     cylinder
 58     { ...

```
## How to generate NACAXXXX .stl files
In order to ease the generation of these files, a [script](https://github.com/jaimebw/clare-db/blob/main/utils/naca4_stl_generator.py) is available inside the repository called ```naca4_stl_generator.py```. To create an stl, you just need to run the script : ```shell python3 naca4_stl_generator.py 0012 ```.


## Visualization of the mesh
Once the simulation is executed, it is necessary to create a file in the main directory called ```the_name_you_want.foam``` to visualize the mesh with [Paraview](https://www.paraview.org/)
