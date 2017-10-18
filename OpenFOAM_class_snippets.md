## IOobject

Q: Two cases using IOobject confuses me. There is no variable name declared for IOobject in the constructor. Is it normal for `nested construtor`?    

```cpp
// IOobject and dictionaries
IOdictionary transportProperties
(
     IOobject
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

