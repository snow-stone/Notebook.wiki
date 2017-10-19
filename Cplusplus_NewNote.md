## sources
[Very Nice code paste and explaination](http://www.learncpp.com/cpp-tutorial/122-virtual-functions/)   
[French web site C++](https://openclassrooms.com/courses/programmez-avec-le-langage-c)   
Basic on C++ (less systematic than 7) [c++](http://www.site.uottawa.ca/~lucia/courses/2131-05/labs/Lab3/)   
Finance example and matrix lib of C++ [Quantitative Finance](https://www.quantstart.com/articles)   

## Cpluscplus types
[TypeHiearchy](http://howardhinnant.github.io/TypeHiearchy.pdf)

## constructor
### syntax for constructor
Normally, We initialize an object of class T with `T variable(...)` or `T variable = ...`. We can also do without a variable name by `T(...)`. Like
```cpp
Point P1(3.0, 4.0);  //primitive type inside parenthesis
Point P2(5.0, 6.0);
Vector v1(P1, P2);   //non-primitive types. Of course !
Vector v2(Point(1,2), Point(3,4));  //nested constructor, inside the first parenthesis we no longer need a variable name bounded to.

Point(99,99).print(); // if Point has a method print(), this works.
```
See in [nest constructor](https://github.com/snow-stone/Notebook/wiki/Cplusplus_NewNote/_edit#version2). There is `memberObjectName(...)` but an abbreviation of `memberClassName memberObjectName(...)`. Note `memberObjectName` must be the one(s) declared in the outside-class so that compiler knows you are initializing members of the outside-class.

There are more not-very-usual ways to do like in the link [ConvertingConstructor](http://en.cppreference.com/w/cpp/language/converting_constructor). Not sure if `struct` and `class` are equivalent. More or less so.
```cpp
struct A
{
    A() { }         // converting constructor (since C++11)  
    A(int) { }      // converting constructor
    A(int, int) { } // converting constructor (since C++11)
};

// here in main()
    A a1 = 1;      // OK: copy-initialization selects A::A(int)
    A a2(2);       // OK: direct-initialization selects A::A(int)
    A a3{4, 5};    // OK: direct-list-initialization selects A::A(int, int)
    A a4 = {4, 5}; // OK: copy-list-initialization selects A::A(int, int)
    A a5 = (A)1;   // OK: explicit cast performs static_cast, direct-initialization
```
### Constructor in a classContainingClass context
Constructors "initialize" objects. **Before** the body of constructor `{}` begins, all its members have already been constructed.
#### version0
```cpp
// simplest construct nest
#include <iostream>

class A
{
public:
    A() { std::cout << "A\n"; }
};
 
class B
{
private:
    A m_a; // B contains A as a member variable
 
public:
    B() { std::cout << "B\n"; }
};
 
int main()
{
    B b;

	/*
	 *
	 *  b object is created without argument
	 *  B() is found.
	 *
	 *  what is inside B(){***} is not executed until 
	 *
	 *  the constructorB() look for data structure of
	 *  class B only to find ... An object m_a is needed
	 *
	 *  since class B knows class A's existance (by 
	 *  #include or putting in the same file) and it is
	 *  a must because we are having B containing A. 
	 *
	 *  To initialize B, we need to initialize A
	 *  since B::B() is called, compiler will look for 
	 *  A::A() and bingo.
	 *
	 *  output will be :
	 *  A
	 *  B
	 *
	 */

    return 0;
}
```
#### version1
See the difference between initialization and assignment
```cpp
#include <iostream>

class A {
private:
    int _val;

public:
    A(int v) {
        _val = v;
		std::cout<<"inside A::A(int)"<<std::endl;
    }
	A()
	{ std::cout<<
			"inside A::A()"
			<< std::endl;
	}
};

class B {
private:
    A a;

public:
    B(int v) {
        a = A(v); 
		std::cout<<"inside B::B(int) function body"<<std::endl;
    }
};

int main() {
    B b(10);

	/*
	 *  B::B(int) is called but by defaut A::A()
	 *  is called. If it doesn't exist. Compiler
	 *  throws error.
	 *
	 *  To override this defaut call to A::A()
	 *  Need to do the initialization using
	 *
	 *  "Member initialization list"
	 *
	 *  Thus:
	 *  B(int v):a(v){}
	 *
	 *  what the code above is actually doing :
	 *  1. Call B::B(int) invoking A::A()
	 *  2. if A::A() found then do "assignment" a = A(v)
	 *
	 *  output expected :
	 *  inside A::A()
	 *  inside A::A(int)
	 *  inside B::B(int) function body
	 *  
	 *  source : https://stackoverflow.com/questions/10783872/can-constructor-call-another-classs-constructor-in-c
	 */

    return 0;
}
```
#### version2
```cpp

#include <iostream>

class A {
private:
    int _val;

public:
    A(int v) {
        _val = v;
		std::cout<<"inside A::A(int)"<<std::endl;
    }

	A(){std::cout<<"inside A::A()"<<std::endl;}

};

class B {
private:
    A a;

public:
    B(int v): a(v) {  // a(v) here is abrreviation of A a(v)
		std::cout<<"inside B::B(int)"<<std::endl;
    }

};

int main() {
    B b(10);

    return 0;
}
```
