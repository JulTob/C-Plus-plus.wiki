# Throw
Transfers control to a handler for exceptions.
```cpp

throw exception_object;


throw “Fire!”; //Throws a string to the “calling environment”, the exception handler.

```

# Standard Exception Classes
From the library
```cpp
#include <stdexcept>
```

`Classes from logic_error`|Call
---:|:---
Invalid argument | invalid_argument
Argument value not in expected range | out_of_range
Length exceeds maximum capacity | length_error
Domain error at implementation | domain_error
**`Classes from runtime_error`** |
Range error in internal computation | range_error
Arithmetic underflow error | underflow_error
Arithmetic overflow error | overflow_error
Domain error at implementation | domain_error


## Try - Catch
Exceptions in try are handled by handler in catch.
```cpp

try{}

catch () {}

```


## Exception Specification
The kind of exceptions a function can throw can be determined in declaration.
```cpp

type function() throw(Exception1,Exception2);


int divide(int,int) throw(ByZero, NaN, Overflow);

```

## No Except
A function that should never throw an exception can be declared in one of the following ways.
```cpp

type function() noexcept;

type function() throw(); //Throws nothing

```

## static_assert
If we want some runtime condition to produce an error, then we can do it as in this example.
```cpp

static_assert (speed<C, “can’t go that fast”);

```
