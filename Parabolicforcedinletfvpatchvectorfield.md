Groovy or manual developpment from source code?
Groovy : have the inlet profile, can add ramdom function to this tool. But maybe tricky on taking the data downstream and rescale using only swak4Foam tools.

Doubt:  In discussion with Satish, we can merely make one more patches at downsteam at mesh level and make the real inlet and downstream patch cyclic. So the value at downstream would overide the value at the real inlet. Some modifications on cylic may just do the rescale that we want. (rescale the depth of boundary layer ? Remember a mean profile is imposed also at the inlet so rescale also the fluctuation?). Creating one patch will automatically create another, so we need a type that do the "copy" thing as if there is only one patch and flow just pass a imaginary surface.

local test on zaurak in parallel (3.0.1) crashes as I said :
~/OpenFOAM/hluo-3.0.1/run/tutorials/incompressible/icoFoam/my-cylinder-inletp
rofile_poiseuille-parabolicForcedInlet  

But it seems good with parallel run on 2.3.x Debug gives no error...
/home/lmfa/hluo/LocalSoftware/OpenFOAM/hluo-2.3.x/run/Debug-test/forcedInlet_Debug  