**BASH**
```bash
$ rsync -av --progress sourcefolder /destinationfolder --exclude thefoldertoexclude

$ mkdir processor{0..11}

sort slice00.csv -n -t "," -k 22 -k 23 -o output // sort file *.csv by colon 22 then by colon 23

```
**vi**
When editing mulitple files at the same time.
```bash
:bf            # Go to first file.
:bl            # Go to last file
:bn            # Go to next file.
:bp            # Go to previous file.
:bw            # Close file.
```