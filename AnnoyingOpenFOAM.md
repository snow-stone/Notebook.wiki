1. 使用fieldAverage时一定要小心，可能会override controlDict里面的输出间隔(每一步都输出就坑了)
2. paraview 读OF流场的时候，读的是文件里面的name: 150.4/UMean 其中 UMean文件里 `object U_mean;` 在paraview里面便是 U_mean
3. reconstructPar 是将 processor*/[timeDir] 所有时间“目录名”重组.即：将目录名写入到了重组后的`U`文件里`location`，而不是将原流场文件`U`中的`location`写入到重组的`U`对应的`location`中.简单的来说，如果输出时间出现奇葩的"150.39999999438047"而不是"150.4"时，修改decompose之后的目录名可以不仅可以使得时间目录们清爽，而且重组之后还会保持同样的目录名（不仅是目录名，这时流场文件会被认为是"local 150.4;"而被复制到重组的流场文件中了）
4. sampleDict里面虽然"cell"比"cellPoint"准确，实际上当网格分布不均匀的时候，用"cell"选择某个分辨率下可能会看起来有很多锯齿，如何抗锯齿？在同样分辨率下用"cellPoint".问题又来了，"cell"是准确的值，如果"cellPoint"差得不大多的话还成，要么就用python的库函数来光顺原始data("cell" data).

## building a simplest base case for openfoam postProcessing : TurbulentKineticEnergy -time '100:200'
0. From nothing
1. system/controlDict
2. No times selected => `mkdir 100` (only a directory, no real data needed) => Cannot find file "points" in directory "polyMesh" in times 100 down to constant => cp -r some_where/polyMesh constant/polyMesh
3. asking for system/fvSchemes and system/fvSolution
4. `TurbulentKineticEnergy` running now with error of course because there's no real data in `100` or anywhere. But the task is completed in the sense that this is the minimum amount of file openfoam will ask for when a `simple but typical postProcessing program` is being executed.