# Output

The predefined object `cout` is an instance of `ostream` class. The `cout` object is said to be "connected to" the standard output device, which usually is the display screen. The `cout` is used in conjunction with the stream insertion operator, which is written as << which are two less than signs as shown in the following example.

The C++ compiler also determines the data type of variable to be output and selects the appropriate stream insertion operator to display the value. The `<<` operator is overloaded to output data items of built-in types integer, float, double, strings and pointer values.

```cpp
std::cout << “Hello world”;
std::cout <<’\n’
          <<’\t’<< “Hello world” 
          <<’\n’;
int x = 10;
std::cout << x ;
std::cout << std::endl;
```
```shell 
Hello world
    Hello world
10
|
```

***

```cpp
std::cout << "Hello\tWorld\n\n";
```
```shell 
Hello    world


|
```
***
```cpp

#include <iostream>
 
using namespace std;
 
int main() {
   char str[] = "Hello C++";
 
   cout << "Value of str is : " << str << endl;
}

```
```shell 
Value of str is : Hello C++
|

```


The insertion operator `<<` may be used more than once in a single statement as shown above and `endl` is used to add a new-line at the end of the line.
