[**HOME**](Home) » [**Linux Kernel facilities**](linux-kernel-facilities) » [**Virtualization in ARM**](Virtualization-in-ARM) » XEN

XEN from Xlinix wiki really good https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842530/XEN+Hypervisor  
https://www.linaro.org/blog/on-the-performance-of-arm-virtualization/  
https://wiki.xenproject.org/wiki/Xen_ARM_with_Virtualization_Extensions#Booting_Xen  
https://git.yoctoproject.org/cgit/cgit.cgi/meta-arm/tree/meta-arm-autonomy/documentation/arm-autonomy-quickstart.md

## XEN HOWTO:  

Linux needs to be built with the following options enabled:  
```
CONFIG_XEN  
CONFIG_HVC_DRIVER  
CONFIG_HVC_XEN  
```
