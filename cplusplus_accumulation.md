## sources
Good pratice [Very Nice code paste and explaination](http://www.learncpp.com/cpp-tutorial/122-virtual-functions/)
Learn C++ [French web site C++](https://openclassrooms.com/courses/programmez-avec-le-langage-c)  
Basic on C++ (less systematic than 7) [c++](http://www.site.uottawa.ca/~lucia/courses/2131-05/labs/Lab3/)

## programming tips
1. if a method needs to compute a new class object, consider using a constructor. It is the right way and proper way to do.

## built-in math functions
C++’s built-in math functions use angles in radians.

## compiling
```cpp
$ g++ main.cpp class.cpp // with both #include "class.h" in main.cpp and class.cpp

$ g++ main.cpp // with #include "class.cpp" in main.cpp and #include "class.h" in class.cpp
```
If got error like `no reference to main`, maybe there is no main in files that we try to compile. `No reference to someFunction` may also reveal that compile cannot find the corresponding someFunction in the list of includes.

## basics
use `g++` as compiler instead of `gcc` because gcc will require explicite link to c++ library : `gcc *.C -lstdc++`. "cout" is one of the function in c++ standard library. It may not be recognized using `gcc *.C`.

## upcasting & downcasting
Upcasting means to take a child type as a parent type. As inheritance says "child is a parent", child type is a parent type. However "is-a" is not symmetric in general, the following code (downcasting) won't compile : 
```cpp
Child *pChild =  &parent; // actually this won't compile
        // error: cannot convert from 'Parent *' to 'Child *'
```
However (again), C++ provides a special explicit cast called **dynamic_cast** that performs this conversion. Downcasting is the opposite of the basic object-oriented rule, which states objects of a derived class, can always be assigned to variables of a base class.  
Here is the syntax of dynamic_cast.  
```cpp
Child *p = dynamic_cast<Child *>(pParent)
/* 
    It returns the address of the object, if it can.
    It returns 0, otherwise.
*/
```
To safely use dynamic_cast
```
void f(Parent* p) {
  Child *ptr = dynamic_cast<Child*>(p);
   if(ptr) { 
    // we can safely use ptr
  } 
}
```
### Why downcasting and dynamic casting?
"The need for dynamic_cast generally arises because we want perform derived class operation on a derived class object, but we have only a pointer or reference to base." -Scott Meyers 

## functions
Functions can be members of a certain class. In that way calling the function must require `object.method`.  
Or  
Functions can, not being member of a certain class (declaration outside the class and without `class::`), take objects of certain classes as arguments and so can be used as "normal" functions in the main.

## polymorphism & virtual functions
This is also related to class inheritage. A mother class will be general and have some virtually implemented functions and son classes inherite and have its own specialized version of the function. When treating objects of son classes or say a list of son objects, it would be much better to use a mother class pointer pointing at the list of son objects (which are of different type normally cannot be put into one array, well since they all inherited from the same type and reference are always of the same type : right hand side an array of son objects' references left hand side a mother class pointer table).
```cpp
#include <iostream>
 
int main()
{
    Cat fred("Fred"), misty("Misty"), zeke("Zeke");
    Dog garbo("Garbo"), pooky("Pooky"), truffle("Truffle");
 
    // Set up an array of pointers to animals, and set those pointers to our Cat and Dog objects
    Animal *animals[] = { &fred, &garbo, &misty, &pooky, &truffle, &zeke };
    for (int iii=0; iii < 6; ++iii)
        std::cout << animals[iii]->getName() << " says " << animals[iii]->speak() << '\n';
 
    return 0;
}
```
In summary, polymorphism permits manipulation of son objects by a mother object pointer and if a function is declared virtual in mother class, then when calling from this mother object pointer (which is actually pointing at a son object, which is constructed by : constructor of the mother class; constructor of its own (having its own implementation on the virtual function)) will want to call the function of mother class only to find it virtual so it will at run time/dynamically look for its "original identity" which is in fact of son class and execute the function implemented at the very son class level.  
**In this way, son classes are sort of hided and manipulations are concentrated on mother class pointer.**

Note : In fact if a function is implemented as virtual, it will be virtual in all son classes whether it is marked as `virtual` or not. So the dynamic dispatch will trace down the inheritage tree to find its original identity for which in the following example is "c is actually an object of class C".

```cpp
class A
{
public:
    virtual const char* getName() { return "A"; }
};
 
class B: public A
{
public:
    const char* getName() { return "B"; }  // note: not virtual
};
 
class C: public B
{
public:
    const char* getName() { return "C"; } // note: not virtual
};
 
class D: public C
{
public:
    const char* getName() { return "D"; } // note: not virtual
};
 
int main()
{
    C c;
    B &rBase = c; // note: rBase is a B this time
    std::cout << rBase.getName() << '\n';
 
    return 0;
}

// execute the program will print C on the screen
// Even though B and C aren’t marked as virtual functions, A::getName() is virtual and B::getName() and C::getName() are overrides. Therefore, B::getName() and C::getName() are considered implicitly virtual.
// So getName() in B is virtual down to C, found its own identity => call getName() at level class C.
```
[code from learncpp](http://www.learncpp.com/cpp-tutorial/121-pointers-and-references-to-the-base-class-of-derived-objects/)
[code from learncpp](http://www.learncpp.com/cpp-tutorial/122-virtual-functions/)
## template
Two phases (at least) are proceeded when a compiler sees a template (two phase lookup) [compiler & template](https://stackoverflow.com/questions/4643074/why-do-i-have-to-access-template-base-class-members-through-the-this-pointer) 
### phase1 : figure out the template without knowing the template parameter `T` before any instantiation (Ex: some obvious syntax error). 
Now, the standard says that names which aren't dependent on template parameters must be resolvable in phase 1.  If (a name example) A is not a dependent name, it refers to the same thing regardless of type T. So it needs to be defined before the template is defined in order to be found and checked in phase 1. 
If A is a dependant name say A is of type T or another name T::A, compiler will check the grammar to make sure the template is not ill-formed, without requring that A must be defined before the template.
### phase2 : ...

Example to acess member of templated base class by making it dependant name using `this->`
```cpp
#include <iostream>
using namespace std;

template <typename T>
class base {

  protected:
	  int x;
};

template <typename T>
class derived : public base<T> {

  public:
	  int f() { return this->x; }
	  //int f() { return x; }
	  /*
	   $ g++ templateInheritance1.C 
	   templateInheritance1.C: In member function 'int derived<T>::f()':
	   templateInheritance1.C:16:21: error: 'x' was not declared in this scope
	       int f() { return x; }
		                        ^
	   */
};

int main() {

    derived<int> d;
    cout << d.f() << endl;

return 0;
}
```
My note is to access a base protected class (templated) member by using child class function. Need to make the member (which is inherited and to be accessed) a dependant name using `this->`. So `x` (in the following code) is dependant in child class function. In this way `x` will not be required to be *defined*. Well... it is defined in base class, but not enough for compiler.

## function main(int argc, char* argv[])
C++ can accept command-line arguments by passing it to main parameters:  
```cpp
#include <iostream> 
using namespace std;

int main(int argc, char* argv[]) { 
   cout << "argc = " << argc << endl; 
   for(int i = 0; i < argc; i++) 
      cout << "argv[" << i << "] = " << argv[i] << endl; 
   return 0; 
}
```
`argc` is the number of arguments where as `argv[i]` is a character array passed into the main (so `argv` is an array of character array).
```bash
$ g++ mainParameters.C
$ ./a.out
argc = 1
argv[0] = ./a.out
$ ./c++/a.out
argc = 1
argv[0] = ./c++/a.out
$ ./a.out -n -option
argc = 3
argv[0] = ./a.out
argv[1] = -n
argv[2] = -option

```
`argv[0]` is always the path to the executable. And `char* argv[]` can also be written as `char** argv`. You can convert `argv[i]` to other types by using functions in `<cstdlib>` : `atoi( ), atol( ), atof( ) etc`. [ascii to int, ascii to long, ascii to double]. see more [Parse Command Line](http://www.site.uottawa.ca/~lucia/courses/2131-05/labs/Lab3/CommandLineArguments.html)

## Return
### Function return:
functions can return by value or reference: 

```cpp

  175             scalarField& T0()
  176             {
  177                 return T0_;
  178             }

```

returning by reference does not mean that assignment `scalarField a = SomeObject.T0()`
will be interpreted as `scalarField object = scalarField&`. In fact **NOT AT ALL**!
Return by value or by reference is the way that the `return T0_` in the function
body passes to the expression SomeObject.T0(), that is wether or not this is done by 
copy (value) or by passing/returning its reference.

If by reference, the reference of (a priori local) T0_ must be legal and valid **AFTER** 
the return. Once the return is done. The expression `SomeObject.T0()` will have its value (of a 
scalarField type _not a scalarField& type !_) then procede to the assignment step: the value
of a scalarField assigns to a scalarField typed variable a.

### Operator return:
cplusplus.com class(II)  
it is also frequently used in operator= member functions that return objects by reference. Following with the examples on cartesian vector seen before, its operator= function could have been defined as
```cpp
CVector& CVector::operator= (const CVector& param)
{
  x=param.x;
  y=param.y;
  return *this;
}
```
I suppose operator is the same logic as function. Operator returns a CVector Object but the way it returns (from inside to ouside the operator) is by reference.

## assignment (always by value. Pointers? Value of the pointer!)
``` cpp
// example on keyword this
#include <iostream>
using namespace std;

class Dummy {
  public:
    bool isitme (Dummy& param);
};

bool Dummy::isitme (Dummy& param)
{
  if (&param == this) return true;
  else return false;
}

int main () {
  Dummy a;
  //Dummy* b = a; 
                 /* 
                   error: cannot convert 'Dummy'to 'Dummy*': 
		   Compiler don't understand "Dummy* b = a ;".
                   Even if the left hand side is a pointer variable
		   and the right hand side is a variable normally 
                   with only one adress (its own adress).
		   [syntax] You must add explicitly '&'. 
	         */
  //Dummy* b = &a; 
	         /*
		    this one is good. Pointers must be initialized 
                    with explicite adress '&' of something; [syntax]
		    the value of the right hand side &a (adress of a) 
                    is the adress of a (this evaluation do not require
                    any "Type" information, it is the absolute adress
                    of a. Whether it is assignable to b is another 
                    question and void typed pointer will be able to but
                    it is dangerous to use void typed pointer).
	         */
  //Dummy* b = new Dummy; 
		 /* 
		    At right hand side, "new" returns a pointer 
                    (variablewhose value is the adress of new instance 
                    of class Dummy) ; and '=' is a value assignement: 
                    both sides are pointers. Assigning by value of pointers
                    is assigning by adress. And there will be two pointer
                    pointing at the same adress if assignment is well done:
                    "new Dummy" and b. (the first one will be no longer
                    useful though, because when we do another "new Dummy" it
                    will be pointing another adress). Pratically new is used
                    for dynamically allocating memory. Need to "delete" after
                    use and "delete" is operator that erase a pointer variable.
		 */
  Dummy& b = a; 
		  /* 
		    [syntax] accepting reference at the left hand side with &, 
                    no need to add at right hand side the '&'. In this case b 
                    is the same instance as a, looks like something pointer. 
                    But b is no pointer (its value is not an adress). a and b 
                    are two names that compiler understands and they are names 
                    of one instance actually.

                    Similarity in functions :
		    Functions that transfer references is then defined 
                    (and declared) using explicitly '&'. When using the function, 
                    calls are always without '&' : when passing a variable into 
                    the function say f(a, b) and suppose in the delcaration we 
                    have f(&x, &y). As assignement (or pass) is always done by 
                    value. What takes place with this pass, only the pass, before
                    the function body ?
                    Here it is :
				&x = a;
				&y = b;
		    Compiler do this because it understands already "&x = a;" 
		    and someone has programmed the compiler so that the call 
                    f(a,b) is equivalent to f(&x = a, &y = b). 
		  */

  if ( b->isitme(a) )
    cout << "yes, &a is b\n";
  return 0;
}
```

## static members
cplusplus.com class(II) static members  
static member must be intilized outside the class to avoid mulitple definition.  
code available
Objective : to explain `vsType(Zero)` where Zero is static in **page** cplusplus in OpenFOAM **Examples: Class Vector**  

inheritage - constructor - static  
[cplusplus](http://www.cplusplus.com/doc/tutorial/templates/)
Ex work/c++/static/staticFieldsInherited.C
Static members can be taken as "class members" because every objects of the same class share the same static member. Whereas non-static members are "object members" because each object posses its own non-static member.

If father class is abstract (cannot be instantiated), its derived classes objects will or will not call the father constructor (if there is no override of constructor in child classes)?

## pointers
**Array name is a pointer**

after this line "=" will be regarded "is the same thing as"
```cpp
array = &array[0]
array + k = &array[k]
*array = array[0]
*(arry +k) = array[k]
```
Note: normally C and Cpp does not check if the indice is in legal range.
The following example is tested by g++ version 4.8 : 
```cpp
#include <iostream>
using namespace std;

int main(){

     int array[10];
     array[3] = 4;
     array[-2] = 2;

     cout << array[3] << endl;
     cout << array[-2] << endl; 
                  /* 
                     may crashes with memory conflict but 
                     the compiler will not say -2 is illegal
                     indice.
                  */
}
```

**Reference and pointer**
Reference is the adress of a normal variable (excluding pointers, because 
normally we do not talk a lot about pointers. Every variable has its adress,
value and type (including pointers).

Pointers are variables whose value is the adress/reference to another 
variable (pointer or not).

Why is it confusing about "reference" and "pointer"? Because reference is `&` 
of a variable and pointer is a variable.