sism : shear improved smagorinksy
dyns : dynamic smagorinsky
kEps : k-espilon RAS model

| Queue/Model |     sism            |  dyns        |       kEps                   |  
| :---        |     :---:           |  :---:       |          ---:                |  
| thin        |Cuve64sism(0.2s ~ 24h)   |              |                              |  
| thinlong    |Cuve32sism(0.1s ~ 24h)|              |                              |  
| test        |                     | Cuve16dyns   |       Cuve16kEps         |

Obligations :  
0. validate the cases for dyns and kEps [x] and run with 32 cores.  
1. get post-processing right  
2. test redistribution to processor* folders [v] (redistributePar is complicated for 2.3.x. reconstructPar takes time, but... do not delete the data in processors, I can't re-create them from the overall time directory.) 
3. uniform all the directory naming by Cuve+numberofcoeur+Model(four letters)
4. decomposePar the last time directory in order to continue a case run.    
 
Make things clear :   
1. make a point of parabolicForcedInletFvPatchVectorField (including scalarField is not a List<scalar>)  
2. Breach the gap of LES and RAS by algebra. Basics of Smagorinsky and k-epsilon  
3. Read Satish's article and reproduce the channel flow
4. viscoelasticfluidFoam solver  
5. Dig in the problem with OpenFOAM/2.3.1-intel-2015a (x), Using UserDefinedpimpleDyMFoam  
6. Dig in and find out where in the main instantiated objects for boundary condition like "parabolicForcedInletFvPatchVectorField", what does macros do ?  