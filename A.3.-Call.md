# Call
To use libraries in our `main.cpp` we should:
##### Include it



`main.cpp`
```cpp

#include “lib_name.h”
#include “.path/lib_name.h”


int main() {/***/}
```
You can also set additional search paths. Or be more organised. That should do too.

Using g++, you can use the -I option to specify an alternate include directory.
```shell
g++ -o main -I /source/includes main.cpp
```




#### Angle Brackets  ( < > )will check:

In the compiler. Just that.


#### Double quotes ( “ ” )will check:
1. The current folder (or from there, the path in quotes)
1. Specified paths for the Compiler.
1. Specified Paths for the IDE (Visual Studio)
1. Specified Paths on the System Directories.


The rule of thumb is to integrate the folder that contains the library (and sub libraries) into the folder of the main file and call it pathing into the folder. That way you allow a tree structure of libraries.

But this is tricky and you should never go up a directory. If you see a “../” there’s something wrong there.

It can be debated that this is bad practice. It can be debated that setting Paths in Visual Studio is bad practice and depends on layers way higher than this. I go for the solution that depends on less assumptions: Setting paths in code.

    Using g+++ in the console you can also add paths with the -I extension.
```shell
g++ -o main -I /Path/Folder main.cpp
```
