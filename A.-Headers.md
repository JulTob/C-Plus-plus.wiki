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