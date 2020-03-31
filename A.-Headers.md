# Headers

A good way to declare and store functions is the use of Libraries. To call a library we need the preprocessor line

```cpp
#include <library_name>
```

These are called headers because we write them on top.

The calls can be done in two ways:


`current folder`
```cpp
#include <this>
```

`Defined Paths`
```cpp
#include “that”
```




# Modulation and Headers

C++ allows many modulation features. 


# **`main.cpp`**
```cpp

//* Preprocessor Directives *//
#include "main.hpp"

//What to do


//* Main Function *//
int main() {
  //* code *//
  cout << "\n \n"<< "Header Files" << "\n \n";


  return 0;
}
```
# **`main.hpp`**
```cpp
//* THIS IS A HEADER FILE*//
//Is the HOW to do

#include <iostream>
using namespace std;
```

C++ programming style usually promotes the use of two distinct files: header files used to define specifications (.h,
.hxx, .hpp), and implementation files which contain the executable code (.c, .cxx, .cpp). However, the distinction
between specification and implementation is not enforced by the compiler and may need to be worked around in order
to implement, for example, inlining or templates.