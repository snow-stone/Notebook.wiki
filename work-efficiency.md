**OF version LocalInstall-2.3.x** :   

**Constraint : Reconstruction and decomposition takes so long (As Satish indicated)**  
Utility : *distributePar* (expecting to be able to run in parallel) is not good. Tried => errors. So use the standard *decomposePar* or *reconstructPar* (in serial)  
Example : tutorial/pimpleFoam/channel395  
Flag : -time (to specify time step), -lastTime (last time step), -force (remove processor* and redo the decomposePar)
Usage   :   
```bash
#don't need to define latestTime in controDict
$ reconstructPar -latestTime [v]
$ reconstructPar -time '20'  [v]
$ reconstructPar -time '0:20' [v]
$ decomposePar -force -latestTime [v]
$ decomposePar -force -time '4:8' [v]
```
Or after -time we can specifiy time directory like this ':10,20,40:70,1000:'  

For the Cuve case : It takes ~10 min for a 12-processor-case to be decomposed and ~7 min for 64-processor-case.
Usage    :  
```bash
#-latestTime does not work
$ decomposePar -force -time '0.04'
$ reconstructPar -time '0.18'
```

**mapFields for averaging**:  
Utility : mapFields  
Cuve case has blades or solids occupying space where there is no velocity. Satish applied mapFields to map the field data from the calculated case to a mesh without blades. So after mapping we will find out that where there was blades, the velocity will be zero.  
Usage : **now only for serial run**  
```bash
$ mapFields thin/Cuve64sismC1/ -case Cuve_LMFA-SISM_noblades -noFunctionObjects -fields '(U)' -sourceTime latestTime > log.mapFields
#for short
$ mapFields $caseToBeMapped -case $obejectiveCase -noFunctionObjects -fields '(U)' -sourceTime latestTime > log.mapFields
```
If "-consistent" is added, then we will get error
```bash
$ mapFields thin/Cuve64sismC1/ -case Cuve_LMFA-SISM_noblades -sourceTime latestTime -consistent > log.mapFields


--> FOAM FATAL ERROR: 
Source patch rotwall_blade not found in target mesh. Available target patches are 
7
(
fixwall_baffle
fixwall_bottom
fixwall_shaft
fixwall_tank
fixwall_top
rotwall_hub
rotwall_shaft
)


    From function Foam::meshToMesh::meshToMesh(const polyMesh&, const polyMesh&, const interpolationMethod&, bool)
    in file meshToMeshInterpolation/meshToMesh/meshToMesh.C at line 468.

FOAM exiting
```

**Eclipse and git for versionized developpment of Cplusplus**  
Background : Martin Buisson develops python code with eclipse java developpment IDE and svn (eclipse marketplace plugin) and Sourcescup (git equivalence of CNRS) to store code at cloud. The versionization is done by clicking on a button on eclipse.  
My need : the same thing for eclipse with gitlab at labo (or the same as Martin) due to confidentiality.  
Counsel  :  Ask Laurent (done).  
Constraints : Eclipse is good but still not perfect for openfoam developping (the code compiles but to let eclipse to "understand" the code without compiling => not evident ). So I use eclipse to navigate among the OpenFOAM code as Lionel does. Don't know if Satish use it to compile and everything.  
**Problems encountered**  
Problem :  Plug-in "org.eclipse.cdt.ui" was unable to instantiate class "org.eclipse.cdt.internal.ui.editor.CEditor".  
Solution :  This doesn't occur after WM_SP is set and "scalar" is resolved  
Problem :  Get crashes when using an older version workspace.  
History     :  
1. apt-get installed eclipse-cdt does not have the eclipse marketplace for installation of plugins.
2. version kepler does have marketplace but it's still old version
Status      :
1. Java package well managed and ptp neon 1 is working (no eclipse marketplace available @ -help. How to get plugin. Find out)
2. Get VectorSpace.H with no errors  on the screen for OpenFOAM-4.x-master !   

**To do** :   
1. test this eclipse (Downloaded version is still low, try the newest release?)
3. take boundary condition part (not the solver, so no pieces of "bad includes") to a test to see if it goes bug-free.  
4. install the plugin for git (Mylyn or others?)
5. get repository on git of source code and test plugin    

**Setting Eclipse for OpenFOAM source navigation**  
Usage     :   
1.  Create project at source folder OpenFOAM-4.x-master  
2.  @ project - properties - C/C++ General, make symbols *NoRepository, WM_DP and WM_SP* to be 1 or import from $where_there_is_eclipse_package/MyProjectSettings/settings-source0.xml  
3.  @ project - C/C++ Index. Rebuild.  
4.  Go Go Go  
Attention : Delete the whole project may delete the src files too  

Explanation :  
Paths and Symbols @ project - properties - C/C++ General  
"includes" for paths of includes, useful when developping my own code while including the basic sources like *OpenFOAM/lnInclude*. But not every file is in *lnInclude*, some needs manual effort.  
"#symbols" for *NoRepository*, *WM_DP* (double precision) and *WM_SP* (for the "type scalar not resolved" problem)  
For NoRepository, if the value is well set we can click on *VectorSpace.C* to get to file *VectorSpace.C*:  
```cpp
// at the end of file VectorSpace.H
#ifdef NoRepository
    #include "VectorSpace.C"
#endif
```
Index  @ project - C/C++ Index  
Rebuild the Indexer will make eclipse to find out the dependance... though not perfect for OpenFOAM coding style)

 
**Java packages management**  
```bash
$ sudo apt-get install openjdk-8-jre
$ sudo update-alternatives --config java
There are 2 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                            Priority   Status
------------------------------------------------------------
* 0            /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/java   1071      auto mode
  1            /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/java   1071      manual mode
  2            /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java   1069      manual mode

Press enter to keep the current choice[*], or type selection number: 2
update-alternatives: using /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java to provide /usr/bin/java (java) in manual mode

$ java -version$ java -version
openjdk version "1.8.0_111"
OpenJDK Runtime Environment (build 1.8.0_111-8u111-b14-3~14.04.1-b14)
OpenJDK 64-Bit Server VM (build 25.111-b14, mixed mode)
```

**Using eclipse**  
Eclipse on windows:  
1. Download the latest gcc version from [equation](http://www.equation.com/servlet/equation.cmd?fa=fortran) and run as administrator, change the path to C:\MinGW (meaning *Minimalist GNU for windows*). May need to logout and login. Packed with OpenMP maybe but no MPI.  
2. Download JRE 8 (if eclipse neon.1) from oracle  
3. Download the eclipse package from [ptp_neon](http://download.eclipse.org/tools/ptp/updates/neon/), no need to install, just extract and run the application. Wo... JRE not set?  
4. Put the JRE at the right place (inside eclipse) as the error reported.  
5. Run application again and creat project choosing *MinGW GCC* appears as tool chain  

Eclipse on linux:  
1. Untar the eclipse package and get JRE set  
2. Get c/c++ compiler in envrionment, maybe also the MPI library  
3. Run eclipse application and choose the corresponding tool chain (compiler)  
4. Running MPI? In run Configuration, specify "mpirun -n 4 ./a.out". Or by defaut eclipse run on one core.  

Functionality:  
1. Zoom - ctrl shift +  
2. Create source file template - @ window - preference - code style - code templates - files - C++ Source File - New - write down the pattern (environment variable can be used) - when creating New source file in project, you can choose under "template".  

Tips:  
1. Creating a new source file, *must enter the extension* like NewSourceFile.cpp  