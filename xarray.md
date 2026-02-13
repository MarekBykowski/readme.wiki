It’s a sparse, scalable, tree-backed `array of pointers`

Eg. place `some_pointer2` at index `1000000000`.

Without allocating a billion elements.

Only the needed tree nodes are allocated.

```
#include <linux/xarray.h>

static DEFINE_XARRAY(my_xa);

void example(void)
{
    void *ptr;

    xa_store(&my_xa, 42, some_pointer1, GFP_KERNEL);
    xa_store(&my, 10, some_pointer2, GFP_KERNEL);
    xa_store(&my, 1000000000, some_pointer3, GFP_KERNEL);

    ptr = xa_load(&my_xa, 42);
    ptr = xa_load(&my_xa, 10);
    ptr = xa_load(&my_xa, 1000000000);
}
```