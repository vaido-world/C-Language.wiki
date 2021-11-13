This is incomplete discussion on how to filter out a String.

```
#include <stdio.h>

int main()
{
    char buffer[32];

    printf("Type: ");
    scanf("%[a-zA-Z0-9_-.]",buffer);
    printf("Input: '%s'\n",buffer);

    return(0);
}
```