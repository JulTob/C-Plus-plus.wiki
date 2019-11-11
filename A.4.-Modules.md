# Modules
```cpp
module;
/***/
export module Vector //Defining “Vector” modulus
export class Vector {/***/}
Vector::Vector( int i){  //Initializator
      :elem{ new double[s], sz{s} 
}

```



## Import, don’t include

We can call the export module with `import`. 
This is better than `#include` because it doesn’t just copy. 

A module is compiled only once. 
Two modules can be imported without changing their meaning. 
It’s not transitive, as it isolates the private functionalities.

> _“The effects [of imported modulation] on Maintainability and compile time performance can be spectacular.”_   
Bjarne Stroustrup


```cpp
/*Header*/
import Vector;
/***/
```



