**Table for Cuve de melange Newtonian run** (get blocked (x), get it run (v))  
solver : pimpleDyMFoam

| versions/compiler | intel | gcc(OpenMPI) |
| :---    |     :---:                         |          ---:                |
| 4.0.0   |                                   | OpenFOAM-Extend/4.0-manual (x), **viscoelastic solver available** |
| 3.0.0   |                                   | OpenFOAM/3.0.0-foss-2016a (v)|
| 2.3.1   | OpenFOAM/2.3.1-intel-2015a (x)    | LocalInstall-2.3.x (v) Debug & Opt |  
  
OpenFOAM/2.3.1-intel-2015a (x) is of the good version, LES model (SISM) can be compiled, but running the case at first time step. Crashes. Made UserDefinedpimpleDyMFoam to dig in and find out why.  

LocalInstall-2.3.x (v) compiles SISM, Ok for running the case. Both _Debug_ and _Opt_ are built.  

**In OpenFOAM of higher version, turbulence models are rewritten. Need adaptation.**  
OpenFOAM/3.0.0-foss-2016a (v), use Smagorinsky standard, Ok for running the case.  
OpenFOAM-Extend/4.0-manual (x), need adaptation of the case. Most important thing : in tutorials of pimpleDyMFoam Foam-extend library used in constant/dynamicMeshDict is "libfvMotionSolver.so" where as in OpenFOAM/3.0.0-foss-2016a (v) and LocalInstall-2.3.x (v) it is "libfvMotionSolvers.so". Need to pay attention.  

**Doing NOW**  
Reproduce the results: Running the post-processing scripts (mapFields, fieldAverage) and paraview plots.

**Towards Cuve de melange Non-newtonian**  
Step1. Make the moving mesh well set and use the viscoelasticfluidFoam with Smagorinsky std or DNS test of the Cuve case.  
Step2. Adaptation of the SISM LES model to OpenFOAM-Extend/4.0-manual (x)


