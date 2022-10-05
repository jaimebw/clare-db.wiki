# decomposePar: An "even" simpler tutorial
decomposePar is an utility created by OpenFoam to parallelize tasks. It has a couple of ways of doing this,
depending on what you are interested. In this tutorial, the SIMPLE way will be explained. For a bettere reference, you may read the [manual](https://doc.cfd.direct/openfoam/user-guide-v9/running-applications-parallel).

## The "simple" method
The simple method works by decomposing the domain in simple geometric splits. The split is done by direction. 
The next snippet of code shows a trivial implementation.
```cpp
numberOfSubdomains 16; \\ uses 16 threads
method simple; \\ the simple method

simpleCoeffs
{
  n (4 4 1); \\ divides the space following the next schema
              \\ 4 division in X, 4 divison in Y, 1 division in Z. Therefore, 16 parts.
}

```

You may also use the hierarchical method which does the same but you can change the order of coordinates. More info in the manual.

## How to run it
You have to create the next file inside your ```system```dir called ```decomposeParDict```:
```cpp
/*--------------------------------*- C++ -*----------------------------------*\
| =========                 |                                                 |
| \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox           |
|  \\    /   O peration     | Version:  v2206                                 |
|   \\  /    A nd           | Website:  www.openfoam.com                      |
|    \\/     M anipulation  |                                                 |
\*---------------------------------------------------------------------------*/
FoamFile
{
    version     2.0;
    format      ascii;
    class       dictionary;
    object      decomposeParDict;
}
// * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //

numberOfSubdomains XX;

method      simple;

simpleCoeffs
{
    n       ( A B C );
}


// ************************************************************************* //

```
In order to run the simulation in parallel, you need to add the next lines to run your ```Allrun``` after the meshing utilities.
```bash
XX=$(A*B*C)
mpiexec -np $XX $application -parallel
```

