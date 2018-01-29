# work flow

## prepare one single *.stl renamed by part
Why one single file ? Because I only know how to process snappyHexMesh with one single stl at hand.   
Why renamed ? Because a stl file can be easily obtained from any CAD software without naming the right surfaces (where you will have to refer to their names in snappyHexMeshDict. That's also where you will set your boundary conditions afterwards. Surface mesh should have this information : which is entry1 which is entry2 which is outlet which is the wall.). This is how I hack:   
1. _FreeCAD_ to create "fusion" of two crossing cylinders and export *.stl   
2. _simflow_ (for one cylinder I used "split" and specify a "split angle 120" and "create a single geometry". I get three parts seperated and renamed. After saving simflow project. I got one single *.stl with three parts. End of game. However didn't work with fusion of cylinders) to create "New Face Group", choose the face by "Ctrl + click" and rename them. But when they are saved, there will be several *.stl files. Which seems not bad, we just need to stitch the files except for the fact that **most of them** are binary coded. Stitching is not evident for me.
3. I said most of them, but there is one : the original one from which every thing is sperated which is human-readable. When I import this stl into _vcfd_ (software not for free!) I got two parts so I stitch them into one using text editor. How about the other stls ? File->Append->Append Options(merge with active submodel). This way the other stls are then known as "simflow_generated_STL". You can rename them in _vcfd_. After setting your snappyHexMesh options, save Project will create one single human-readable stl in constant/triSurface with all parts renamed.
4. You can then use the snappyHexMeshDict generated from _vcfd_ to start snappying !   
   
Note : I think _vcfd_ can do this alone (from CAD to the renamed stl) but I didn't figure out how...

[Using simFlow : How to separate faces from a geometry](https://help.sim-flow.com/userguide/how-to-separate-faces-from-a-geometry/)

## start snappying
```bash
$ tree
.
|-- 0
|   |-- k
|   |-- nuSgs
|   |-- nut
|   |-- omega
|   |-- p
|   `-- U
|-- constant
|   |-- LESProperties
|   |-- transportProperties

|   |-- triSurface
|   |   `-- myHandStiching.stl
|   `-- turbulenceProperties
`-- system
    |-- blockMeshDict
    |-- controlDict
    |-- fvSchemes
    |-- fvSolution
    `-- snappyHexMeshDict

4 directories, 15 files

$ blockMesh
$ tree
.
|-- 0
|   |-- k
|   |-- nuSgs
|   |-- nut
|   |-- omega
|   |-- p
|   `-- U
|-- constant
|   |-- LESProperties
|   |-- polyMesh        # background mesh is generated
|   |   |-- boundary
|   |   |-- faces
|   |   |-- neighbour
|   |   |-- owner
|   |   `-- points
|   |-- transportProperties
|   |-- triSurface
|   |   `-- myHandStiching.stl
|   `-- turbulenceProperties
`-- system
    |-- blockMeshDict
    |-- controlDict
    |-- fvSchemes
    |-- fvSolution
    |-- snappyHexMeshDict
    `-- surfaceFeatureExtractDict

5 directories, 21 files

$ surfaceFeatureExtractDict
$ tree
.
|-- 0
|   |-- k
|   |-- nuSgs
|   |-- nut
|   |-- omega
|   |-- p
|   `-- U
|-- constant
|   |-- extendedFeatureEdgeMesh  # all this directory is created
|   |   |-- myHandStiching_concaveFeaturePts.obj
|   |   |-- myHandStiching_convexFeaturePts.obj
|   |   |-- myHandStiching_edgeDirections.obj
|   |   |-- myHandStiching_edgeMesh.obj
|   |   |-- myHandStiching.extendedFeatureEdgeMesh
|   |   |-- myHandStiching_externalEdges.obj
|   |   |-- myHandStiching_flatEdges.obj
|   |   |-- myHandStiching_internalEdges.obj
|   |   |-- myHandStiching_mixedFeaturePts.obj
|   |   |-- myHandStiching_mixedFeaturePtsStructure.obj
|   |   |-- myHandStiching_multipleEdges.obj
|   |   |-- myHandStiching_openEdges.obj
|   |   `-- myHandStiching_regionEdges.obj
|   |-- LESProperties
|   |-- polyMesh
|   |   |-- boundary
|   |   |-- faces
|   |   |-- neighbour
|   |   |-- owner
|   |   `-- points
|   |-- transportProperties
|   |-- triSurface
|   |   |-- myHandStiching.eMesh  # *.eMesh is created
|   |   `-- myHandStiching.stl
|   `-- turbulenceProperties
`-- system
    |-- blockMeshDict
    |-- controlDict
    |-- fvSchemes
    |-- fvSolution
    |-- snappyHexMeshDict
    `-- surfaceFeatureExtractDict

6 directories, 35 files

$ snappyHexMesh
$ tree
.
|-- 0
|   |-- k
|   |-- nuSgs
|   |-- nut
|   |-- omega
|   |-- p
|   `-- U
|-- constant
|   |-- extendedFeatureEdgeMesh
|   |   |-- myHandStiching_concaveFeaturePts.obj
|   |   |-- myHandStiching_convexFeaturePts.obj
|   |   |-- myHandStiching_edgeDirections.obj
|   |   |-- myHandStiching_edgeMesh.obj
|   |   |-- myHandStiching.extendedFeatureEdgeMesh
|   |   |-- myHandStiching_externalEdges.obj
|   |   |-- myHandStiching_flatEdges.obj
|   |   |-- myHandStiching_internalEdges.obj
|   |   |-- myHandStiching_mixedFeaturePts.obj
|   |   |-- myHandStiching_mixedFeaturePtsStructure.obj
|   |   |-- myHandStiching_multipleEdges.obj
|   |   |-- myHandStiching_openEdges.obj
|   |   `-- myHandStiching_regionEdges.obj
|   |-- LESProperties
|   |-- polyMesh        # 8 files generated here
|   |   |-- boundary
|   |   |-- cellLevel
|   |   |-- cellZones
|   |   |-- faces
|   |   |-- faceZones
|   |   |-- level0Edge
|   |   |-- neighbour
|   |   |-- owner
|   |   |-- pointLevel
|   |   |-- points
|   |   |-- pointZones
|   |   |-- refinementHistory
|   |   `-- surfaceIndex
|   |-- transportProperties
|   |-- triSurface
|   |   |-- myHandStiching.eMesh
|   |   `-- myHandStiching.stl
|   `-- turbulenceProperties
`-- system
    |-- blockMeshDict
    |-- controlDict
    |-- fvSchemes
    |-- fvSolution
    |-- snappyHexMeshDict
    `-- surfaceFeatureExtractDict

6 directories, 43 files

```

