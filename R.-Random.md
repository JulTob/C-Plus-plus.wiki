# Header
```cpp
#include <cstdlib>
```
# Seeding
You MUST seed before calling Rand
```cpp
void srand(int seed);

//Examples
// with #include <ctime>
srand(time(NULL));
```
# Function prototype
```cpp
int rand();
```