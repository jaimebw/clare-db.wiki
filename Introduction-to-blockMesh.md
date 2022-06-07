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

![Grading](https://github.com/jaimebw/clare-db/blob/main/assets/imgs/mesh_grading.png)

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
## Example code: building a cube in blockMesh

The next code builds a cubic mesh. It is recommend to fully understand this example.
```cpp
  1 /*--------------------------------*- C++ -*----------------------------------*\
  2 | =========                 |                                                 |
  3 | \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox           |
  4 |  \\    /   O peration     | Version:  v2112                                 |
  5 |   \\  /    A nd           | Website:  www.openfoam.com                      |
  6 |    \\/     M anipulation  |                                                 |
  7 \*---------------------------------------------------------------------------*/
  8 FoamFile
  9 {
 10     version     2.0;
 11     format      ascii;
 12     class       dictionary;
 13     object      blockMeshDict;
 14 }
 15
 16
 17 scale 100;
 18
 19 vertices (
 20         (0 0 0) // vertex 0
 21         (1 0 0) // vertex 1
 22         (0 1 0) //  2
 23         (1 1 0) // 3
 24         (0 0 1) // 4
 25         (1 0 1)
 26         (0 1 1)
 27         (1 1 1)// vertex 7
 28
 29 );
 30 edges
 31 ();
 32 blocks
 33 (
 34         hex (0 1 3 2  4 5 7 6) (10 10 10) simpleGrading (1 2 3)
 35 );
 36 boundary
 37 (
 38         inlet{ // entrada del flujo
 39                 type patch;
 40                 faces
 41                 (
 42                         (0 1 3 2) // regla de la mano derecha para ver la normal de la superficie
 43                 );
 44         }
 45         outlet{ // salida del flujo
 46                 type patch;
 47                 faces
 48                 (
 49                         (4 6 7 5) // regla de la mano derecha para ver la normal
 50                 );
 51         }
 52         bottom
 53         {
 54                 type symmetryPlane;
 55                 faces
 56                 (
 57                         (0 4 5 1)
 58                 );
 59         }
 60         top
 61         {
 62                 type symmetryPlane;
 63                 faces
 64                 (
 65                         (2 3 6 7)
 66                 );
 67         }
 68 );
```