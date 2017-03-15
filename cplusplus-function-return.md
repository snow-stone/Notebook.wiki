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
body passes to the SomeObject.T0(), if this is done by copy (value) or by passing/returning
its reference.

If by reference, the reference of T0_ must be legal and valid **AFTER** the return. 
Once the return is done. The expression `SomeObject.T0()` will have its value (of a 
scalarField type _not a scalarField& type !_) then procede to the assignment step: the value
of a scalarField assigns to a scalarField typed variable a.
