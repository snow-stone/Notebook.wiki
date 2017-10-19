## IOobject

Q: Two cases using IOobject confuses me. There is no variable name declared for IOobject in the constructor. Is it normal for `nested construtor`?    
A: It is perfectly normal. Like vector(scalar(1),scalar(1),scalar(1)). Differentiate these two : `vector(0, 0, 0)` and `vector v(0,0,0)`. It is just that the first vector object is not bound with a variable name whereas the second does.

```cpp
// IOobject and dictionaries
IOdictionary transportProperties
(
     IOobject  // no need to have a variable name anyway
     (
          "transportProperties",
          runTime.constant(),
          mesh,
          IOobject::MUST_READ,
          IOobject::NO_WRITE
     )
);

// IOobject and fields
volScalarField T
(
    IOobject
    (
        "T",
        runTime.timeName(),
        mesh,
        IOobject::MUST_READ,
        IOobject::AUTO_WRITE
    ),
    mesh
);
```

