**Function return:**  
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

**Operator return:**  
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
