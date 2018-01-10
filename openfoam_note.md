## controlDict
可以在runTime把输出间隔改成(runTime;0.2s)<-(timeStep;20)

## utility

### sample
想要在controlDict里面实现对line sampling，能够做到但是无法控制输出间隔，默认每个时间步长都输出，这样数据量太大
退而求其次用 sample -dict system/sampleDict 来做后处理

### probes
probes可以跟controlDict独立，用`#include`即可
写点的坐标不能加`+`号