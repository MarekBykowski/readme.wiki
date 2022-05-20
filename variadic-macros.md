`#define eprintf(format, ...) fprintf (stderr, format, __VA_ARGS__)`

If the variable argument (...) empty, you would have gotten a syntax error. You are better off with _##_ token paste operator has a special meaning in the macro

`#define eprintf(format, ...) fprintf (stderr, format, ##__VA_ARGS__)`