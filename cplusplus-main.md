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
