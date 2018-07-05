## foamToVTK
Useful for first-topoSet-then-paraview   
output format is like `*_1.vtk` or `_2000.vtk` where the number is the time step number

## wmake
wmake 有时候对于也许嵌套比较深的代码modification就忽略掉了.因此我遇到了改OpenFOAM/db/functionObjects/IOOutputFilter/IOOutputFilter.C而试图wmake更新`lOpenFOAM`直接给我说up to date.   
=>   
删掉离代码最近的`*.o`此例为`rm OpenFOAM/Make/linux64GccDPOpt/global.o`，然后wmake.但这样还不够，要让utility sample重新链接一次`lOpenFOAM`，所以到utility的目录再wmake.这样sample里面关于`IOOutputFilter`的部分就被修改了.   
小结：   
1. 可执行二进制文件和库函数(`lOpenFOAM`)之间不是runTime链接，需要手动连接.   
2. OpenFOAM把`lOpenFOAM`这个大型库分了好几个层级的好处是如果只改了一小部分代码，把相应的`*.o`删掉重编译就好.   

问题来了，如何找到我改的代码对应`Make/linux64GccDPOpt`里面哪一个`*.o`呢？   
=>   
目前解决方法是：第一次动源码的时候输出信息里面有某个`*.o`被重新编译。但不知道这个是否靠谱。问题在于忘了怎么办……
### 使用说明
```bash
  lib               build statically linked archive lib (.a)   
  libo              build statically linked lib (.o)   
  libso             build dynamically linked lib (.so)
```
### Make/options
Make/options里面允许使用变量
```bash
LIB_USER_SRC=/home/$USER/OpenFOAM/$USER-2.3.1/src
EXE_INC = \
    -I$(LIB_SRC)/finiteVolume/lnInclude  \
    -I$(LIB_SRC)/meshTools/lnInclude \
    -I$(LIB_USER_SRC)/viscoelastic/viscoelasticFluidFoam-1.0-OpenFOAM-2.1.x/src/transportModels/viscoelastic/lnInclude

EXE_LIBS = \
    -lfiniteVolume \
    -lmeshTools \
    -L$(WM_PROJECT_USER_DIR)/platforms/$(WM_OPTIONS)/lib -lviscoelasticTransportModels
```

## Tips
### controlDict
可以在runTime把输出间隔改成(runTime;0.2s)<-(timeStep;20)
### utility
#### sample
想要在controlDict里面实现对line sampling，能够做到但是无法控制输出间隔，默认每个时间步长都输出，这样数据量太大
退而求其次用 sample -dict system/sampleDict 来做后处理
#### probes
probes可以跟controlDict独立，用`#include`即可
写点的坐标不能加`+`号

1. 使用fieldAverage时一定要小心，可能会override controlDict里面的输出间隔(每一步都输出就坑了)
2. paraview 读OF流场的时候，读的是文件里面的name: 150.4/UMean 其中 UMean文件里 `object U_mean;` 在paraview里面便是 U_mean
3. reconstructPar 是将 processor*/[timeDir] 所有时间“目录名”重组.即：将目录名写入到了重组后的`U`文件里`location`，而不是将原流场文件`U`中的`location`写入到重组的`U`对应的`location`中.简单的来说，如果输出时间出现奇葩的"150.39999999438047"而不是"150.4"时，修改decompose之后的目录名可以不仅可以使得时间目录们清爽，而且重组之后还会保持同样的目录名（不仅是目录名，这时流场文件会被认为是"local 150.4;"而被复制到重组的流场文件中了）
4. sampleDict里面虽然"cell"比"cellPoint"准确，实际上当网格分布不均匀的时候，用"cell"选择某个分辨率下可能会看起来有很多锯齿，如何抗锯齿？在同样分辨率下用"cellPoint".问题又来了，"cell"是准确的值，如果"cellPoint"差得不大多的话还成，要么就用python的库函数来光顺原始data("cell" data).

## building a simplest base case for openfoam postProcessing : TurbulentKineticEnergy -time '100:200'
0. From nothing
1. system/controlDict
2. No times selected => `mkdir 100` (only a directory, no real data needed) => Cannot find file "points" in directory "polyMesh" in times 100 down to constant => cp -r some_where/polyMesh constant/polyMesh
3. asking for system/fvSchemes and system/fvSolution
4. `TurbulentKineticEnergy` running now with error of course because there's no real data in `100` or anywhere. But the task is completed in the sense that this is the minimum amount of file openfoam will ask for when a `simple but typical postProcessing program` is being executed.

## mapfields
粗网格往细网格映射(consistent)，可以先把细网格的时间目录删掉然后（就是耗时有点长）:
```bash
$ mapFields source_dir -consistent -sourceTime '105.4' -fields '(U p)'
```

