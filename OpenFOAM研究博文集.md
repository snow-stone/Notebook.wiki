我基于OF-2.3.x代码来研究

3. OpenFOAM 中不可压缩湍流大涡求解器oodles说明 [oodles replaced by pisoFoam from OF-1.6](https://openfoamwiki.net/index.php/Oodles)
Make/Options里面的
```cpp
#用到的动态连接库
EXE_LIBS = \
```
其中`pEqn.solve(mesh.solver(p.name() + "Final"))`表示在最后一次迭代使用fvSolution里面的pFinal的求解器

4. OpenFOAM的神奇方程定义方式的背后  
fvMatrix有两个基本变量A,b，初始化为0，用于解方程AX=b(`tmp<volScalarField> A() const ?`).
fvMatrices.C里面有Debug Flag，可能可以用于Debug使用
```cpp
defineTemplateTypeNameAndDebug(fvScalarMatrix, 0);
defineTemplateTypeNameAndDebug(fvVectorMatrix, 0);
defineTemplateTypeNameAndDebug(fvSphericalTensorMatrix, 0);
defineTemplateTypeNameAndDebug(fvSymmTensorMatrix, 0);
defineTemplateTypeNameAndDebug(fvTensorMatrix, 0);
```
我印象中N-S方程都是右边是-gradP，再对照看一下`== -fvc::grad(p)`  
对于`solve(UEqn);`和`UEqn.solve();`一个是全局的函数（怎么看出来呢？），一个是fvMatrix类的成员函数  
fvMatrix类里面还有重要变量psi_存储当前object的地址，以防将`fvm::ddt(U1)+fvm::div(phi,U2)`加到一起（实际求解的方程中有这样的情况？）
```cpp
        //- Const reference to GeometricField<Type, fvPatchField, volMesh>
        //  Converted into a non-const reference at the point of solution.
        const GeometricField<Type, fvPatchField, volMesh>& psi_;
```
ClassName类中定义有static int debug

5. OpenFOAM 中雷诺时均湍流求解器turbFoam 使用  
RASProperties里面：
//是否运用湍流进行计算，on 为运用湍流模型，off 为不运用湍流模型
turbulence on;
//在创建湍流模型对象时候是否将下面设定的参数打印到屏幕上，on 打印，off 不打印
printCoeffs on;

6. pimple 算法简述  