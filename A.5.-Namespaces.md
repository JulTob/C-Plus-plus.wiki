# Namespaces



Declaring a namespace prevents collision between libraries. 
As every function uses a prefix header to be called from its source.

A sophisticated (really) method is to use the reserved word `inline` to encapsulate code within a namespace.


```cpp

namespace ns_name { /*declarations*/ };

inline namespace ns_name { /*declarations*/ }; 

namespace { /*declarations*/} ;

ns_name::name 

using namespace ns_name; 

using ns_name::name; 

namespace name = qualified-namespace ; 

namespace ns_name::inline

```

To define a Namespace by name we can follow this example.
```cpp
namespace My_Lib {
auto MyFunction(){return 0};
int MyVar = 0;
auto MyFunction2();
/***/
} 
/***/

auto My_Lib::MyFunction(){return 1};

/***/

x = My_Lib::MyFunction();

```


Then we call it either two ways.
Qualifying or scoping.


There are different ways of declaring a Namespace.



##### `Named definition` 
```cpp
namespace ns_name {/***/}
```
##### `Inline definition` 
```cpp
inline namespace ns_name {/***/}
```
##### `Unnamed definition` 
```cpp
namespace {/***/}
```
##### `Qualifying` 
```cpp
My_Lib::MyFunction();
My_Lib::MyVar=1;
```
##### `Scoping` 
```cpp
using My_Lib::MyFunction;
MyVar = MyFunction();
```

##### `Scope Resolution Operator` 
```cpp
::
```
##### `Set Scope` 
```cpp
namespace My_Lib {
   /**Here My_Lib works**/
}
```


We can, as well, gain access to all names in the standard-library namespace.
```cpp
using namespace std;
```



Or any other namespace or functions from a namespace.
```cpp

using namespace My_Lib;
using namespace My_Lib::MyFunction;

```