# Strings

In C they end in the `NULL` <sub>`=‘\0’`</sub>  character. In C++ standard library they do **not** _necessary_ do. Therefore, be careful with the library you use.

## Special characters
| Use | Char | |
|-----|------|-|
TAB | ‘\t’ ||
NULL|‘\0’|Null. String Terminator.
BEL|‘\a’|Rings a bell alert.
BS|‘\b’|Back Space.
HT|‘\t’|Horizontal tab
LF|‘\n’|Line Feed. New Line
VT|‘\v’|Vertical tab
FF|‘\f’|Form Feed
CR|‘\r’|Carriage Return
“|‘\”’ |Double Quote
‘|‘\’’|Single Quote
?|‘\?’|Question Mark
\ |‘\\\’|BackSlash
CONT|‘\’+newline|Continue string in next Line
Esc|‘\033’,27|Escape
EscSec| ‘\033[…’| Escape Sequences. Control Sequences  🐧: 👌,  🗔: ansi.sys
CLS|‘\033[2J’|Clear Screen


***


# String input / output
```cpp
#include <string>
using namespace std;
int main() {
   string user_name;
   cout << "Your name?";
   cin >> user_name;
   cout << "Hello " << user_name << "\n"
}
```

# Append strings
```cpp
 cout << user_name + " " + surname;
```

# Read Line
```cpp
end_at = "\n";
getline(cin, name, end_at);
```
reeds until a specific character.
```cpp
end_at = ",";
getline(cin, name, end_at);
```