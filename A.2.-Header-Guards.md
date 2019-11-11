Header guards prevent a given header file from being #included more than once in the same file.

`lib_name.h`
```cpp

#ifndef LIB_NAME_H
#define LIB_NAME_H

//All function prototype for lib_name.h
f_t functions();  /***/

#endif

```