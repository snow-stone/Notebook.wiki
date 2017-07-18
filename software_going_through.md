**Preprocessing part**  

Converters:
Geometrie -> stl : http://www.3dtransform.com/

CAO :  
1. freecad (some trouble with conge)
2. dependant of Martin Buisson (he create the *.igs)

Mesh : 
1. blockMesh (very easy to make mistakes, learned macro language *m4* to generate blockMeshDict more compactly)
2. gmesh
3. Salome (Can output a histogram of cell size)
4. Ansys (Good mesh generator according to ZiHan. But too complicated to get it quickly)
5. **Pointwise** V17.3R5 (very nice tool but OpenFOAM just don't work the mesh created. How to improve quality?)
6. SnappyHexMesh (too tricky to get the right *.stl. What do I mean the right *.stl? The files provided by David Mas has also differenct "solid block" of the surface geometry: In the case of T, it's COND (wall), A, B, C (three entries/exits). I tried freecad and salome. Cannot do. Neither pointwise. Found almost nothing on internet for this *.stl file decomposition. Martin's software cannot do either. He can name it but when exporting as *.stl cannot do. 
David Mas has quick response : Visual-CFD can do this...)  
**Maouchi masters this and he gives some advice**  
a) He created a 3D *.stl and cut it by blockMesh (background mesh for snappy) to form a plaque (still 3D) but small in one dimension. **surfaceFeatureExtract** will convert the *.stl to *.eMesh. And He had two *.stl which can be clued together to form a complete 3D geometry. He generated the *.stl from equation of the airfoil by matlab. He went through the program (writing in stl format the triangles) for the whole airfoil and divided the loop into two part forming upperPart.stl and lowerPart.stl. Then he put the point **outside** the airfoil and generate a rectangular domain with both inlet and outlet with infinite boundary conditions. The mesh is between the rectangle and the airfoil (upperPart and lowerPart). So in the 0/U and 0/p, he had "upperPart.*" and "lowerPart.*" with quotation on indicating files not normal patch names.
b) how to specify the boundary name in 0/U and 0/p for the surfaces of *.stl ? If the file is named upperBody.stl, at the place where we will generally put a patch name we write this : "upperBody.*" with quotation.
7. simflow [Satria proposed to try this, but again, *.stl problem. He gave me his example of snappyHexMesh, but he only got one solid block. How did he specify the differenct BC condition on different surface if he only got one solid block in *.stl?] [New tutorial for simflow](https://sim-flow.com/docs/3.1/tutorials:howto:start)
8. Visual-CFD (future)
9. Fluent (tried with very simple settings on tetraedre mesh, diverges. Bad quality)

**Processing part**  
1. OpenFOAM
2. simflow (snappyHexMesh get some errors, need to retry) 
3. Fluent (Vigon has fluent case, can run at the salle d'information I11 a cote.)

**post-processing**
1. paraview (4.4.0 on visu can read no-reconstrutPar case (Case Type: Decomposed Case) !! YES.)

**Compilation mess**  
1. OpenFOAM ThirdParty swak4Foam (more or less managed to do: precompiled, local install, Debug build)
2. Foam-extend (not yet succeed)
2. MPI library : MPI_intel & traceAnalyser, OpenMPI, Mpich & MPE & jumpshot (Sure on the libary compiling and setting, not sure on visualization tools)

**IDE**  
1. Eclipse ptp neon.1 (both on windows and linux)


**Maybe Mesh**
enGrid [enGrid *.stl](https://github.com/enGits/engrid/wiki/Complete-Mesh-for-a-damper-in-a-duct-%28starting-from-an-STL-geometry%29)  
foamyHexMesh [OpenFOAM_accumulation](https://github.com/snow-stone/Notebook/wiki/OpenFOAM_accumulation)