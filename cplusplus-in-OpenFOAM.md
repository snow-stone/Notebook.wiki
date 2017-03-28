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
Normally, .cpp or .C will include .H. But it seems in OpenFOAM, .H includes also .C.  
**Inline and includes:**  
Take Vector.H (openFOAM-4.0) as exemple
```cpp
Class Vector
:
      public VectorSpace ...
// some lines
// then begins the constructors declaration, the inlined constructors
      inline Vector();
// more inlined constructors
// some other lines

// outside the class declaration
#include "VectorI.H"  // do the implementation of all inlined functions in "vectorI.H".
```

**Examples: Class Vector**
Vector is father class of vector(vector of scalar), labelVector, floatVector, complexVector.  
In folder vector: vector.H contains typedef
```cpp
typedef Vector<scalar> vector;
```
And in vector.C contains static members' initialization (static members need absolutely initialization and must be outside the declaration, maybe this is why they made vector.C outside the vector.H). Take a closer look at these members (inherited from VectorSpace, didn't see initialization at level VectorSpace though...), we see something like
```cpp
const Foam::vector Foam::vector::vsType::one(vector::uniform(1));
//    type         namespace::vector::vsType::one(vector::uniform(1));
//                            class name defined in vector.H     
//                                    vsType is defined in VectorSpace, inherited (as a member) by Vector thus vector
//                                            one is a function of father class
//                                                wait a minite, why referering back to vector....?? Except that uniform is recongnizable by vector
```
Here the vsType is defined by typedef so it's a type or class, but it is at the same time member of father class, so we can do things like : 
```cpp
vector::vsType::one
// son class :: father class :: father class methods. I think this is what this means.
```
Go back to Class Vector. In file VectorI.H
```cpp
template<class Cmpt>
inline Foam::Vector<Cmpt>::Vector(const Foam::zero)
:
    Vector::vsType(Zero)
{}
```
This may be confusing, there seems to be an excess use of word "Vector". But remember Vector<Cmpt> is declared as class template so if we say Class Vector we mean Class Vector<Cmpt>. And this is outside the class delcaration, we must have the **complete naming** of the class then name of function (here, Vector is a constructor, which will bear the same name "Vector", but remember it is still a templated constructor). And this templated constructor defines itself by using vsType(Zero). Hope this is a Car(data for initialization) expression.  
The Zero in parenthese is defined (eclipse finds it way to) zero.H
```cpp
// Attention, this is outside declaration class zero, so Global in the meanning of namespace Foam
// Global zero
static const zero Zero;
```
_Details_: in the call above vsType(Zero), it is not vsType(Foam::Zero), Maybe it's not necessary.  
Apart from this, we need to pay very attention to the inheritage relationship : the class VectorSpace is not exactly the same at all places because:
```cpp
// VectorSpace.H
template<class Form, class Cmpt, direction Ncmpts>
class VectorSpace
{
public:
// some lines

    //- VectorSpace type
    typedef VectorSpace<Form, Cmpt, Ncmpts> vsType;

// Vector.H
template<class Cmpt>
class Vector
:
    public VectorSpace<Vector<Cmpt>, Cmpt, 3>
{...}
```
The `Form` in the general template is replcaced by `Vector<Cmpt>` and `Ncmpts` by `3`. So the `vsType` may already changes in the scope of Vector. Its equivalence may be `VectorSpace<Vector<Cmpt>, Cmpt, 3>`. We at abstraction (here more of replacement of arguments) level.

**_Conclusion_**: vsType(Zero) is not a CarObject(data for initialization), it merely use Zero (a constructor other than data) as the Vector's constructor. But a constructor in parenthese. Maybe because it's static??

This is a CarObject(data for initilization)   
**A primitive class template instantiation example:**  
[cplusplus.com](http://www.cplusplus.com/doc/tutorial/templates/)
```cpp
template <class T>
class mypair {
    T values [2];
  public:
    mypair (T first, T second)
    {
      values[0]=first; values[1]=second;
    }
};
// Object initialization
mypair<int> myobject (115, 36);
mypair<double> myfloats (3.0, 2.18);
```
**Conclusion**: this is an object instantiation and initialization whereas above is not (nothing objects, we are at level of class templates and more specifically its constructor). _**Need to see implementation of constructors.**_

