# Streams: Input / Output


## IoStream

The Library `IOStream` defines:  
`cin` is the standard input object (keyboard buffer)  
`cout` is the standard output object (console)  
`cerr` the un-buffered standard error stream  
`clog` the buffered standard error stream.  

It needs of the header:

```cpp
#include <iostream>
```
From the  Standard Library.


## IoManIp

This file declares services useful for performing formatted I/O with so-called parameterized stream manipulators, such as `setw` and `setprecision`.
```cpp
#include <iomanip>
```

##  `>>` and `<<`

The operators for bit shifting (did you notice?) are overwritten in the iostream library. They actually return a reference to an object. The resolution is left to right.


`Push in`
```cpp
[stream] << 
```


`Push from`
```cpp
[stream] >>
```