``` c++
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