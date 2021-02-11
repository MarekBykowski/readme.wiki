[**HOME**](Home) -> [Yocto](Yocto)

The idea behind these undertakings is very simple: **facilitate BSP ARM development without the ARM HW** from early power-on up to Linux Kernel and rootfs.

To simulate aspects of ARMv8 two items are required:
- SystemC simulator/s, ether fvp_base or foundation_armv8. They can be downloaded from https://developer.arm.com/tools-and-software/simulation-models/fixed-virtual-platforms. Note though fvp_base requires a license, foundation_armv8 is free of charge and doesn't require such
- SW components, namely bl1 (ROM bootloader), bl2 (SPL U-Boot), bl3-1 (Secure Monitor), bl3-3 (U-Boot), Linux Kernel, device-tree, and rootfs and/or along. To build the SW components for fvp_base and/or foundation_armv8 follow [README](https://github.com/MarekBykowski/landing-teams-working-arm-arm-reference-platforms-manifest/blob/master/README.md)

References:  
[1] https://docs.yoctoproject.org   
