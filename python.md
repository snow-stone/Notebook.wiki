# ipython
## run a script
```bash
$ ipython
In [1]: run script.py
# and it is interactive !
In [2]: print somevariable # to verify
```

# sources
[python object oriented](https://jeffknupp.com/blog/2014/06/18/improve-your-python-python-classes-and-object-oriented-programming/)   
[python course](https://www.python-course.eu/object_oriented_programming.php)

# basic types
**Sequence Types** — str, unicode, list, tuple, bytearray, buffer, xrange  
1. str : string, written in single or double quotes
2. unicode : unicode string, much like string
3. list : constructed by square brackets, its element seperated by comma
4. tuple : constructed by the comma operator (not within square brackets), with or without enclosing parentheses, but an empty tuple must have the enclosing parentheses, such as a, b, c or (). A single item tuple must have a trailing comma, such as (d,).
5. bytearray : created with the built-in function bytearray()
6. buffer : Buffer objects are not directly supported by Python syntax, but can be created by calling the built-in function buffer()
7. xrange : similar to buffers in that there is no specific syntax to create them, but they are created using the xrange() function

**Operators on list**  
```python
>>> myList = ["The", "earth", "revolves", "around", "sun"] # initialize a list with double quotes
>>> myList
 ['The', 'earth', 'revolves', 'around', 'sun'] # output are single quoted
>>> myList = myList + ["sure"]  # need a list to perform operator+ on list objects
>>> myList
 ['The', 'earth', 'revolves', 'around', 'sun', 'sure'] # list + list = list
```

**Sequence Types** -- dict  
A mapping object maps hashable values to arbitrary objects. Mappings are mutable objects (in c++ there are also mutable objects, what are they?). There is currently **only one** standard mapping type, the dictionary.  
Dictionaries can be created by placing a comma-separated list of key: value pairs within braces, for example: {'jack': 4098, 'sjoerd': 4127} or {4098: 'jack', 4127: 'sjoerd'}, or by the dict constructor.

# matplotlib
## sources
Resources from [Nicolas P. Rougier](http://www.labri.fr/perso/nrougier/teaching/matplotlib/)

No module named basemap  
solved by `$ conda install basemap`

Plot csv data with mask [basic-plotting-in-python](http://research.endlessfernweh.com/basic-plotting-in-python/)