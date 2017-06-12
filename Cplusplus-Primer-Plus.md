# Chapiter 8

## Another Object Lesson: Objects, Inheritance, and Reference
1. A derived class inherits the base class methods
2. A base class reference can refer to a derived class object **_without requiring a type cast_**. Main usage : a function accepting a base class reference parameter can be used with base class objects and also with derived objects. Ex: a function with a type ostream & parameter can accept an `ostream` object such as cout or an `ofstream` object (derived class). Which means the function which can print on screen with `cout` (which passes by `& ostream`) can do in principle output to file using the same function just replacing the `cout` by an `ofstream` object.

# Chapiter 11

## operator overloading / function overloading / function polymorphism
It is an example of C++ **polymorphism **because functions can have the same name as long as they have different argument lists. Operators like + are treated excactly like other functions. They are functions. Like below + is called by object sid.
```cpp
// sid and sara are declared of class Salesperson

// in the Salesperson class definition there should be something like
Salesperson operator+(Salesperson s){...}

// here in the main
district2 = sid + sara;   // this is more binary (actting on two objects) operator-like
/*
The compiler, recognizing the operands as belonging to the Salesperson class,
replaces the operator with the corresponding operator function:
*/
district2 = sid.operator+(sara);  // this is the funtional form of operator
```

### overloading restrictions
1. Arguments should have at least one user-defined types : cannot redefine for example - for two doubles.
2. operators that cannot be overloaded :  

|  Operator  | Description |
| ---------- | ---         |
| sizeof     |  The sizeof operator |
| const_cast |  A type cast operator| 
| dynamic_cast |  A type cast operator| 
| reinterpret_cast |  A type cast operator|
| static_cast |  A type cast operator|

3. There are operators that can only be overloaded as member functions which means must be defined in the class body.  

|  Operator  | Description |
| ---------- | ---         |
|    =       |  Assignment operator |
|    ()      |  Function call operator |
|    []      |  Take index of array operator/Subscripting operator |
|    ->      |  Class member access by pointer operator |
  
## Friends
Friends come in three varieties:
1. friend functions
2. friend classes
3. friend member functions  

### Why we need to make friends ?
```cpp
// mytime2.h -- Time class after operator overloading
#ifndef MYTIME2_H_
#define MYTIME2_H_
class Time
{
private:
int hours;
int minutes;
public:
Time();
Time(int h, int m = 0);
void AddMin(int m);
void AddHr(int h);
void Reset(int h = 0, int m = 0);
Time operator+(const Time & t) const;
Time operator-(const Time & t) const;
Time operator*(double n) const;         // from delcaration we cannot say operator* is a member function or not
void Show() const;
};
#endif

// whereas in the definition, the following QUALIFIER "Time::" makes it a member function.
Time Time::operator*(double mult) const
{
Time result;
long totalminutes = hours * mult * 60 + minutes * mult;
result.hours = totalminutes / 60;
result.minutes = totalminutes % 60;
return result;
}
```
The operator* implemented above can only treat `TimeObject * doubleObject` but not `doubleObject * TimeObject`. Use a nonmember function solves the problem of getting the operands in the desired order. But a nonmember function may not have access to private data of the class. How to resolve this ? **By making friends** like this.
```cpp
friend Time operator*(double m, const Time & t); // goes in Time class declaration

Time operator*(double m, const Time & t) // key word friend not used in definition nor does qualifer "Time::" due to its nonmember nature.
{
Time result;
long totalminutes = t.hours * mult * 60 +t. minutes * mult;  // need to access private data : t.hours and t.mininutes !!
result.hours = totalminutes / 60;
result.minutes = totalminutes % 60;
return result;
}
```
With the above implementation, the statement
`A = 2.75 * B;` translates to `A = operator*(2.75, B);` and invoke(interpreted by compiler as the nonmember function above).
Well, there is another way to do and the function doesn't have to be a friend:
```cpp
Time operator*(double m, const Time & t)
{
    return t * m; // use t.operator*(m), so in this function we DO NOT require access !! No need to be friend !! Just let the member function to handle the data.
}
```
Tips : If you want to overload an operator for a class and you want to use the operator _with a nonclass_
_term as the first operand_, you can use a friend function to reverse the operand order.

