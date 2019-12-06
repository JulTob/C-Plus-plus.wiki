# Preprocessor
## Directives

Start with # and end with the end of line.




# Include
The preprocessor copies the content of the file.
`main.cp`
```cpp

#include “lib_name.h”
#include “.path/lib_name.h”

int main() {/***/}

```

### Angle Brackets  ( < > )will check:
In the compiler. Just that.


### Double quotes ( “ ” )will check:
1. The current folder (or from there, the path in quotes)
1. Specified paths for the Compiler.
1. Specified Paths for the IDE (Visual Studio)
1. Specified Paths on the System Directories.


# Define
Converts a textual sequence into another textual sequence.  
They have no effect on other files’ code.  
So it changes text in the code. But not in other preprocessor directives.  
`main.cpp`
```cpp
#define PI 3.14159

int main() {/***/}
```
It will **NOT** substitute inside Strings.
They can also accept parameters.

`main.cpp`
```cpp
#define SQUARE(a) ( (a) * (a) )
//The extra parenthesis are there because this is editing text in source code. Example SQUARE(z+1).
int main() {/***/} //This should NOT be done.
```
You should not use these because they are breaking the abstraction barrier. 
It’s better to define a function, in any case.


They can also substitute text for **nothing**.

`main.cpp`
```cpp
#define //

int main() {/***/} //This will be chaos
```

I used that example to show how DANGEROUS it is to use Preprocessor’s define. Just avoid it at all cost.  
Except to set a global variable as defined. But there’s better ways to do it.  


`main.cpp`
```cpp

#define USE_ME

int main() {/***/} //This sounds useless

```


To conclude: Why do we have this barbaric thing called define that you should avoid at all cost?  
Well, it’s fast. Is really really really fast at run time. In time critical low precision unsafe applications with low processing power, then we can think about using them. And still would be against the rules. Example: an alarm. Problem? You should not be designing an alarm like that in software, but hardware.   
It’s just there to allow coding directly to processors. Unless you are experienced in the matter, just avoid it and don’t use “processor’s hacks”.   
The preprocessor is always going to be used in the wrong layer because it doesn’t belong in source code layer.    
You should also know about the inverse of define: undefine.   


`main.cpp`
```cpp
#undef PI 3.14159

int main() {/***/}
```