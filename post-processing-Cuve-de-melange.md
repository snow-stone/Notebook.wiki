May need no more sample the surface. Neither using the functionObject (which didn't produce even the repository test/Cuve_LMFA-SISM.Opt.smalldT) nor using paraview to do this.

some pages on cfd-forum may be useful.

Since the rotating domain is actually within r*=0.467 :
0. Use paraview to do the plot over line 
1. sample first the static domain at r*=0.6 for one time step
2. do a sampling of static points at r*=0.34 at rotating domain and see what happens for one time step
3. make the sampling post-processing rather than runtime functionObjects or check if the function objects are also runTime modifiable so that we can write the dictionary at runTime corresponding at plane VP0 or maybe we can read the dictionary from some file to automatise the procedure.