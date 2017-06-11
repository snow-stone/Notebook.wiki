# Chapiter 11

## operator overloading / function overloading / function polymorphism
It is an example of C++ **polymorphism **because functions can have the same name as long as they have different argument lists. Operators like + are treated excactly like other functions. They are functions. Like below + is called by object sid.
```cpp
// sid and sara are declared of class Salesperson

// in the Salesperson class definition there should be something like
Salesperson operator+(Salesperson s){...}

// here in the main
district2 = sid + sara;   // this is more operator-like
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
| const_cast |  A type cast operator| 
| const_cast |  A type cast operator| 
