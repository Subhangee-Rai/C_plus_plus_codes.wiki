# Basics of c++
- developed by  Bjarne Stroustrup

### Advantages :
1. Portable
2. high level
3. OOPs support ( supports both procedural & oops )
4. Portable 
5. Standard Template Library (STL): provides a rich set of generic algorithms and data structures, saving development time and promoting code reuse.
6. Open source
7. Compatibility with C: allowing for the integration of existing C codebases and leveraging C libraries seamlessly.

### Points
- C++ is a compiled language
- iostream : to take i/p & giving o/p ( & many other), part of STL (Standard template library)
- main function is the entry point of any program .
- '<<' is the insertion operator, it is used to insert data into the cout stream (cout).
- '>>' is the extraction operator (cin). 
- return 0 :  The value 0 is returned to the operating system, indicating successful execution. Non-zero values typically indicate an error.

### Variables 
- containers to hold values/ data in a program 
- The lifetime of a variable is the duration during which the variable exists in the program's memory. It begins when the variable is declared and ends when it goes out of scope.
- follows identifier rules
- Constants are variables whose values do not change during program execution, 'const' keyword is used to declare those variables.
- Some variables may be modified during the program (mutable), while others remain constant (immutable).
- In C++ data type of a variable is known at compile-time. 
- C++ supports pointer variables, which store memory addresses (allow for dynamic memory allocation and manipulation).
- Local & Global variables can have same name.

### Comments
- ignored by compilers, used to give additional information to the users about the code.
- Supports two type of comments : 
1. Single-line comments, marked by //.
2. Multi-line comments, enclosed between /* and */.
- Comments can be used for debugging purposes, allowing developers to temporarily disable or comment out sections of code without removing them.
- If you nest a multi-line comment inside another multi-line comment, it will be treated as a single multi-line comment.
eg : /*hello
       //bye
       //hiiii
     */

### Data Types
- Has 3 types of data types : 
1. built-in
2. user defined(structure, union, enum)
3. derived
- Enums allow you to define a set of named integer constants. In output give the index & not the string.
eg : enum Color { RED, GREEN, BLUE };
Color myColor = GREEN;
- Type modifiers like signed, unsigned, short, and long can be used to modify the properties of integer types.
- Type casting allows converting one data type to another. It can be implicit or explicit.
eg : double x = 5.67;
int y = static_cast<int>(x);
- The auto keyword allows the compiler to automatically deduce the data type based on the initializer.
Example: auto result = 42;
- to check the data type : include typeinfo library & the use command type(variable).name(),
- boolean data types : true(1), false(0)

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/2393300e-aae9-43bc-8264-7bf607815a1e)

(differs in different architectures , this is for 64 bits)


