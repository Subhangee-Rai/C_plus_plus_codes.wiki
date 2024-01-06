# Functions
- allow you to organize your code into modular, reusable units.
- declare a function before using it.
- Function prototype:  a declaration of a function that tells the compiler about the function's name, return type, and the types of its parameters.
- Function overloading 

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/d09837c1-4000-41bf-bdfc-80ca8d2c259d)

- Inline Functions:Using the inline keyword suggests to the compiler that it should insert the function's code directly at the calling location. 

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/0994462e-e029-48f8-a6d2-d646f9628be8)

- Actual Parameters (Arguments):These are the values that are passed to a function during its call.
- Formal Parameters:These are the variables declared in the function definition that receive the values from the actual parameters.
- Actual & formal parameters can have same name.

# Call by Value & Call by Reference
- Call by Value: the actual value (or a copy of the value) of the argument is passed to the function.
- The function cannot modify the actual values of the arguments.
 
![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/8a56125d-41bf-4557-b644-cfd10e6aba35)

- Call by Reference: the memory address (reference) of the actual parameter is passed to the function.
- The function has direct access to the original data.
- The function can modify the actual values of the arguments.
- Useful for complex data types or situations where you want to avoid the overhead of copying large amounts of data.

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/64da61b0-2779-4b56-908b-0aef373e8247)

# Inline functions
- Why isn't it advisable to use inline functions for every function in C++, despite their potential to reduce the cost associated with function calls?
- while inline functions can offer performance benefits by reducing function call overhead, they are not a one-size-fits-all solution. Developers need to consider factors like code size, debugging, and readability when deciding whether to use inline functions.
- Inline functions are expanded directly at the call site, which can result in increased code size.
- Inlining large or frequently used functions can increase compilation time.
- Not recommended when recursion or static variables are involved.
- The decision to inline a function is ultimately made by the compiler.It may choose not to inline a function if it determines that inlining would not provide a significant performance benefit.

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/3501f7ea-d20b-4c4d-af1c-e5f34eaed858)

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/435035d2-e91c-480c-959d-a4c3a2e9f808)


# Default parameters
-All default arguments should be in the extreme right of all parameters.

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/e64fcadf-8f9a-4006-b7c5-28a0c8860965)

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/b27f264f-6e18-43ab-a5e3-f17ba3082ac2)

# Constant arguments 
- When a parameter is declared as const, it indicates that the value of the parameter cannot be modified within the function.
- Mostly used when reference variables and pointers are used.

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/516798f9-7454-4010-967c-ae5d1778f37c)

# Recursion
