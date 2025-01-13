[**HOME**](Home) -> [Yocto](Yocto)

The idea behind these undertakings is very simple: **facilitate BSP ARMv8 development without the ARM HW underneath** from reset/ROM bootloader all the way up to Linux OS.

To serve the purpose you need:
- SystemC simulator/s, either fvp_base or foundation_armv8. They can be downloaded from https://developer.arm.com/tools-and-software/simulation-models/fixed-virtual-platforms. Note though fvp_base is license-based, foundation_armv8 is free of charge and doesn't require such
- SW components, namely bl1 (ROM bootloader), bl2 (SPL U-Boot), bl3-1 (Secure Monitor), bl3-3 (U-Boot), Linux Kernel, device-tree, and rootfs and/or along. To build the SW components for fvp_base and/or foundation_armv8 follow [README](https://github.com/MarekBykowski/landing-teams-working-arm-arm-reference-platforms-manifest/blob/master/README.md)

### Sample BootUp flow

![image](https://github.com/user-attachments/assets/03fd1f2d-5395-4547-b899-c5de07256f81)

### SoC architecture

![image](https://github.com/user-attachments/assets/d3782cd4-2681-4273-85e0-4f84564fa763)

Items:  

[[kernel config]]  
[[bitbake -c devshell]]  

References:  
[1] [[ARM Fast Models]]  
[2] https://docs.yoctoproject.org   
[3] Working with your own kernel sources https://docs.yoctoproject.org/kernel-dev/common.html#working-with-your-own-sources  
[4] What is Poky? [[Poky]]  
[5] Simple howto https://a4z.gitlab.io/docs/BitBake/guide.html  
[6] Yocto qemu https://docs.yoctoproject.org/dev-manual/qemu.html  
[7] Common tasks, eg. customizing image, adding/updating recipe https://docs.yoctoproject.org/dev-manual/common-tasks.html  
