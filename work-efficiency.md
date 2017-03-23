**ofLocal23xOpt** :   

**Reconstruction and decomposition is so long**  
tutorial/pimpleFoam/channel395 (don't need to define latestTime in controDict)  
```bash
$ reconstructPar -latestTime [v]
$ reconstructPar -time '20'  [v]
$ reconstructPar -time '0:20' [v]
$ decomposePar -force -latestTime [v]
$ decomposePar -force -time '4:8' [v]
```
Or after -time we can specifiy time directory like this ':10,20,40:70,1000:'  

For the Cuve case, it takes ~10 min for a 12-processor-case to be decomposed. -latestTime does not work. Need to use
```bash
$ decomposePar -force -time '0.04'
```

