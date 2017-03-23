**ofLocal23xOpt** :   

**Reconstruction and decomposition is so long**  
Utility : distrubutePar is not recommended. Tried => errors. So use the standard decomposePar or reconstructPar
Example : tutorial/pimpleFoam/channel395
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