### A Common kind of friend: overloading the `<<` Operator
The operator `<<` is already heavily overloaded : in its most basic incarnation, it is a bit (bit as the basic unit of computer) manipulation. The `ostream` overloads the operator and make it a ouput tool. `cout` is actually a `ostream` objects which makes sense can be operated by `<<` and it is smart enough to recognize all the basic C++ types. Because in the `ostream` there are overloaded `operator<<()` defninition for all these types.

So, how to make `cout << TimeObject` work as we want?  
### Version 1
Option 1. If using a member function to overload `<<`, the usage would be `TimeObject << cout`.
Option 2. Make a friend function.
```cpp
void operator<<(ostream & os, const Time & t)
{
os << t.hours << " hours, " << t.minutes << " minutes";
}
```
In this way, the function/operator `<<` is friend to `Time` class but not to `ostream` class. It must be friend to `Time` because in the function body we need to access private data and it does not have to be (or not prefered to be friend to `ostream` class) because we only use ostreamObject as a whole and we don't want to add this function to mess the standard `ostream` class.  
For Info : ostream objects other than `cout`: `cerr` for standard error stream.  
For more info : `ofstream` (Chapter 13) objects _by inheritage_ can use `ostream` methods thus `operator<<`. Thus you can use the above `operator<<()` definition to write `Time` data to files as well as to the screen. You just pass a suitably initialized `ofstream` object instead of cout as the first argument.

Attention: The call `cout << trip` should use the cout object itself, NOT A COPY, so the function passes the object as _a reference instead of by value_. The Time object can be passed by value or by reference because either form makes the object values available to the function.

However version1 cannot do : `cout << "Trip time: " << trip << " (Tuesday)\n";` because there's no return for `operator<<` to chain down.

### Version 2
Just modify the return in Version1
```cpp
ostream & operator<<(ostream & os, const Time & t)
{
os << t.hours << " hours, " << t.minutes << " minutes";
return os;
}
```
Well... Why return by reference? Tried to return by copy and the compiler won't accept. On the other hand, it is natural to have only one object `cout` on just one line of code to do the output while doing a chain of `<<`. So the initial `cout` object will persist **in reference's sense** after doing the first `<<` meaning that `cout << "Trip time: "` have the same reference as the initial `cout` and so on as long as the chain goes on.

## Overloaded Operators : Member V.S. Nonmember Functions
You will have a choice between using a member function or a non-member one. Typically, a nonmember function is a friend function which will have acess to private data. And in the _delaration_ we can see the **difference** : _A friend implementation requires explicitly two operands while the member version require only one because one is passed implicitly by `this`_.
```cpp
// member version
Time operator+(const Time & t) const;
// nonmember version
friend Time operator+(const Time & t1, const Time & t2);
```
The expression `T1 = T2 + T3;` can be interpreted as either of the following. So **MUST CHOOSE ONLY ONE** to implement.
```cpp
T1 = T2.operator+(T3); // member function
T1 = operator+(T2, T3); // nonmember function
```

## overloading an overloaded operator
In ordinary C++, the `operator-` already has two meanings thus two implementations. A binary operator and a unary operator. Why is it possible? Because they have different argument list.  
So we can overload this already-overloaded operator in a class like `Vector` and make two corresponding `operator-` for Vectors.  
Note: binary operator acts between two objects while unary operator acts before the object (ex. `-x` is the inverse of x).

## An Implementation Comment
It can happen that the user interface will not change while the implementation changes, meaning that the user's vision can be seperated from the implementation. That's one of the goal of OOP.

## Automatic Conversions and Type Casts for Classes
To be read