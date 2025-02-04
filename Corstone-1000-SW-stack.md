### Design overview

The base system architecture of the platform is created from three different types of systems: Secure Enclave, Host and External System. Each subsystem provides different functionality to overall SoC.  
![image](https://github.com/user-attachments/assets/b153ce5e-d426-40b1-8907-c13dc886364c)

### External System Cortex-M3 Firmware 

Recipe `$WORKSPACE/meta-arm/meta-arm-bsp/recipes-bsp/external-system/external-system_0.1.0.bb`

From the recipe we can see `External System Cortex-M3 Firmware` is taken from https://git.gitlab.arm.com/arm-reference-solutions/corstone1000/external_system/rtx

`Arm Corstone-1000 External System RTX RTOS` in turn uses `Cortex Microcontroller System Interface Standard (CMSIS)` as a git submodule to the git repository of https://git.gitlab.arm.com/arm-reference-solutions/corstone1000/external_system/rtx

The `Cortex Microcontroller System Interface Standard (CMSIS)` is https://github.com/ARM-software/CMSIS_5
