## Latex decoding **directly** French Alphabet like "é"
### Env : Win10 bash texmaker and x11
After setting the environment variable DISPLAY, invoke texmaker we get a GUI. However, typing French using Canadian Multilanguage input method (which is in principle in windows OS) won't do in this GUI.   
More importantly, Incoding by UTF-8 will not give the right "é" decoded, instead it gives "Ã©".
Whereas incode by ISO-8859-1 and all special characters are then well decoded.   
Even if we can convert a ISO-8859-1 file to UTF-8 using texmaker, it won't change the incoding for these characters or UTF-8 doesn't do these alphabets. Anyway, converting is tested and it won't work.   
### No-direct way? 
法文断词 （一份不太简短的LATEX 2ε 介绍）

## French input method
### French alphabet with accent
Sometimes when you type with "Canadian Multilingual Standard" in a .docx file, you found bizzare "é à ç". That may be you are having them in a Chinese format like "宋体".

## hotmail
### problem with some contacts : always not the right number
Found out why. Several contacts have multiple phone numbers. When synchronizing with Huawei P9 via android APP Outlook, only the first number will appear. Therefore the most used number is then edited on outlook web. These number in France just appear properly !

## latex
### In Equations 
make the letter bold and italic.
```
\usepackage{bm}
...
$ ... \bm{letter or symbol} ... $
```
write derivative using prime
```
$ ... f' ...$
```

## job management
### find the working dir corresponding to some process ID
```bash
$ readlink -e /proc/<PID>/cwd
```
### Use screen
```bash
$ screen
$ # get the environmental variables ready. Ex: loading modules
$ # run the program
$ # Ctrl+A D for detatch
$ screen -ls # check running screen sessions
$ screen -r  # re-attach to session
```
## Centos extract from windows rar
Follow [Install unar](http://elearning.wsldp.com/pcmagazine/unrar-centos-rar-file-format/):  
```bash
$ yum install epel-release
$ yum install unar
# don't miss spell "unar"
$ unar example.rar
```

## CentOS yum
`sudo yum history list` This will give a list of operations with corresponding ID  
`sudo yum history info $ID` will give detailed info for `$ID`  
if you have done some stupid things, no worries :  
`$ sudo yum history undo`
### When lacking a library like below :   
`$ ./pointwise 
/home/hluo/bin/Pointwise/PointwiseV18.0R3/linux_x86_64/bin/pointwise: error while loading shared libraries: libXss.so.1: cannot open shared object file: No such file or directory`  
### How to find the package name which will correspond to the need?  
`$ yum provides libXss.so.1
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
libXScrnSaver-1.2.2-6.1.el7.i686 : X.Org X11 libXss runtime library
Repo        : base
Matched from:
Provides    : libXss.so.1`
### check what is in the package
`$ repoquery -l packageName`

## meld > vimdiff
`meld OpenFOAM-4.0-foss-2016*` or `meld OpenFOAM-4.0-foss-2016a.eb OpenFOAM-4.0-foss-2016b.eb` will give the comparison bewtween two files with nice graphic.

## easybuild
`$ eb -S OpenFOAM` will return the matched string.  
`$ eb -D OpenFOAM-2.3.1-foss-2015a.eb` will check the dependency. If there is error, check the packages and do the same for the dependant package. If still missing packages, create the *.eb missing if it does not exist and do `eb -D`. Until all packages missing have no error output on `eb -D`. At this stage, check the `eb -D OpenFOAM-2.3.1-foss-2015a.eb` and see if it will work.  
`$ eb OpenFOAM-2.3.1-foss-2015a.eb -r` will lance the build using *.eb file at the robot search directory and look recursively for dependancies. Without `-r` may need to have already installed the packages.
## prevent win10 from auto-updating 
### only via WIFI-control. Not valid for wired-Ethernet connections
network settings - wifi - manage known networks - choose one - properties - **set as metered connection**
### if you are win10 PRO or higher - defer the update !
How to know my win10 version? at start "about your PC"  
settings - update & security - windows update - Advanced options - defer updates

## win10 connexion ethernet ADOMA
### services (search for app) - wired AutoConfig - change to "automatic" - start - OK
### control panel - Network and internet - Network Connections - choose ethernet and see its properties
If the first step is well done, there will be an "authentication" option - additional settings - user authentication - enter the login and passwd. In the settings - make sure it's protected EAP (PEAP)

## BASH
```bash
$ rsync --dry-run -av --progress sourcefolder /destinationfolder --exclude thefoldertoexclude
$ rsync -av --progress sourcefolder /destinationfolder --exclude thefoldertoexclude

$ mkdir processor{0..11}
$ rm -r processor{0..3}/0.002865 # rm directories under processor0, processor1, processor2, processor3

$ sort slice00.csv -n -t "," -k 22 -k 23 -o output # sort file *.csv by colon 22 then by colon 23

$ find . -type d | grep "2.3625" # find directories in . and grep the str (**fast**)
$ find . -type d -name '2.365' -print # (**slower**) but only will not produce results of sub directory of '2.365' as the previous one did.

$ find . -maxdepth 1 -type d -print| wc -l # counts for the number of directories including it self so the number of directories are 7 this returns 8. But this also counts the hidden directories prefixed by '.'

$ find . -type f -name 'plotoverline.*.csv' -delete # find folder/dir matching pattern then delete them.

$ cp -r css images js backups ar/  # copy folders into folder ar
$ cp -r css/ images/ js/ backups/ ar/ # copy contents into folder ar

$ find somedir -type d -exec chmod 775 {} \;  # find in somedir all subdirectories and chmod to defaut 775
$ chmod -R 755 somedir  # this will change subdirectories and files ! Which is normally not GOOD. You don't want to have files all green/executable. 

```
## Ubuntu  
pdf : evince  
png : eog (eye of gnome)  

equivalence to `yum history`. Check the file `/var/log/apt/history.log and /var/log/dpkg.log`  
equivalence to `repoquery -l packageName` there is `dpkg -L packageName`

## vi
When editing mulitple files at the same time.
```bash
:bf            # Go to first file.
:bl            # Go to last file
:bn            # Go to next file.
:bp            # Go to previous file.
:bw            # Close file.
```
## matlab  
To run script : `$ run matlabScript.m`  
Start matlab without desktop `matlab -nodesktop`. In this mode `plot` is supported and figures appear in a small new window. `matlab -nodesktop -nojvm` will lose any graphic support since java virtual machine is down. Not even the `save image` funcionality.

## Python
```python
import pylab        # names in this namespace must be preceded by pylab to be recognized (like std::cout)
import pylab as plt # same as above just an alias
from pylab import * # names that is in pylab namespace need no longer preceded by pylab or its alias: pylab.figure/plt.figure => figure (just like "using namespace pylab")
``` 