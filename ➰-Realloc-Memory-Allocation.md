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