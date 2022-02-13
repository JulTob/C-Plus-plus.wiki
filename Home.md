# C++
> # Guide

Programming is the design (planning & structure) and implementation (running)

## Program:
Sequence of instructions, an algorithm, to accomplish a task.

## Algorithm:
* Ordered
* Unambiguous (precise)
* Produce desired results
* Repeatable 

## ProgrammingLanguages
* Provide syntax rules
* Keywords
* Grammar rules (symbols and spacing) 
* Structure
* Built in functions 

## Introduction

C++ is a Compiled, middle-level,  weakly _but reinforced_, static , general purpose, case sensitive,  **unsafe**, manifest/inferred typed, statically typed/dynamically checked, _Flexible_ Language, Openly _Standardized_ by ISO. It’s portable, compatible _most of the time_ with C, and **well supported**. It is also usually remarked as the main **Object Oriented** Language, along with Java.   

This guide is concerned with how C++ implements certain concepts, but not in explaining these concepts. It also provides guides for coders. Other documentation can be found about the theory used.  

C++ **`source code`** (text) is converted by the **Compiler** into _Machine Code_ (binary data) and linked to the modules to make an **Executable File**.  

The basic unit of a C++ program is a **statement**.  

> `helloworld.cpp`
> ```Cpp
> #include <iostream>
> int main()
> {
>    std::cout << "Hello, world!\n";
>    return 0;
> }
> ```




> ## The Semicolon     ;
```Cpp
/*Instruction*/ ;
```
The semicolon is an instruction terminator. Divides logical entities. An _end of line_ is not a terminator.






> ## Comments
```Cpp
// For single line Comments.
/*  For tagging comments.   */ 
```