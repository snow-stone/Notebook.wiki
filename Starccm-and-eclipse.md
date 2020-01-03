StarCCM

## convert to foam
Install [ccm26ToFoam](https://github.com/wyldckat/localCCM26ToFOAM#Using_Git)   
Test : tested Dai's grid. Without problem.
```bash
$ ccm26ToFoam *.ccm
```
Astonishing that neither `star3ToFoam` or `star4ToFoam` works.

## after converting the mesh
If want to run in parallel, need to modify the 0/cellType for good boundary names to be able to perform `decomposePar`



Eclipse

# setting eclipse for openfoam

## Why doing this  
### Eclipse and git for versionized developpment of Cplusplus
Background : Martin Buisson develops python code with eclipse java developpment IDE and svn (eclipse marketplace plugin) and Sourcescup (git equivalence of CNRS) to store code at cloud. The versionization is done by clicking on a button on eclipse.  
My need : the same thing for eclipse with gitlab at labo (or the same as Martin) due to confidentiality.  
Counsel  :  Ask Laurent (done).  
Constraints : Eclipse is good but still not perfect for openfoam developping (the code compiles but to let eclipse to "understand" the code without compiling => not evident ). So I use eclipse to navigate among the OpenFOAM code as Lionel does. Don't know if Satish use it to compile and everything.  
Problems encountered  
Problem :  Plug-in "org.eclipse.cdt.ui" was unable to instantiate class "org.eclipse.cdt.internal.ui.editor.CEditor".  
Solution :  This doesn't occur after WM_SP is set and "scalar" is resolved  
Problem :  Get crashes when using an older version workspace.  
History     :  
1. apt-get installed eclipse-cdt does not have the eclipse marketplace for installation of plugins.
2. version kepler does have marketplace but it's still old version
3. Neon.1 has a git perspective

## Install eclipse
### On windows:  
1. Download the latest gcc version from [equation](http://www.equation.com/servlet/equation.cmd?fa=fortran) and run as administrator, change the path to C:\MinGW (meaning *Minimalist GNU for windows*). May need to logout and login. Packed with OpenMP maybe but no MPI.  
2. Download JRE 8 (if eclipse neon.1) from oracle  
3. Download the eclipse package from [ptp_neon](http://download.eclipse.org/tools/ptp/updates/neon/), no need to install, just extract and run the application. Wo... JRE not set?  
4. Put the JRE at the right place (inside eclipse) as the error reported.  
5. Run application again and creat project choosing *MinGW GCC* appears as tool chain  

### On linux:  
1. Untar the eclipse package and get JRE set  
2. Get c/c++ compiler in envrionment, maybe also the MPI library  
3. Run eclipse application and choose the corresponding tool chain (compiler). From terminal? Don't run in background (just ./eclipse, not ./eclipse &).  
4. Running MPI? In run Configuration, specify "mpirun -n 4 ./a.out". Or by defaut eclipse run on one core.  

### Functionality:  
1. Zoom - ctrl shift +  
2. Create source file template - @ window - preference - code style - code templates - files - C++ Source File - New - write down the pattern (environment variable can be used) - when creating New source file in project, you can choose under "template".  

#### attention:  
1. Creating a new source file, *must enter the extension* like NewSourceFile.cpp  

## Setting Eclipse for OpenFOAM source navigation 
### Usage     :   
1.  Create project at source folder OpenFOAM-4.x-master  
2.  @ project - properties - C/C++ General, make symbols *NoRepository, WM_DP and WM_SP* to be 1 or import from $where_there_is_eclipse_package/MyProjectSettings/settings-source0.xml  
3.  @ project - C/C++ Index. Rebuild.  
4.  Go Go Go  
Attention : Delete the whole project may delete the src files too  

### Explanation :  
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

## General Usage
### Set extra compilation flags
Select a Project -> Project -> Properties -> C/C++ Build -> Settings -> Miscellaneous   
This is where you add flags like `-std=C++11`
### Run parallel app
File -> New -> C++ Project -> HelloWorldMPI -> Project -> Build -> `Error : mpicc not found`   
To fix this   
Close eclipse and load OpenMPI envrionment in terminal and invoke eclipse again.
Project -> Build -> Run : `only on processor`   
To fix this   
Run -> Run configurations -> Parallel Application -> Resources   
1. Target System Configuration : Generic OpenMPI Interactive
2. Connection Type : Local
3. Application -> Application program (executable)
-> Go back to Resources and see new options -> Basic Options -> Number of processors -> 4 -> Apply -> Run : `succeed in running in parallel`
