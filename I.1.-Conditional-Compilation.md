# Conditional Compilation

The `#ifdef` preprocessor directive allows the preprocessor to check whether a value has been previously `#defined`. If so, the code between the `#ifdef` and corresponding `#endif` is compiled. If not, the code is ignored.

`#ifndef` works in the opposite way.

`main.cpp`
```cpp
#ifdef USE_ME
std::cout << “You called Use_Me before” << std::endl;
#endif

#ifndef USE_ME
std::cout << “You Never called Use_Me before” << std::endl;
#endif

int main() {/***/} //This will be chaos
```

This is used for headers. The only “normal” and widespread application of **defines**. Because it belongs in the preprocessor. 