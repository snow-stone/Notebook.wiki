-2. [find coordinates](https://www.cfd-online.com/Forums/openfoam-meshing-technical/75108-order-points-boundary-patch.html)  
-1. [RTS and bananas](http://openfoamwiki.net/index.php/OpenFOAM_guide/objectRegistry)  
0. We had two Smagorinsky Model in OpenFOAM-2.3.x : one for incompressible one for compressible. But in OpenFOAM-3.0, there is only one Smagorinsky. Reduce at least by 2 the number of source files. But **HOW?**  
1. templated constructor : vector - Vector - VectorSpace  
[Examples: Class Vector](https://github.com/snow-stone/Notebook/wiki/cplusplus-in-OpenFOAM)  
2. linked with 1, Static members - constructor 
[Static members](https://github.com/snow-stone/Notebook/wiki/cplusplus-static-member)
3. auto pointer
[autoPtr](https://github.com/snow-stone/Notebook/wiki/autoPtr-in-OpenFOAM)
4. operator return
[operator return](https://github.com/snow-stone/Notebook/wiki/cplusplus-return)
5. How do you choose between versions, like OpenFOAM-4.x and OpenFOAM-1606+ (Foam+) ?  
Tobi has an answer refering to the C++11 standard for which 4.x respects but not for 1606+.
[cfd-forum](https://www.cfd-online.com/Forums/openfoam/174109-what-differences-between-openfoam-4-0-openfoam-v1606.html)  
But, what is c++11 standard?  
[c++11](http://stackoverflow.com/questions/10363646/compiling-c11-with-g)
6. Does eclipse take typedef in to consideration? Have a test and erase the doubt from : 
[typedef cause eclipse to confuse](https://www.cfd-online.com/Forums/openfoam-programming-development/126736-openfoam-2-x-eclipse-kepler.html)
7. Learn C++ [French web site C++](https://openclassrooms.com/courses/programmez-avec-le-langage-c)
8. Basic on C++ (less systematic than 7) [c++](http://www.site.uottawa.ca/~lucia/courses/2131-05/labs/Lab3/)