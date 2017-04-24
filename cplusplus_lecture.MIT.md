**Lecture 7 Object-Oriented Programming (OOP) and Inheritance**

1. Basic ideas  
a. Encapsulation : all data is relating to objects and accessing data need its defined _interface_.  
b. Inheritance : programming by difference  
c. Polymorphism : allowing a value to be one of several types and determining at RUN-TIME which function to call based on its type.  
```cpp  
Car c("VANITY", 2003);  
Vehicle *vPtr = &c;  
vPtr->memberFuntion;
```
1). Any where you can use a `Vehicle*`, you can use a `Car*`.  
2). `vPtr->memberFunction` is of form object.memberFunction and this will call father's version of memberFunction if this `memberFunction` is not virture in father class decleration.  
3). dynamic dispatch : making memberFunction in the father class virual, a father class pointer `Vehicle*` pointing to a child object `Car c` -- `vPtr` will call the child's version of `memberFunction`.  
4). pure virtual function : a member function that has no function body, a function ends with "= 0".  
```cpp
virtual memberFunction() = 0;
```
5). abstract class : making a member function pure virtual makes a class abstract. Note that as there is no implementation of `memberFuntion` (function body is "0"), an abstract class cannot be instantiated.  
6). multiple inheritance.  

**Lecture 9 Advanced Topics I**

1. Function templates
2. class templates  
a. syntax declaring member function externally  
b. class template specialization _templateSpecialization.C_   
c. parametrize templates. Ex: specify the range of ArrayContainer by introducing an `int`parameter._parametrizeTemplate.C_  
d. defaut values can be set to template parameters _defautValueTemplate.C_. Inheriting from a parametrized template is tricky _defautValueTemplate1.C_ : OpenFOAM class _VectorSpace_  

3. STL : Standard Template Library  
a. Containers are lists, maps, queues, sets, stacks and vectors.  
b. Operations includes sequence operation, sorts, searches, merges, heap operations and min/max operatins.  
c. Most of containers provide iterators.  
4. Operator overloading. _operatorOverloading.C_  
a. list of overloadable operators.


**Lecture 10 Advanced Topics II**

enum