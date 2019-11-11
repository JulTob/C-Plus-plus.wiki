# C style String

The C-style character string originated within the C language and continues to be supported within C++.
This string is actually a one-dimensional array of characters which is terminated by a `null` character `'\0'`. 
Thus a null-terminated string contains the characters that comprise the string followed by a `null`.

Initializing an Array of Chars will leave all the undefined values to `\0`



```cpp

char greeting[6] = {'H', 'e', 'l', 'l', 'o', '\0'};
char greeting[] = "Hello";

char name[10] {‘M’,’e’,’r’,’y’}
char name[10] {“Mery”}
  //  [M][e][r][y][\0][\0][\0][\0][\0][\0]

char name[] {“Mery”}
  //  [M][e][r][y][\0]

```