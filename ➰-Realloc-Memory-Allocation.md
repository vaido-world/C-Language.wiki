**Example**
```
tmp = realloc(orig, newsize);
if (tmp == NULL)
{
    // could not realloc, but orig still valid
}
else
{
    orig = tmp;
}
```
### realloc
**Examination**
> **On success**, returns the pointer to the beginning of newly allocated memory.  
> To avoid a memory leak, the returned pointer must be deallocated with free() or realloc().  
> **On failure**, returns a null pointer.  [[source]](https://en.cppreference.com/w/c/memory/calloc#Return_value)

**Useful Comment**
> You are correct that directly assigning the return value of realloc to your only copy of the original 
> pointer is a bad practice. Not only do you lose the ability to free the memory if realloc failed (I 
> would call this the lesser issue); you also lose the data that your pointer pointed to.

> For some programs this may not matter (e.g. if you're just going to terminate and abort the entire 
> operation on allocation failures, which may or may not be acceptable practice, and which is a whole 
> topic in itself) but in general you need to first store the result of realloc to a separate temp 
> variable, and only overwrite the original pointer variable after you check that it succeeded. [[source]](https://stackoverflow.com/questions/38213123/is-it-good-coding-practice-to-assign-the-address-returned-by-realloc-to-the-sa/38213241#38213241)

