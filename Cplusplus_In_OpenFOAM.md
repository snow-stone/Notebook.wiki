## Isolate declaration and definition
Why bother? If all that is in `*.H` has only declaration and **repetitive declarations** are accepted in C++ whereas **repetitive definitions** won't be, we then will not no problem when doing big projects with a lot of **includes**.   
Exception : inline function's definition must be done in the same file as its declaration. (OpenFOAM style of doing this: create a `*I.H` and include it at the end of `*.H`. Not exactly the same file considering source code, but "together" after pre-processing `#include`)
### Do it properly
1. Add header guards for `*.H` to prevent including multiple time the same `*.H` to the same source file. Do it also for `*.C`
2. Make sure there is only declaration in `*.H` (Exception : inline functions)   
[xiaopingqiu](http://xiaopingqiu.github.io/2016/03/06/separationOfDeclarationAndDefiniton/)   
[header guards is not enough but a good habit](http://www.learncpp.com/cpp-tutorial/1-10a-header-guards/)

## Some gcc or c++ options in OpenFOAM
### Hardware
-m32 int/long/pointer 32bits   
-m64 int 32bits long/pointer 64bits   
### Warnings
-Wall all possible warnings   
-Wold-style-cast (C++ only) old style means C-style   
-Wnon-virtual-dtor (c++ only) get warning when a class declares non virtual destructor that should probably be virtual. Looks like the class will be used polymorphically.   
### C++ dialect control
-ftemplate-depth-n template 嵌套上限
### Code generation convention
-fPIC position independent code
我的理解：
1. 用于 shared library
2. When the program runs, dynamic loader (part of OS) 会通过 Global offset table 来找对应的 code，会很快
注意：有些机器可能不支持PIC   
### macro option
-DSomeMacro
### Gdb option
-g
### Linking options
-Xlinker 用法 -Xlinker --someOption -Xlinker

## 动态库和静态库
One Word: 动态还是静态？在runtime前就确定了的叫静态，在runtime时确定的是动态   
动态库的优势：跟主程序分开，如果出bug或者版本更新，是独立的一份code，更新库就行
静态库的优势：直接就被放进executable，可执行文件可能大一些但就不再依赖动态库就可以运行，可以拷给别人直接用
### 动态库
shared object : *.so (executable will try to locate lib when invoked at runtime)
```bash
# 创建动态库 libhello.so
$ gcc -shared -fPIC hello.c -o libhello.so
# 动态库link生成可执行文件，test.c在同一个目录下
$ gcc test.c -lhello -L. -o test
# 但此时test找不到对应的libhello.so
# 怎么办？加入当前目录到环境变量 $LD_LIBRARY_PATH
```
Executable will go through /etc/ld.so.conf 和 $LD_LIBRARY_PATH 来寻找相应的 *.so，加上`-L.`是不够的。既然有搜索路径，那么意味着把动态库挪个位置会找不到对应的libhello.so
### 静态库
*.a <- *.o
```bash
$ gcc -c hello.c             # output hello.o 
$ ar -r libhello.a hello.o   # ar is tar for binaries
$ gcc test.c -lhello -L. -static -o test.static # 或者 $ gcc test.c libhello.a -L. -o hello.static
```
因为用的静态链接 hello.static 就跟 libhello.a 没干系了   
[动态库静态库](http://blog.csdn.net/benpaobagzb/article/details/51364005)