## OF version LocalInstall-2.3.x on Newton
 
### OpenFOAM output format
Well, when I was swithing binary compressed to ascii uncompressed (Cuve64sism-output240) I wasn't getting any trouble from time step 2.1. Well, when doing the opposite (Cuve64sism_New0) I got job.42198.err. So I will take the data at 2.1 and continue to use binary compressed to be consistent.

### functionObjects at runTime
There must only be one functionObject in controDict and only one ! Made two functionObjects, one probe one at the end of controDict "karlman filter mean and forces" in which forces are good from the beginning (And U_KalmanFilterMean is also working). The one with probe (no name of dir is specified though in the dict, so maybe this is a mistake). But after modifying it the Hi_probes is not created. Move it in the body of the running functionObject body (the one with previous two), the Hi_probes is immediately created at runTime !  
That one with `# include some dict` is not working. Try Maybe `#include` because normally there is no space before *include*

### Constraint : Reconstruction and decomposition takes so long (As Satish indicated)
Utility : *distributePar* (expecting to be able to run in parallel) is not good. Tried => errors. So use the standard *decomposePar* or *reconstructPar* (in serial)  
Example : tutorial/pimpleFoam/channel395  
Flag : -time (to specify time step), -lastTime (last time step), -force (remove processor* and redo the decomposePar), -fields (do not decompose the geometry/so leave the processor* dirs as they are. Just decompose the fields)
Usage   :   
```bash
#don't need to define latestTime in controDict
$ reconstructPar -latestTime [v]
$ reconstructPar -time '20'  [v]
$ reconstructPar -time '0:20' [v]
$ decomposePar -force -latestTime [v]
$ decomposePar -force -time '4:8' [v]
$ decomposePar -fields -time '1' [v]
```
Or after -time we can specifiy time directory like this ':10,20,40:70,1000:'  

For the Cuve case : It takes ~10 min for a 12-processor-case to be decomposed and ~7 min for 64-processor-case.
Usage    :  
```bash
#-latestTime does not work
$ decomposePar -force -time '0.04'
$ reconstructPar -time '0.18'
```
### mapFields for averaging:  
Utility : mapFields  
Cuve case has blades or solids occupying space where there is no velocity. Satish applied mapFields to map the field data from the calculated case to a mesh without blades. So after mapping we will find out that where there was blades, the velocity will be zero.  
Usage : **now only for serial run and I am testing if it works!!**  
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
Better submit the job via sbatch. For partition test, the memory for each cpu is by defaut 1GB which is not enough for this mapFields.  
Solution : #SBATCH --mem-per-cpu=4000 to specify 4GB memory for each cpu.  
How to check if the job is running and its status ?  
Solution : when the job is running on for example newton-t-35, do `ssh newton-t-35` and `htop`. See that jobs are distributed by the `mpirun` to multiple `mapFields`.  

Note: mapFields sourceDir -consistent may not work because of the existence of the time dir we are trying to map in the targetDir. OpenFOAM will just throw an Error
```bash
// * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //
Source: "../OpenFOAM_setup" ""
Target: "/home/hluo/Downloads/lesituu/channel_flow_data" "M2"

Create databases as time
Case   : ../OpenFOAM_setup
nProcs : 1

Source time: 95000
Target time: 95000

Create meshes

Source mesh size: 135000	Target mesh size: 1080000


Consistently creating and mapping fields for time 95000

Creating mesh-to-mesh addressing for region0 and region0 regions using cellVolumeWeight
    Overlap volume: 36
Creating AMI between source patch bottomWall and target patch bottomWall using faceAreaWeightAMI
    AMI: Creating addressing and weights between 2700 source faces and 10800 target faces
    AMI: Patch source sum(weights) min/max/average = 1, 1, 1
    AMI: Patch target sum(weights) min/max/average = 1, 1, 1
Creating AMI between source patch topWall and target patch topWall using faceAreaWeightAMI
    AMI: Creating addressing and weights between 2700 source faces and 10800 target faces
    AMI: Patch source sum(weights) min/max/average = 1, 1, 1
    AMI: Patch target sum(weights) min/max/average = 1, 1, 1
    interpolating p       # actually in the process of the interpolation already. OOps ...


--> FOAM FATAL IO ERROR: 
size 135000 is not equal to the given value of 1080000  # telling you that size is not consistent and telling you which file is not consistent.

file: /home/hluo/Downloads/lesituu/channel_flow_data/M2/95000/p from line 18 to line 135066.

    From function Field<Type>::Field(const word& keyword, const dictionary&, const label)
    in file /home/hluo/.local/easybuild/software/OpenFOAM/2.3.1-foss-2016a/OpenFOAM-2.3.1/src/OpenFOAM/lnInclude/Field.C at line 292.

FOAM exiting
```