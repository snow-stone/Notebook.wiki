## QList
-2. [find coordinates](https://www.cfd-online.com/Forums/openfoam-meshing-technical/75108-order-points-boundary-patch.html)  
-1. [RTS and bananas](http://openfoamwiki.net/index.php/OpenFOAM_guide/objectRegistry)  
0. We had two Smagorinsky Model in OpenFOAM-2.3.x : one for incompressible one for compressible. But in OpenFOAM-3.0, there is only one Smagorinsky. Reduce at least by 2 the number of source files. But **HOW?**  
1. templated constructor : vector - Vector - VectorSpace  
[Examples: Class Vector](https://github.com/snow-stone/Notebook/wiki/cplusplus-in-OpenFOAM)  
2. linked with 1, Static members - constructor 
[Static members](https://github.com/snow-stone/Notebook/wiki/cplusplus-static-member)
3. auto pointer
[autoPtr](https://github.com/snow-stone/Notebook/wiki/autoPtr-in-OpenFOAM)
4. operator return
[operator return](https://github.com/snow-stone/Notebook/wiki/cplusplus-return)
5. How do you choose between versions, like OpenFOAM-4.x and OpenFOAM-1606+ (Foam+) ?  
Tobi has an answer refering to the C++11 standard for which 4.x respects but not for 1606+.
[cfd-forum](https://www.cfd-online.com/Forums/openfoam/174109-what-differences-between-openfoam-4-0-openfoam-v1606.html)  
But, what is c++11 standard?  
[c++11](http://stackoverflow.com/questions/10363646/compiling-c11-with-g)
6. Does eclipse take typedef in to consideration? Have a test and erase the doubt from : 
[typedef cause eclipse to confuse](https://www.cfd-online.com/Forums/openfoam-programming-development/126736-openfoam-2-x-eclipse-kepler.html)

## Q&A
Q1 : In the Cuve case in the 0 folder there is "k", but it is zero throughout the simulation. Is it normal?  
A1 : Normal, the LES model implemented is inheritting from the others which will take "k" as an necessity. Don't bother to change it. (Satish)  
Q2 : Why U_0 and ddt_0(U) ?  
A2 : I guess it is the fvScheme indicating using CrankNicolson.  
Q3 : Why Uf?
A3 : Uf is specific for pimpleDyMFoam for the face velocity.

## sources
0. UML... And software desgne ... [101 things to read](http://www.sourceflux.de/blog/101-things-read-starting-openfoam/)
1. Doxygen [Doxygen OpenFOAM](https://cpp.openfoam.org/v4/)
2. C++ guide for plus version [OpenFOAM+](http://www.openfoam.com/documentation/cpp-guide/html/index.html)
3. CFD forum [cfd-forum](https://www.cfd-online.com/Forums/openfoam/)
4. CFD-china [cfd-china](http://www.cfd-china.com/) [cfd-china-李东岳](http://www.cfd-china.com/user/%E6%9D%8E%E4%B8%9C%E5%B2%B3)
5. [blog-东岳流体](http://www.dyfluid.com/) [blog-xiaopingqiu](http://xiaopingqiu.github.io/) [blog-WayneWangY](http://blog.sina.com.cn/s/articlelist_2546654082_4_1.html) [blog-Fumiya Nozaki](http://caefn.com/)
7. Where to ask questions [stack exchange](http://scicomp.stackexchange.com/) recommended by Zihan
8. Slides with some tips [programming in OpenFOAM](http://www.ara.bme.hu/~hernadi/OpenFOAM/_downloads/) Quite vaste presentation  
9. Github wyldckat (utilities, OpenFOAM-ibm... ) [wyldckat](https://github.com/wyldckat)

## OpenFOAM variations
### Between versions
C++ 11 standards... [OF-4.x and OF-1606+](https://www.cfd-online.com/Forums/openfoam/174109-what-differences-between-openfoam-4-0-openfoam-v1606.html)
### FOAM-extend
### [Rheologic](https://rheologic.net/en)
For more info : [RheologicRemix](https://gumroad.com/l/wumiA#). 付费($10)：What you are paying for here is not the software but the (considerable) effort to compile it for CentOS.  
#### Included features  
1. OpenFOAM-4.1 solvers ready to run  
2. wmake build system  
3. GCC-4.8.4  
4. OpenMPI / Open Run Time Environment for parallel execution  
#### Not included  
1. Paraview (visualisation software)  
2. foamyHexMesh (experimental mesh generator)  
3. sloanRenumber (node renumbering algorithm)  
4. CGAL (used **only** by foamyHexMesh) **which is suggesting CGAL maybe not necessary for OpenFOAM compilation**

## OpenFOAM build
Official instructions : [OpenFOAM_LinuxBuild](http://openfoamwiki.net/index.php/Installation/Linux)  
Auxiliary scripts for compiling 3rd Party dependencies for OpenFOAM : [scripts4OpenFOAM3rdParty](https://github.com/wyldckat/scripts4OpenFOAM3rdParty)
### build with icc
Not recommended. See [scotch may not be built by icc](https://www.cfd-online.com/Forums/blogs/kindle/3323-scotch-may-not-built-icc.html)
### Debug build on HPC 
[Debug build](https://gitlab.mecaflu.ec-lyon.fr/hluo/openfoamNewtonian_CuveMelange/wikis/installation-and-setting-of-localinstall-2.3.x-on-newton)

## OpenFOAM 容易忽略的setting
1. 求散度，应该求的是phi通量在控制体上的和，而且phi需要是二进制，要不然精度不够  
2. 计算的时候可以试一试不要满载，因为communication也很重要，用全部的核也许会让mpi更吃力也说不定
3. vim的自动补全和高亮的插件用起来

## OpenFOAM 助力
### eclispe
Setting eclipse for openfoam [Setting](https://gitlab.mecaflu.ec-lyon.fr/hluo/openfoamNewtonian_CuveMelange/wikis/archive/setting-eclipse-for-openfoam)  
### vim 部分关键词高亮+自动补全
vim插件可以补充一大部分的openfoam关键词，有两个相关链接：  
[中文](http://xiaopingqiu.github.io/2015/08/16/vimExtensionOpenFOAM/)和[source code，是那个叫holzmann的家伙的个人网站](https://bitbucket.org/shor-ty/vimextensionopenfoam).  
安装按照源码页就没问题  
使用：输入关键字的头几个字母，只需要按 ctrl n 或 ctrl p 就会显示出所有候选补全选项。但是，这个插件没有包括所有的 OpenFOAM 关键字，比如标准求解器以及 LES 湍流模型就没有包括。可以通过编辑 ~/.vim/syntax/foam256目录下的相应设置文件进行修改来对其进行扩展。
### swak4Foam

## Mesh
CFD界：网格对FVM计算重要性如何？

Henry：当然网格大小对流体结构的求解是一个关键的因素。网格对LES/DES更加重要，因为在LES/DES中，网格和湍流尺度有关。网格大小、密度、分布应该小心处理。

并且FVM对网格类型非常敏感，因为FVM使用体心或者面心作为高斯积分点。在做局部插值的时候，例如，面心只从相邻网格获取的时候，如果网格比较有序，FVM只是2阶精度。我在算法中提供了高阶多项式插值方法，这种方法在不规则以及混乱的网格也可以提供2阶精度。但是这些方法很耗费计算资源并且不是很稳定。能避免就避免。总之，网格质量和分布是非常重要的。

另外，有关精度的问题，在对立的面中，存在一种误差对消。例如规则的六面体网格要比规则的四面体网格更加精准（CFD界注：六面体存在3个对立的面，四面体没有），虽然俩种网格在使用中心差分的时候都具有2阶精度。但对于混乱的网格，FVM中，多面体网格要比四面体网格更加精准。

所以基本上说，六面体网格是最好的，并且应该尽量避免不规则和混乱的网格。对于复杂几何，OpenFOAM对网格生成有严格的限制。其求解器对大部分网格也可运行收敛。但是网格这个东西，还是尽可能的做成最好吧！

foamyHexMesh的理念很好，它会生成规则的六面体网格，对于一些复杂的几何区域，它会生成多面体而不是四面体（CFD界：不同于snappyHexMesh生成的夹杂楔形的网格）。然而，foamyHexMesh并不是一个资助的项目并且目前也没有人资助。目前这个程序是VERY脆弱的，因此只是一个演示。
[来源自](https://mp.weixin.qq.com/s/FpcrD7io4JuJp58ILKGbiQ)

### blockMesh
配合m4使用可以减少错误的发生，尤其是pimpleDyMFoam/mixerVesselAMI2D里面的Macro Script可以用于一般的2D extruded Mesh  
SimpleGrading 计算器
https://openfoamwiki.net/index.php/Scripts/blockMesh_grading_calculation

## cplusplus in OpenFOAM
### Overloading:
1. Overloading of functions: same function name but different parameters are "different functions" in C++  
2. Overloading operators (ref lecture.MIT Cpp Leture 9)

The use of reference in OpenFOAM :  
1. Would like to change the variable passed in the function.
```cpp
void change(double &x){...}
```
In the function call, pass the name of an array is in fact passing a pointer variable (or its reference ?)  
2. Avoid copy of big arrays in the function.
```cpp
void checkword(const string& s){...}
```
### Inline
When compiling, inlined functions will be, in the form of part of the executable, at the place of the function call so that at execuation the program need not to search for this function. This increases the size of executable but reduce the memory required.  
**Includes:**  
Normally, .cpp or .C will include .H. But it seems in OpenFOAM, .H includes also .C.  
**Inline and includes:**  
Take Vector.H (openFOAM-4.0) as exemple
```cpp
Class Vector
:
      public VectorSpace ...
// some lines
// then begins the constructors declaration, the inlined constructors
      inline Vector();
// more inlined constructors
// some other lines

// outside the class declaration
#include "VectorI.H"  // do the implementation of all inlined functions in "vectorI.H".
```

### Examples: Class Vector
Vector is father class of vector(vector of scalar), labelVector, floatVector, complexVector.  
In folder vector: vector.H contains typedef
```cpp
typedef Vector<scalar> vector;
```
And in vector.C contains static members' initialization (static members need absolutely initialization and must be outside the declaration, maybe this is why they made vector.C outside the vector.H). Take a closer look at these members (inherited from VectorSpace, didn't see initialization at level VectorSpace though...), we see something like
```cpp
const Foam::vector Foam::vector::vsType::one(vector::uniform(1));
//    type         namespace::vector::vsType::one(vector::uniform(1));
//                            class name defined in vector.H     
//                                    vsType is defined in VectorSpace, inherited (as a member) by Vector thus vector
//                                            one is a function of father class
//                                                wait a minite, why referering back to vector....?? Except that uniform is recongnizable by vector
```
Here the vsType is defined by typedef so it's a type or class, but it is at the same time member of father class, so we can do things like : 
```cpp
vector::vsType::one
// son class :: father class :: father class methods. I think this is what this means.
```
Go back to Class Vector. In file VectorI.H
```cpp
template<class Cmpt>
inline Foam::Vector<Cmpt>::Vector(const Foam::zero)
:
    Vector::vsType(Zero)
{}
```
This may be confusing, there seems to be an excess use of word "Vector". But remember Vector<Cmpt> is declared as class template so if we say Class Vector we mean Class Vector<Cmpt>. And this is outside the class delcaration, we must have the **complete naming** of the class then name of function (here, Vector is a constructor, which will bear the same name "Vector", but remember it is still a templated constructor). And this templated constructor defines itself by using vsType(Zero). Hope this is a Car(data for initialization) expression.  
The Zero in parenthese is defined (eclipse finds it way to) zero.H
```cpp
// Attention, this is outside declaration class zero, so Global in the meanning of namespace Foam
// Global zero
static const zero Zero;
```
_Details_: in the call above vsType(Zero), it is not vsType(Foam::Zero), Maybe it's not necessary.  
Apart from this, we need to pay very attention to the inheritage relationship : the class VectorSpace is not exactly the same at all places because:
```cpp
// VectorSpace.H
template<class Form, class Cmpt, direction Ncmpts>
class VectorSpace
{
public:
// some lines

    //- VectorSpace type
    typedef VectorSpace<Form, Cmpt, Ncmpts> vsType;

// Vector.H
template<class Cmpt>
class Vector
:
    public VectorSpace<Vector<Cmpt>, Cmpt, 3>
{...}
```
The `Form` in the general template is replcaced by `Vector<Cmpt>` and `Ncmpts` by `3`. So the `vsType` may already changes in the scope of Vector. Its equivalence may be `VectorSpace<Vector<Cmpt>, Cmpt, 3>`. We at abstraction (here more of replacement of arguments) level.

**_Conclusion_**: vsType(Zero) is not a CarObject(data for initialization), it merely use Zero (a constructor other than data) as the Vector's constructor. But a constructor in parenthese. Maybe because it's static??

This is a CarObject(data for initilization)   
**A primitive class template instantiation example:**  
[cplusplus.com](http://www.cplusplus.com/doc/tutorial/templates/)
```cpp
template <class T>
class mypair {
    T values [2];
  public:
    mypair (T first, T second)
    {
      values[0]=first; values[1]=second;
    }
};
// Object initialization
mypair<int> myobject (115, 36);
mypair<double> myfloats (3.0, 2.18);
```
**_Conclusion_**: this is an object instantiation and initialization whereas above is not (nothing objects, we are at level of class templates and more specifically its constructor). _**Need to see implementation of constructors.**_

### autoPtr
in file autoPtr.H  
Class   
`Foam::autoPtr`  
Description :  
An auto-pointer similar to the STL `auto_ptr` but with automatic casting to a reference to the type and with pointer allocation checking on access.

this is expected to work (to my understanding) with `runTimeSelectionTables.H` with many macros. 

### pTraits 封装 (scalar, label, bool)
在各种比较顶层的类中还在用到非常底层的类pTraits，为什么？为了flexibility，比如在fixedValueFvPatchField的构造函数中赋值处出现：
```cpp
// In file fvPatchField.C
        fvPatchField<Type>::operator=(pTraits<Type>::zero);
```
代码里面的pTraits<Type>::zero是一个static成员，是template specialization后的具体实现
```cpp
// scalar
pTraits<Scalar>::zero = 0.0; // 此处为Scalar，最终编译器会明白其实是pTraits<scalar>::zero = 0.0
// label
pTraits<label>::zero = 0;
// bool
Foam::pTraits<bool>::zero = false;
```
Scalar类 = pTraits<Scalar>，属于pTraits模板(C++)类的一种可能，而它又是doubleScalar和floatScalar两个类的模板(Macro)，这样减少了代码的量，用Scalar类衍生出（非继承）了doubleScalar和floatScalar，最后再运用Macro通过WM_DP的值typedef(typedef可以理解成别名)其中一个为scalar。最终暴露在外面的就仅仅有scalar而已。