# Class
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

In Holzmann's derivation (P99-100), the following term analytically corresponds to 2 * nuEff * D (deformation rate tensor)
```cpp
// src/turbulenceModels/incompressible/RAS/laminar/laminar.C
// The explicite part contains 1/3 * nuEff() * div(U) * I which is not strictly zero even in incompressible flows. 
// This stablize the calcul. And (I think) that's why they put this term in this form other than directly 2 * nuEff * D
tmp<fvVectorMatrix> laminar::divDevReff(volVectorField& U) const
{
    return
    (
      - fvm::laplacian(nuEff(), U)
      - fvc::div(nuEff()*dev(T(fvc::grad(U))))
    );
}
```
The important point is : the only difference between equations of full resolved eddies, Reynolds-Averaged or Favre-Averaged is viscosity. If there is no turbulence model, we just make it's contribution to effective viscosity be zero. It is beautiful in a programming sense. They share the same formula.

In Holzmann's derivation (P85), says that we are actually resolving a modified pressure field. And that's true. How far it is from the real pressure then? It seems to be negligable [Isotropic part of Reynolds/SGS stress](https://www.cfd-online.com/Forums/openfoam-programming-development/148084-issues-modelling-isotropic-part-reynolds-sgs-stresses.html). Again, if no turbulence model is introduced, we resolve the real pressure. If there is turbulence model, the only difference will be "we are actually resolving the modified pressure" while the resolution procedure remains the same. Again beautiful in a programming sense.

Here rewrite the Equations to demonstrate the beauty:   
sigma = 2 * nu_ * D + ( (2/3*mu_ + kappa_) * div(U) - p) * I  (Most general form of stress term for Newtonian fluid)   
with kappa_ = 0   
sigma = 2 * nu_ * D + ( 2/3*mu_ * div(U) - p) * I   
with incompressibility   
sigma = 2 * nu_ * D - p * I   
When turbulent   
sigma = 2 * nut_ * D - (p*) * I (nu_ -> nut_ and p -> p* and that's all !)   

# Utility
## R
R for Reynolds stress, which is composed with an isotropic part and Reynolds-Averaged shear rate stress.   
-I*p + tau   
or   
`((2.0/3.0)*I)*k_ - nut_*twoSymm(fvc::grad(U_))` in KEpsilon.

