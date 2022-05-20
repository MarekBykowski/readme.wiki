[**HOME**](Home) » [**Linux Kernel facilities**](linux-kernel-facilities) » gcc attribute format

format (archetype, string-index, first-to-check)  
where _string-index_ is the number of the argument to check against, eg. if it is _const char *_, then the arguments starting from _first-to-check_ will be checked if are _const char *_, if not GCC will complain.

```
#include <stdio.h>

extern char *myFormatText1 (const char *, ...);
extern char *myFormatText2 (const char *, ...) __attribute__((format(printf, 1, 2)));

int main(void) {
  int a, b;
  float c;

  a = 5;
  b = 6;
  c = 9.099999;

myFormatText1("Here are some integers: %d , %d\n", a, b); // No type checking. Types match.
myFormatText1("Here are some integers: %d , %d\n", a, c); // No type checking. Type mismatch, but no warning.

myFormatText2("Here are some integers: %d , %d\n", a, b); // Type checking. Types match.
myFormatText2("Here are some integers: %d , %d\n", a, c); // Type checking. Warning: 181-D: argument is incompatible...
```