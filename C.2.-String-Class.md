# String Class

```cpp
#include <string>
using namespace std;
```


use | output | Explanation
---:|:------:|:-----------
string strngV | string | Declaration
string strngV( “string” ); | string | Definition, with value “string”
.size() | int | Returns the size of the string. Number of characters.
.length() | int | Returns the length of the string. Number of characters.
“str1” + “str2” | string | Concatenate.
=+ ”string” | string | Concatenates strings. At the end.
getline (cin,s) | process | Gets line from standard stream and saves into s. <iostream>
.insert (position_int, stringV) | string | Inserts without overwriting, but sliding, at the position_int place.
.insert (position_int, stringV, from_int, lengthOfStr_int) | string | # Inserts overwriting, at the position_int place. From from_int, with length lengthOfStr_int.
.erase (from_int, quant_int) | string | Deletes, from the from_int+1 from int starting at 0 ,quant_int number of characters.
.erase (quant_int) | string | Deletes from the first character a quant_int number of characters.
.erase () | string | Deletes all characters in the string.
.find (“string”) | int| Returns first iteration of the input string “string” in the base string.
.rfind (“string”) | int | Returns last iteration of the input string “string” in the base string.
cout << string1 | | Outputs String1 in console
strcat() | | Concatenate two strings
