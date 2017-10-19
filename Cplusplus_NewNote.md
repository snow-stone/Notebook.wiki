## sources
[Very Nice code paste and explaination](http://www.learncpp.com/cpp-tutorial/122-virtual-functions/)   
[French web site C++](https://openclassrooms.com/courses/programmez-avec-le-langage-c)   
Basic on C++ (less systematic than 7) [c++](http://www.site.uottawa.ca/~lucia/courses/2131-05/labs/Lab3/)   
Finance example and matrix lib of C++ [Quantitative Finance](https://www.quantstart.com/articles)   

## Cpluscplus types
[TypeHiearchy](http://howardhinnant.github.io/TypeHiearchy.pdf)

## syntax for constructor
Normally, We initialize an object of class T with `T variable(...)` or `T variable = ...`. We can also do without a variable name by `T(...)`. Like
```cpp
Point P1(3.0, 4.0);  //primitive type inside parenthesis
Point P2(5.0, 6.0);
Vector v1(P1, P2);   //non-primitive types. Of course !
Vector v2(Point(1,2), Point(3,4));  //nested constructor, inside the first parenthesis we no longer need a variable name bounded to.

Point(99,99).print(); // if Point has a method print(), this works.
```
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