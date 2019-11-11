# Flags and Manipulators

They alter the way the object works.

**Formatting** means setting these a certain way.

Call | Function
----:|:--------
std::fixed | Output as fixed Point
std::scientific | Output as scientific notation
std::defaultfloat | Default floating-point representation
std::oct | Octal Base 
std::hex | Hexadecimal Base
std::dec | Decimal Base
std::showbase  std::noshowbase  | Outputs the base prefix for hexadecimal and Octal 
std::left | Left Justified
std::right | Right Justified


`<iomanip>`  

Call | Function
----:|:--------
std::setprecision(n) | For floating point decimal precision. Default, 6. 
std::setw(n) | Output width with n characters for next item
std::setfill(c) | Fills extra space with character c



Call | Function
----:|:--------
showpos | Shows sign of numbers.
noshowpos | Hides sign of numbers.
uppercase | Capital in hexadecimal
nouppercase | Lowercase in hexadecimal
showpoint  noshowpoint | Print decimal digits.
int precision (int n) | Set precision in the processor.
int precision () const; | Returns the used precision. 



# for cout
#### `int width() const; `
Returns the minimum width for cout. 
#### `int width(int n);    setw(int n);    cout.width(int n)`
Set  cout width in console characters.
#### `int fill() const; `
Returns the fill character for cout (space?). 
#### `int fill(int ch);    setfill(int ch)`
Set  the fill character.


# `Example`
```cpp
string s(“spring flowers”);
cout << left
     << setfill(‘?’)
     << setw(20)
     << s;
```
```shell
spring flowers??????
```

#### `left        right        internal`
Align.



# for cin