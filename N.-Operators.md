

| operator | use | Just as |
|----------|-----|---------|
| **Arithmetic**| 
| + | plus 
| - | minus
| * | multiplication
| / | division
| % | modulus, reminder
| += |   x += y  | x = x + y
| -= |   x -= y  |  x = x - y
| ++ | x++  ++x  | x = x + 1 //after execution   x = x + 1 //before execution
| -- | x-- | x = x - 1
| *= | x *= y | x = x * y
| /= | x /= y | x = x / y
| %= | x %= y | x = x % y
| >>= |
| <<= |
| &=
| ^=
| \|=
|  **Logic** |
| == | Equal to
| != | Not equal to 
| < | Less than 
| > | Greater than 
| <= | Less than or equal to 
| >= | Greater than or equal to
| ! | Not
| && | And
| \|\| | Or


All the double operands are shortcircuited. && is an AND THEN and || is OR THEN. & is AND and | is OR.

# Comma operator ( , )
The comma operator (,) is used to separate two or more expressions that are included where only one expression is expected. When the set of expressions has to be evaluated for a value, only the right-most expression is considered.

For example, the following code:
```cpp
a = (b=3, b+2);
```
would first assign the value 3 to b, and then assign b+2 to variable a. So, at the end, variable a would contain the value 5 while variable b would contain value 3.


# Bitwise
```cpp

&        
AND            
Bitwise AND 


|        
OR            
Bitwise inclusive OR 


^        
XOR            
Bitwise exclusive OR 


~        
NOT            
Unary complement (bit inversion) 


<<
SHL            
Shift bits left 


>>    
SHR        
Shift bits right

```

# Pointers
```cpp
&
Áccess to


*
Accéss to


->


,


new 
delete



```


# Overloading
You can set new functionalities to operators as these examples:
```cpp

MyClass operator+(){/****/}

```

# sizeof
the hard standard function
```cpp
sizeof(variable_name);

sizeof(type_name);
```
returns the amount of memory in bytes occupied by variable_name. 
