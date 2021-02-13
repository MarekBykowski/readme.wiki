[**HOME**](Home) -> [Yocto](Yocto)

The idea behind these undertakings is very simple: **facilitate BSP ARMv8 development without the ARM HW** from ROM bootloader all the way through to Linux OS.

To serve the purpose you need:
- SystemC simulator/s, either fvp_base or foundation_armv8. They can be downloaded from https://developer.arm.com/tools-and-software/simulation-models/fixed-virtual-platforms. Note though fvp_base is license-based, foundation_armv8 is free of charge and doesn't require such
- SW components, namely bl1 (ROM bootloader), bl2 (SPL U-Boot), bl3-1 (Secure Monitor), bl3-3 (U-Boot), Linux Kernel, device-tree, and rootfs and/or along. To build the SW components for fvp_base and/or foundation_armv8 follow [README](https://github.com/MarekBykowski/landing-teams-working-arm-arm-reference-platforms-manifest/blob/master/README.md)

> As Poky is an integration repository (built using a tool called combo-layer),  
> patches against the various components should be sent to their respective upstreams:
>  
> bitbake:  
>     Git repository: http://git.openembedded.org/bitbake/  
>     Mailing list: bitbake-devel@lists.openembedded.org  
>
> documentation:  
>    Git repository: http://git.yoctoproject.org/cgit/cgit.cgi/yocto-docs/  
>    Mailing list: docs@lists.yoctoproject.org  
>
> meta-poky, meta-yocto-bsp:  
>    Git repository: http://git.yoctoproject.org/cgit/cgit.cgi/meta-yocto(-bsp)  
>    Mailing list: poky@lists.yoctoproject.org  


References:  
[1] https://docs.yoctoproject.org   
