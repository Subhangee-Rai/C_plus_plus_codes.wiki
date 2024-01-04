# Pointers
- A pointer is a variable that stores the memory address of another variable.
- Pointers can point to variables, functions, objects, array &  can store address of another pointer.

![image](https://github.com/Subhangee-Rai/C-_codes/assets/105161854/5912561b-16be-4b22-b66c-7101f32f7207)

- so ptr will store address of variable & *ptr will give value stored at that address.
- address of variable is assigned to a pointer using "&".
- Pointers can be assigned a special value nullptr to indicate they are not pointing to any valid memory location.
- Pointers can be incremented or decremented to navigate through memory.
- new operator is used to dynamically allocate memory on the heap.
Example: int* arr = new int[5];
- delete operator is used to free the memory allocated by new.
Example: delete[] arr;
- Pointers can also point to functions.
- Arrays and pointers are closely related, and the array name itself acts as a pointer to the first element.
- Pointers can be declared as const to make the pointer itself immutable.
- Pointers and references serve similar purposes but have differences in syntax and behavior.References are often considered safer as they cannot be nullptr.


# Arrays
- An array is a collection of elements of the same data type, stored in contiguous memory locations.
- Declared with a specified data type followed by square brackets [].
- Arrays can be initialized at the time of declaration or later.
- The size of an array is fixed and defined at the time of declaration.
- Accessing an index outside the bounds of the array leads to undefined behavior.
- Can have more than 1 dimension.
- Arrays can be passed to functions as parameters.When passed to a function, an array decays into a pointer to its first element.
- The size of a statically declared array can be obtained using sizeof(array) / sizeof(array[0]).

# Structures

# Unions 

# Enum