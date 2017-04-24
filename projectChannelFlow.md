Based on report *modeling of bed roughness using a geometry function and forcing terms in the momentum equations* developped for OpenFOAM-2.2.x.
1. Case modified from pimpleFoam tutorial channel395 to roughChannel.
2. Test on Zaurak and PC (consistent on two machines for both 2.x and 3.x on the issue of mapFields) **Note: 2.x channel395 used both LES but using different variables.**

Omitting step 2.1 and 2.2 **3.x**  
Standard pimpleFoam runs, but with warning on fieldAverage. So back to step 2.1 and 2.2 **2.x** => laminarTransport was not declared in this scope.#ToContinue

Following the procedure to 3.3 changeDictionary and mapFields.  
1. changeDictionary is useful but not enough for changing the boundary type of topWall. After `changeDictionary` another dictionary of topWall is added to the **0** folder. (if topWall is still fixedValue, values will be interpolated to topWall as the roughChannel topWall is in the middle of channel395.)
2. using exactly the same mapFieldsDict as in the report. As two mesh are different, there is no `-consistent` option (as a matter of fact, when adding option `-consistent` mapFields doesn't even check if there is a mapFieldsDict).`mapFields ../channel395 -sourceTime '2'` on **OF-3.0.1 maps correctly** (with smaller mesh number for both the source and targe mesh) **whereas OF-2.3.1 gives error message**.
3. For the version 3.0.1 that works, map a boundary with cyclic conditions just need half of the boundary names in `mapFieldsDict` meaning that they don't need in the dictionary all the boundaries (#Todo but adding all up is good. To verify!). But mapFields has no longer option `-fields` as did in 2.3.x. So the mapping is done only for **nut p U**.
4. mapFields' source and target has different meshes, target fields need to be uniform (Ex: to be 0). Non-uniform list are not accepted. [bug fix on version 2.3.x on year 2015](https://bugs.openfoam.org/view.php?id=1495) is not the same problem but indicates the possibility that earlier version may have problems.

**As only 3.x works with mapping. Procede with 3.x.**  
**procede with 2.x**

Step 3.4
```bash
$ g++ -std=c++11 boxes.C -o boxes // c++11 standard !
```

At the end of 3.6  
Saying that fieldAverage may not be able to do for volSymmTensorField. #Todo Good example to do write a template! Try 4.x first.

Step 3.7  
Some diffence on `fvSolution` **3.x**  
little diffence on `fvSolution` **2.x**

Step 3.10  
There's no `oneEqEddy` LESModel for 3.x as did in 2.x. Choose `kEqn` instead.
```bash
--> FOAM FATAL ERROR:
Unknown LESModel type oneEqEddy

Valid LESModel types:

9
(
DeardorffDiffStress
Smagorinsky
SpalartAllmarasDDES
SpalartAllmarasDES
SpalartAllmarasIDDES
WALE
dynamicKEqn
dynamicLagrangian
kEqn
)
```
There's no `pressureGradientExplicitSource` neither... **3.x**  
dictionary error of DarcyForchHeimer => fixed; maybe the difference between version 2.2.x and 2.3.x .
run the case with standard pimpleFoam, figuring that flow is zero everywhere => make U internalField (1 0 0) at folder 0 **2.x**

Results on Newton
1. suspect in roughChannel case. Imposing Ubar is not done. In log of channel395, there is output "pressure gradient" at each time step.