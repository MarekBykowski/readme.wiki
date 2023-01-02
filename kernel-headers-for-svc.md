[**HOME**](Home) » Bit manipulation  

Exporting kernel headers for use by userspace https://www.kernel.org/doc/Documentation/kbuild/headers_install.txt  
Kernel header files are used by intermediate libraries (such as glibc or uClibc) and **not** usually directly by the apps:
* for ```make headers_install INSTALL_HDR_PATH=install-directory``` see here https://www.gnu.org/software/libc/manual/html_node/Linux.html
* for configuring and compiling the glibc ```--with-headers=directory``` see here https://www.gnu.org/software/libc/manual/html_node/Configuring-and-compiling.html

But if you really want to/have to use it directly here is a workaround:

1. ```make headers_install ARCH=x86 INSTALL_HDR_PATH=/home/xxbykowm/repos/cxl_run_qemu/workdir/linux-cxl/linux-cxl-apps```  
2. kernel installed header files to install. See below
```
xxbykowm@ubuntu:~/repos/cxl_run_qemu/workdir/linux-cxl/linux-cxl-apps$ ls
Makefile  README.md  cscope.files  cscope.out  cxl_app  cxl_app.c  cxl_app.o  include
```
3. A file implementing the symbols for IOCTL includes <linux/types.h> that are for the kernel, not user-space so that work it around by



```
diff --git a/include/cxl_mem.h b/include/cxl_mem.h
index 26138f5..decd5c6 100644
--- a/include/cxl_mem.h
+++ b/include/cxl_mem.h
@@ -7,8 +7,11 @@
 #ifndef _CXL_MEM_H_
 #define _CXL_MEM_H_
 
+#if __KERNEL__
 #include <linux/types.h>
-//#include "kernel_types.h"
+#else
+#include "kernel_types.h"
+#endif
```