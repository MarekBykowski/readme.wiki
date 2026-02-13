It’s a sparse, scalable, tree-backed `array of pointers`

Place `some_pointer` at index `42`.

```
#include <linux/xarray.h>

static DEFINE_XARRAY(my_xa);

void example(void)
{
    xa_store(&my_xa, 42, some_pointer, GFP_KERNEL);

    void *ptr = xa_load(&my_xa, 42);
}
```