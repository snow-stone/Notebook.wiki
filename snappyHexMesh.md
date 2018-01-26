# work flow

## starting point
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

