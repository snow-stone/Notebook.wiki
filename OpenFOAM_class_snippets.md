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

## turbulenceModel
```cpp
// createFields.H
// Note incomressible here is a "namespace"
autoPtr<incompressible::turbulenceModel> turbulence  // "turbulence" is a pointer <= turbulence->divDevReff(U)
(
    incompressible::turbulenceModel::New(U, phi, laminarTransport)
);

// src/turbulenceModels/incompressible/turbulenceModel/turbulenceModel.H
public:

    //- Runtime type information
    TypeName("turbulenceModel");

// Selectors 

    //- Return a reference to the selected turbulence model
    static autoPtr<turbulenceModel> New
    (
        const volVectorField& U,
        const surfaceScalarField& phi,
        transportModel& transport,
        const word& turbulenceModelName = typeName  // note there typeName is set to defaut "turbulenceModel"
    );

// take RAS kEpsilon
// kEpsilon inherites from RASModel inheriting from turbulenceModel
// src/turbulenceModels/incompressible/RAS/kEpsilon/kEpsilon.H
public:

    //- Runtime type information
    TypeName("kEpsilon");

// And this class did have a implementation of pure virtual function divDevReff
    //- Return the source term for the momentum equation
    virtual tmp<fvVectorMatrix> divDevReff(volVectorField& U) const;

```
Yet for LESModel like Smagorinsky, I didn't see implementation of divDevReff.