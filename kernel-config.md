1. `bitbake linux-yocto -c kernel_configme -f`  
2. The resulting .config file is located in `${WORKDIR}` under the `linux-${MACHINE}-${KTYPE}-build` directory
3. Copy and rename the resulting .config file (e.g. config.orig)
4. Run the menuconfig command: `bitbake linux-yocto -c menuconfig`
5. ~~Prepare a configuration fragment based on the differences between the two files~~  
`diff -Nurp config.orig .config | sed -n "s/^\+//p" > frag.cfg`
5. Prepare confoguration fragments. The resulting file fragment.cfg is placed in the ${[WORKDIR](https://docs.yoctoproject.org/ref-manual/variables.html#term-WORKDIR)}
`bitbake linux-yocto -c diffconfig`
6. Copy config fragment to where all the fragments (*build specific*)  
`cp frag.cfg ../layers/meta-arm/meta-arm-bsp/recipes-kernel/linux/arm-platforms-kmeta/bsp/arm-platforms/fvp/`
7. (*Build specific*) `vim ../layers/meta-arm/meta-arm-bsp/recipes-kernel/linux/arm-platforms-kmeta/bsp/arm-platforms/fvp.scc` and add `kconf hardware fvp/frag.cfg`
or
6 and 7 
```
FILESEXTRAPATHS:prepend := "${THISDIR}/${PN}:"
SRC_URI += "file://myconfig.cfg"
```
8. Another option is to create *.bbapened and add it in there:
```
FILESEXTRAPATHS_prepend := "${THISDIR}/files:"
SRC_URI += "file://frag.cfg"
```
Note, if you want to create a .bbappend check if they are parsed  
```
BBFILES += "${LAYERDIR}/recipes-*/*/*.bb \
            ${LAYERDIR}/recipes-*/*/*.bbappend"
```
9. Validate `bitbake linux-yocto -c kernel_configcheck -f`
10. `bitbake linux-yocto -c kernel_configme -f` and check if `${WORKDIR}/linux-${MACHINE}-${KTYPE}-build/.config` includes your change/s  