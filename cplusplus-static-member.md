cplusplus.com class(II) static members  
static member must be intilized outside the class to avoid mulitple definition.  
code available
Objective : to explain `vsType(Zero)` where Zero is static in **page** cplusplus in OpenFOAM **Examples: Class Vector**  

inheritage - constructor - static  
[cplusplus](http://www.cplusplus.com/doc/tutorial/templates/)
Ex work/c++/static/staticFieldsInherited.C
Static members can be taken as "class members" because every objects of the same class share the same static member. Whereas non-static members are "object members" because each object posses its own non-static member.

If father class is abstract (cannot be instantiated), its derived classes objects will or will not call the father constructor (if there is no override of constructor in child classes)?