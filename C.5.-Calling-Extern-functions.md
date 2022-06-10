# Calling Extern functions

To call functions made in libraries in other languages you need the extern qualificator. 


```Cpp
// To call functions from the C language.
extern “C” ctype cfunction(ctp cvar)

// To import libraries or declare functions from C language.
extern “C”{
 ctype cfunction(ctp cvar){/*...*/}; //...
} 


extern “C”{
 #include “library.h”
}

```