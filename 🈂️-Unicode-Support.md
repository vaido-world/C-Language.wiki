```
#include <stdio.h>
#include <stdlib.h>
#include <wchar.h>
#include <locale.h>

int main()
{
    const wchar_t hmm[] = L"äö";

    setlocale(LC_ALL, "");
    wprintf(L"%ls\n", hmm);
    wprintf(L"%lc\n", hmm[0]);
    wprintf(L"%i\n", wcslen(hmm));

    return 0;
}
```

https://stackoverflow.com/questions/14083706/iterating-through-a-char-array-with-non-standard-chars/14083757#14083757

### Emoji support
https://stackoverflow.com/questions/23915322/printing-a-smiley-using-c-in-netbeans
☺

### 
```

setlocale(LC_ALL, "");
setlocale(LC_ALL, ".65001");
char* res = setlocale(LC_ALL, ".UTF8");
```