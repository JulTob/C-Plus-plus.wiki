# Command Line 


## Arguments
When you launch a program in the command line you can supply additional character sequences.
These are **command line arguments**.
```shell
copy file1 file2
```
You have to define the parameters for main()
```cpp
int main (int argc, char * argv[])
```
```cpp
argc: Number of arguments. Included program name.
argv: Array of char pointers.
    0: Program name
    1: First argument
    …
    argc-1 : Last argument
    argc: is the NULL pointer
```
You can actually rename them at will, actually. 
### Environment
Some Operating Systems allow a third parameter to access environment strings.


