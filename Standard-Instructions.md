SIR does not enforce instruction names, any instructions are allowed as long as the target supports them.
Here is a reference to the standard instructions you should use to generate or compile SIR. 
Note: It is OK to not support any of these instructions when creating a compile target, but the more you support, the more languages will be able to compile to your target.
Note: Supporting these instructions on a target does not need to be one to one. add float32 float32 can be compiled to xadd32

This reference is in the format: `name type,... = description `
Types can be of any size, and the size support depends on the compile target.

## SIR constructs
* GOTO block = Jumps to a block in the method
* RETURN return_type_of_method = Exits out of the method and returns a value
## Memory
* SALLOC type reference = Allocate a type on the stack and assign to the target reference
* SFREE reference = Free the data of the reference on the stack(must be LIFO)
* HALLOC type reference = Allocate a type on the heap and assign to the target reference
* HFREE reference = Free the data of the reference on the heap
* GALLOC type reference = Allocate a type on the garbage collector and assign to the target reference
* MEMADR reference pointer = Set the pointer to the memory address of the reference
* GETMEM pointer reference = Dereference a pointer by setting the reference to the value of the memory the pointers location points to
### Important Node: A pointer is a reference to an unsigned int that represents a memory address, a reference is a compile-time construct that represents a portion of data(that will be in memory at runtime).
## Control flow
* NEXTIF boolean = Run the next instruction only if the boolean is true
//todo more here
## LOGIC
* OR boolean boolean boolean = Perform a logical or between two booleans to a target boolean(third)
* AND boolean boolean boolean = Perform a logical AND between two booleans to a target boolean(third)

# This page is under construction!
