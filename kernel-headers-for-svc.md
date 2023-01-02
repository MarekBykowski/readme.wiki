[**HOME**](Home) » Bit manipulation  

Exporting kernel headers for use by userspace https://www.kernel.org/doc/Documentation/kbuild/headers_install.txt  
Kernel header files are used by intermediate libraries (such as glibc or uClibc) and **not** usually directly by the apps:
* for ```make headers_install INSTALL_HDR_PATH=install-directory``` see here https://www.gnu.org/software/libc/manual/html_node/Linux.html
* for configuring and compiling the glibc ```--with-headers=directory``` see here https://www.gnu.org/software/libc/manual/html_node/Configuring-and-compiling.html