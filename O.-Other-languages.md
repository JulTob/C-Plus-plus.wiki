# Calling Extern functions
To call functions made in libraries in other languages you need the extern qualificator. 
To call functions from C language.

```cpp

extern “C” ctype cfunction(ctp cvar)

```
To import libraries or declare functions from C language.
```cpp

extern “C”{
 ctype cfunction(ctp cvar){/*...*/}; //...
} 
extern “C”{
 #include “library.h”
}

```