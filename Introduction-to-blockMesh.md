# MAY CHANGE A LOT IN THE FUTURE
# blockMesh: A simple tutorial
blockMesh is the utility of OpenFoam for creating parametric meshes. 

[Video tutorial](https://www.youtube.com/watch?v=Ds0eK1wXMks&ab_channel=J%C3%B3zsefNagy)

[Example of a cube with blockMesh]()
## Writting control dicts
### Scale
* ```scale```: scales the coordinates of the vertices by the scale value. BlockMesh coordinates are in mm by default. Ei: ```scale 0.001``` : the coordinates are multiplied by 0.001
### Vertices
* ```vertices```: generates the vertex on the coordinates. The example is shown below:

```
vertices (
	(0 0 0) // vertex 0
	(0 1 0) // vertex 1
	(1 0 0) // ....
	(1 1 0)
	(0 0 1)
	(0 1 1)
	(1 0 1)
	(1 1 1)// vertex 7
);
```
### Edges
* ```edges```: each edge joins two vertex points. It is assumend to be straing by defaultf. It is possible to define other types of edges:
	* ```arc```: circular arc -> single interpolation point
	* ```simpleSpline```: spline curve -> List of interpolations points
	* ```polyLine```: set of lines -> List of interpolation points
	* ```poluSplune```:set of splines -> List of interpolation points
	* ```line```: Strating line
Some examples of usage of the ```arc``` command:
```
edges
(
	arc 1 5 (1.1 0.0 0.5) \\ Declares the arc from vertex 1 to 5 
);
```
This list will be normally empty if you just want regular lines to be united.
### Blocks
* ```blocks```: each block definition is a compound entry consisting of:
	* List of vertex labels: the shape is always ```hex``` 
	* Vector with the number of cells required in each direction: creates the number of cells in each ```x1,x2,x3``` 
	* Type and list of cell expansion ratio:
		* The cell expansion ratio enables the mesh to be graded or refined in specified directions. The ratio is that of width of the end cell $\delta_e$ along one edge of a block to the width of the start cell $\delta_s$ along that edge.
	![https://github.com/jaimebw/clare-db/tree/main/assets/imgs/mesh_grading.png]
Some examples can be found below:
```
blocks
(
	hex(0 1 2 3 4 5 6 7) // vertex numbers
	(10 10 10)           // number of cells in each direction
	simpleGradin (1 2 3) // cell expansion ratios
);
```
### Boundary 
Voy a tener que genear una página de esto
* ```boundary```: it is broken into patches, where each patch is in the list. Each name of the patch has its own keyword(defined by the user). The name is used as an identifier for setting the boundary conditions in the field data files. The patch is contained in a subdictionary:
	* ```type```: can be generic ```patch``` or it can have s
	* ```faces```: a list of block faces that make up the path and whose name is the user's choice. 
* blockMesh will collect faces from any boundary path that is omitted from the boundary list and add them to a default patch called ```default faces`` 
* An example is shown below:
```
boundary   // keyword
(
	inlet  // Por donde entrar el aire
	{
		type patch; // patch type for patch 0
		faces
		(
			(0 4 7 3) // block face in this pathc
		);
	}	
	outlet // Por donde sale el aire
	{
		type patch;
		faces
		(
		
			(1 2 6 5)
		);
	}
	walls
	{
		type wall;
		faces
		(
			(0 1 5 4)
			(0 3 2 1)
			(3 7 6 2)
			(4 5 6 7)
		);
	}
);
```
* Each block face needs a list of 4 vertex numbers.  The order of the vertices should be given in any that looking inside the block and starting with any vertex, the face must be traversed in a clockwise direction to define the other vertices.
* The ```cyclic``` patch in blockMesh must be specified with the ```neighbourPatch``` as shown on the snippet below:
```
left
{
	type           cyclic;
	neighbourPatch  right;
	faces          ((0 4 7 3));
}
right
{
	type           cyclic;
	neighbourPatch left;
	faces          ((1 5 6 2));
	

}
```
### project
* The ```project``` keyword is used to project vertices on cylinders or other defined geometries. An example of its usage can be found in the next snisphet.
```
geometry
{
	cylinder \\ the name you want
	{
		type searchableCylinder;
		point1 (0 -1e3 0); \\ defyne the first point of its geometry
		point2 ( 0 1e3 0 ); \\ defyne the second point of its geometry
		radius 50 \\ whatever radiues you want 
	}

}
vertices
(
	project ( 1 2 3 ) (cylinder)
	...
);

```


## Visualization of the mesh
Once the blockMesh command is executed, it is necessary to create a file in the main directory called ```the_name_you_want.foam``` to visualize the mesh with [Paraview](https://www.paraview.org/)
