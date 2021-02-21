1. `bitbake linux-yocto -c kernel_configme -f`  
2. The resulting .config file is located in ${WORKDIR} under the linux-${MACHINE}-${KTYPE}-build directory
3. Copy and rename the resulting .config file (e.g. config.orig)
4. Run the menuconfig command: `bitbake linux-yocto -c menuconfig`
5. Prepare a configuration fragment based on the differences between the two files  
`diff -Nurp config.orig .config | sed -n "s/^\+//p" > frag.cfg`
6. `devtool find-recipe linux-yocto`
7. `make -p workspace/recipes/kernel-frags && make -p workspace/recipes/kernel-frags/files`
8. `cp <PATH>/frag.cfg workspace/recipes/kernel-frags/files
8. `vim workspace/recipes/kernel-frags/linux-yocto_%.bbappend` and add 
```
FILESEXTRAPATHS_prepend := "${THISDIR}/files:"
SRC_URI += "file://frag.cfg"
```
9. Validate `bitbake linux-yocto -c kernel_configcheck -f`
