## Data Segment
A data segment is a portion of the virtual address space of a program, which contains the global variables and static variables that are initialized by the programmer.

> 🗨️ Note that, the data segment is not read-only, since the values of the variables can be altered at run time.

This segment can be further classified into:
* the initialized read-only area. 
* the initialized read-write area.

For instance, the global string defined by `char s[] = “hello world”` in C and a C statement like `int debug=1` outside the main (i.e. global) would be stored in the **initialized read-write area**. 

And a global C statement like `const char* string = “hello world”` makes the string literal `“hello world”` to be stored in the **initialized read-only area** and the _character pointer variable string_ in the **initialized read-write area**.

![https://raw.githubusercontent.com/vaido-world/C-Language-Tutorial/master/images/wiki/adrawing.svg](https://raw.githubusercontent.com/vaido-world/C-Language-Tutorial/master/images/wiki/drawing.svg?updated)

## Footnotes
https://www.geeksforgeeks.org/memory-layout-of-c-program/  
https://www.youtube.com/watch?v=MKwe8WVJVzM  (9. Memory Layout Padraic Edgington)  
https://www.youtube.com/watch?v=jKcg3ze10Hk  (Understanding Static, Stack, and Heap Memory Regions (Examples in C) Jonathan Muckell)


