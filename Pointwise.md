如果发现connector很奇怪，质疑一下是不是从data base自动生成的，最好不要用自动生成   
connector和domain都可以往data base投影，方法有closest point和linear   
solver可以帮助找到optimal的位置，但connector也许不是曲线会更好，所以将曲线connector取代为直线，然后再几个iteration可能网格质量能更好些   
修改connector的dimension可能会改变project surface，所以一定要重新check

## licsence
licserver.mecaflu.ec-lyon.fr   
Port : 5053

## change all connector dimensions
script here : [GridRefine](https://github.com/pointwise/GridRefine).   
Need to modify the glf file to modify the right file and refinement factor (To double the mesh in all direction : factor=2)

## Pointwise Pointers: Groups, Layers, Transformations, and Scripting
1. Layers can isolate entities from each other just like photoshop. Defaut layer is zero.    Usage : Select an entity and assign layer to 1,2,3... When need activating, double click on layer number. Arrow indicates current working layer. Check box is the visibility of layers.   
2. Groups are groups of entities.   
Usage : Select connectors/domains/blocks then create -> group -> choose group type -> OK      
How to select a group? If it's a connectors' group, selection mask must turn on both "connector" and "group", in this way we can change their dimensions at the same time.   
Get rid of a group? Don't delete. Select the group -> Edit -> ungroup  
Spacing constraints cannot be grouped!   
3. Scripting
In the message window right click turn on journaling then every operation will be journaled providing the script that is executed at the same time.    

## Unstructured Viscous Boundary Layer Meshing : T-Rex
[T-Rex simple](http://www.pointwise.com/webinar/v17/V17-T-Rex.shtml)

## Unstructured domains
### Warp angle
Quads that are not planar has two normals. They form the angle. If warp angle is greater than some value then quad will be split into two planar triangles. [10min](http://www.pointwise.com/webinar/2016-12-V18/)


## Mirror the mesh/domain
**One Word : mirror the domain other than blocks**
I've got a half of my mesh and I want to mirror it and get a whole by mirroring. [37min](https://www.youtube.com/watch?v=JIj97iUCB5Q) He just copy paste all domains and mirror it. Then merge. What I did is copy paste all domain and mirror. Finding that the number of domain is good (no doubles). I ignored the `merge` operation and go ahead to assemble blocks. I turns out to have a one region volume mesh other than two when I try to mirror the blocks.   

0. choose all domains -> Ctrl-c and Ctrl-v -> choose Mirror -> choose Mirror plane -> mirror
1. unselect all -> grid -> merge -> merge by pair -> tolerence smaller than (in Tjunction must be smaller than 1mm because in the core of butterfly the squares are exactly 1mm) -> apply
2. choose all domains -> click on assemble blocks on the panel (auto assembly)
3. check the number of blocks, if it's not right. Better back to only a symmetry MVP for debugging. It's simpler. Maybe it's just one domain missing in the MVP or something like that.

## ALL blocks should be all right-handed
If not, got error   
`Error: Face processing failed.
Info: Check your grid for one of the following invalid situations:
Info: * Incompatible BC types used on opposite sides of a baffle or connection.
Info: * Non-manifold connectivity.
Error: (0) Could not write face files.
Warning: Aborted Export CAE.`   

The problem here is caused by a left-handed block: blk-23.
 
This is what I would recommend:
 
1.     Select all the blocks
2.     Edit, Orient
3.     Select Left-handed Blocks (the problematic block is selected)
4.     Reverse: K
5.     OK
The blocks in question is now right-handed.
 
At this point, you should be able to export your grid.

## OpenFOAM Volume condition setting
From [CFD-forum](https://www.cfd-online.com/Forums/openfoam-meshing-other/83582-pointwise-grid-export-openfoam.html) :    
Actually, I spoke too quickly. I forgot the ability to export volume conditions as `cellZones` and `cellSets` was recently added to Pointwise OpenFOAM exporter. If you grab the latest release candidate, it has this capability:

http://www.pointwise.com/support/dload_rc.shtml

What the volume condition writes out is controlled by the solver attributes found in CAE, Set Solver Attributes.

## Import Grid
File-Import-Grid   
1. Import a simple [cgns grid](http://cgns.sourceforge.net/CGNSFiles.html) is doable and I see connectors and modify the Nb of noeds on connectors.
2. There are converters [foamToCGNS](https://openfoamwiki.net/index.php/Sig_Turbomachinery_Utilities_CGNS_Converters). Well... tested their "test examples" doesn't work... Maybe it's foam-extend not openfoam standard.

## Artery
[Aneurysm](https://www.youtube.com/watch?v=AZTPfd00Oog)   
project to database   
copy paste curve and stretch   
surface mesh ellipse solver   
volume mesh ellipse solver   
structured mesh   
makeButterfly

## TREX
[TREX](https://www.youtube.com/watch?v=24bKZrpt5E4&feature=youtu.be&t=40m57s)   
[10min] What is quilt, model. Fill in gaps between models and defeature trims (=fill up the holes). Assemble Quilt, Assemble Model   
[13min] shift-select = inclusive selection
[16min] Quilt Model, Rainbow coloring quilts so that we can see on what connectors will be created. Define a domain requires quilits.
[19min30] Assemble quilts
[27min30] trim quilts by line. Project line to data base in order to trim data base by line.
[28min] finish defeaturing
[30min] set defaut and start surface meshing
[32min] tets boudnary decay 0.85

## Webinar
### The Influence of Meshing Strategies on Simulation Efficiency
The webinar has covered three strategies for a steady state CFD case with a rotating machine.   
1. overset mesh   
2. hybrid prisme/tets   
3. hybrid hex/tets   
What differentiate 2 and 3 is the algorithm to generate the surface mesh. 2 is pured tets whereas 3 tends to create a quads dominant domain. For 2, the surface mesh area ratio is recommended to be < 4 whereas for 3 a quad-dominant domain is like 8~10.   
#### anisotropic raffinement
I asked what this is on the webinar. So it's like setting boundary conditions telling the algorithm to generate tets from some certain connectors.   
Q about TREX [55min]   
Q about polyhydra mesh [56min]   
Travis gave some criteria for "good quality mesh" : surface mesh min included angle < 150 degree. For a hybrid volume mesh < 170~175 degree. But this depends also on solver. In this webinar the solver is CFD++.   
After the webinar, questions a welcomed to be sent to letstalk@pointwise.com
