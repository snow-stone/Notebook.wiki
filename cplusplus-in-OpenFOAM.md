**Overloading in OpenFOAM :**  
1. Overloading of functions: same function name but different parameters are "different functions" in C++  
2. Overloading operators (ref lecture.MIT Cpp Leture 9)

The use of reference in OpenFOAM :  
1. Would like to change the variable passed in the function.
```cpp
void change(double &x){...}
```
In the function call, pass the name of an array is in fact passing a pointer variable (or its reference ?)  
2. Avoid copy of big arrays in the function.
```cpp
void checkword(const string& s){...}
```
**Inline:**  
When compiling, inlined functions will be, in the form of part of the executable, at the place of the function call so that at execuation the program need not to search for this function. This increases the size of executable but reduce the memory required.  
**Includes:**  
Normally, Class.cpp or Class.C will include Class.H. But it seems in OpenFOAM, .H includes also .C.  
**Inline and includes:**  
Take Vector.H (openFOAM-4.0) as exemple
```cpp
Class Vector
:
      public VectorSpace ...
// some lines
// then begins the constructors declaration, the inlined constructors
      inline Vector();


```
  
