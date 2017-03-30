**Preprocessing part**  
CAO :  
0. freecad (some trouble with conge)
1. dependant of Martin Buisson (he create the *.igs)

Mesh : 
0. blockMesh (very easy to make mistakes, learned macro language *m4* to generate blockMeshDict more compactly)
1. gmesh
2. Salome
3. Ansys
4. Pointwise
5. SnappyHexMesh (too tricky to get the right *.stl. What do I mean the right *.stl? The files provided by David Mas has also differenct blocks/parts of the surface geometry: In the case of T, it's COND (wall), A, B, C (three entries/exits). I tried freecad and salome. Cannot do. Neither pointwise. Found almost nothing on internet for this *.stl file decomposition. Martin's software cannot do either. He can name it but when exporting as *.stl cannot do. 
David Mas has quick response : Visual-CFD can do this...)
6. simflow
7. Visual-CFD (future)

**Processing part**  
1. OpenFOAM
2. simflow (snappyHexMesh get some errors, need to retry)
3. Fluent (Vigon has fluent case, can run at the salle d'information I11 a cote.)

**post-processing**
1. paraview (higher version 5+ can read no-reconstrutPar case !! Try)

**Compilation mess**  
1. OpenFOAM ThirdParty swak4Foam (more or less managed to do)
2. MPI_intel & traceAnalyser
3. OpenMPI
4. Mpich & MPE & jumpshot

**IDE**  
1. Eclipse (both on windows and linux)
