# Bit Fields
## Defining Bit Fields
```cpp

struct { unsigned namefield : bit_length;
         /*More fields*/} name ;



struct { unsigned Error: 1;
         unsigned Status: 2;} Flags;
/*...*/  Flags.Error=0;

```

## Defining Bitsets
```cpp
#ifndef _BITMAP_
#define _BITMAP_
#include <bitset>
/*...*/
string s = “/*01 at length*/”; s is the initial value
bitset<1024> bitset(s);
```