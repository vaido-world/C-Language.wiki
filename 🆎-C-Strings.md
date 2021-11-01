### Syntax: `char name_of_the_string[]` 

String data type is a character array that is commonly referred as a string of characters or a sequence of characters.


### Memory allocation
The string data type can be defined as mutable and immutable through the runtime.  
When the string data types are declared as character arrays (`char name[];`), then string is stored in a **stack segment**.  
if it’s a global or static variable then stored in **data segment**.  
```

char string[];        // Global variable, stored in the data segment.
char static string[]; // Global variable with static attribute, stored in the data segment.


int main(){
  char string[];         //Local variable, stored in the stack segment.
  char static string[];  //Local variable with static attribute, stored in the data segment.

  return 0;
}
```
Memory layout reference: https://www.geeksforgeeks.org/memory-layout-of-c-program/

#### Stack Example
In this example, the variable is allocated on the Stack Memory via Stack Memory allocation method.
```
// Declaration of the String Data Type in C that is not mutable on runtime.
// 1 char = 1 byte
// Declares 10 bytes of String (char array).
char[10] variableName;

char variableName = "123456789";
```
> ❕ Note: Does the variable really does not require to append a string terminator at the end?
```
// Initialisation of the String Data Type
// Declares 4 bytes of String.
char str[4] = {‘G’, ‘f’, ‘G’, '\0'}; /* '\0' is string terminator */
```
> ❕ Note: I can't remember the name of this declaration.


#### Heap Example

https://www.geeksforgeeks.org/storage-for-strings-in-c/




***
`~S~t~r~i~n~g~`