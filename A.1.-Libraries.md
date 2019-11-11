# Libraries

Libraries should be used to:

* Make a new type and it’s related functions.
* Make Logical divisions of code.
* Group together code of the same layer, functionality, or protocol.

There should be a .cpp file as implementation and a .h file as an interface.

`lib_name.h`
```cpp
//All function prototypes for lib_name.h

f_t functions();  /***/
```
`lib_name.cpp`
```cpp
//All function definitions for lib_name.h
f_t functions(){ /***/};  /***/
```
These two files should be in the same folder or in a subpath from it, if specified at retrieval.