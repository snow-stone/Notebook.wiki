```c++
// example on this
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
                   error: cannot convert 'Dummy'to 'Dummy*'. 
		   Compiler don't understand what "Dummy* b = a ;" mean.
                   Even if the left hand side is a pointer variable
		   and the right hand side is a variable normally with only one adress
                  (its own adress).
		   You must add explicitly '&'. [syntax]
	         */
  //Dummy* b = &a; 
	         /*
		    this one is good. Pointers must be initialized with explicite adress '&' of something; [syntax]
		    the value of the right hand side &a (adress of a) is the adress of a (this evaluation do not require
                    any "Type" information).
	         */
  //Dummy* b = new Dummy; 
		 /* 
		    At right hand side, "new" returns a pointer (variable that has adress of new instance of class Dummy) ;
		    and '=' is a value assignement: both sides are pointers. Assigne by value of pointers is assigne by 
                    adress;
		 */
  Dummy& b = a; 
		  /* 
		    accepting reference at the left hand side with &, no need to add at right hand side the '&'. [syntax] 
		    In this case b has the same reference as instance, looks like something pointer. But b is no pointer. 
		    a and b are two names that compiler understands and they are names of one instance actually;

		    functions that transfer references is then defined (and declared) using explicitly '&'. When using the
                    function, calls are always without '&' : when passing a variable into the function parameter list with 
                    call f(a, b) and suppose in the delcaration we have f(&x, &y); the assignement (or pass) is always done
                    by value. Except it is the same case as here. And what takes place with this pass before the function
                    body (inside the function) or more specifically at the very moment of passing the variables:
				&x = a;
				&y = b;
		    Compiler do this because it understands already "&x = a;" 
		    and someone programmed the compiler so that the call f(a,b) is equivalent to f(&x = a, &y = b). 
		  */

  if ( b->isitme(a) )
    cout << "yes, &a is b\n";
  return 0;
}
```