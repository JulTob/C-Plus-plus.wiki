# Input

The predefined object **`cin`** is an instance of **`istream`** class. The `cin` object is said to be attached to the standard input device, which usually is the keyboard. The `cin` is used in conjunction with the stream extraction operator, which is written as `>>` which are two greater than signs as shown in the following example.

```cpp
int x ;
std::cin >> x;
std::cout << x;
std::cout << std::endl;
```
`Input`
```shell 
12↲
```
`Output`
```shell 
12
|
```




***





```cpp
int x , a ;
std::cin >> x >> a;
std::cout << x << ‘ ‘ << a << std::endl;
```
`Input`
```shell 
12↲
7↲
```
`Output`
```shell 
12 7
```




***


```cpp
#include <iostream>
 
using namespace std;
 
int main() {
   char name[50];
 
   cout << "Please enter your name: ";
   cin >> name;
   cout << "Hello " << name << endl;
 
}

```
`Output`
```shell 
Please enter your name:
```
`Input`
```shell 
John Doe↲
```
`Output`
```shell 
Hello John Doe 
```



***

# Numeric inputs
This process also works for numbers
```cpp
#include <iostream>
using namespace std;

int main() {
   int yourNumber
   cout << "Enter a number: ";
   cin >> yourNumber;
   cout << "Your number is. " << yourNumber << "\n";
}

```
