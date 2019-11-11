# Standard Libraries

## Use

When using Standard libraries avoid using .h extensions, always. 
They are no longer supported.


## To work with Characters

The Libraries and their functionalities for character manipulation are:

:spiral_notepad: Note: c is the input variable
```cpp
#include <ctype>
#include <cctype> 
```
<sub>c is the character variable</sub> 

|       use  | output | Explanation    |
|-----------:|:------:|----------------|
| isalpha(c) | bool   | is c a letter? |
| islower(c) | bool   | is c a lower letter?
| isupper(c) | bool | is c a capital letter?
| isdigit(c) | bool | is c a decimal digit?
| islalnum(c) | bool | is c a letter or digit?
isspace(c) | bool | is c a space character?
isprint(c) | bool | is c printable?
toupper(c) | char | Capitalize c if is lower letter.


***


```cpp
#include <conio.h>
```
|       use  | output | Explanation    |
|-----------:|:------:|----------------|
| kbhit() | int | 0 if no keyboard was pressed.|
| getch() | int   | returns the character code. Also in unsafe conditions and exceptions.

```cpp

if ( kbhit() != 0 ) {  //Gets a char 
   c = getch();        //if the keyboard was pressed
   /***/
}

```