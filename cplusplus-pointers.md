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
