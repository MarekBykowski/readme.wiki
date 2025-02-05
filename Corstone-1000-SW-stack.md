## Design overview

The base system architecture of the platform is created from three different types of systems:
- `Secure Enclave`
- `Host System`
- `External System`

Each subsystem provides different functionality to overall SoC.  

![image](https://github.com/user-attachments/assets/b153ce5e-d426-40b1-8907-c13dc886364c)

For time being I have only delved into `Hello World` in `ARM Keil` for External System. Read on

### External System 

#### External System Cortex-M3 Firmware 

Recipe `$WORKSPACE/meta-arm/meta-arm-bsp/recipes-bsp/external-system/external-system_0.1.0.bb`

From the recipe we can see that `External System Cortex-M3 Firmware` is taken from https://git.gitlab.arm.com/arm-reference-solutions/corstone1000/external_system/rtx

The repository uses the components from `Cortex Microcontroller System Interface Standard (CMSIS) version 5` https://github.com/ARM-software/CMSIS_5 as a git submodule, namely:
- **CMSIS Real-Time Operating System (RTOS) components**
- **CMSIS Core**

The full stack of `CMSIS ver. 5` is:
 - **CMSIS-RTOS2: RTX 5 is now available for IAR, GCC, ARM Compiler 5, ARM Compiler 6**
 - CMSIS-RTOS2: FreeRTOS adoption (release) is available https://github.com/ARM-software/CMSIS-FreeRTOS
 - **CMSIS-Core: compiler agnostic features extended to simplify transition on LLVM based front-end**
 - CMSIS-Core-A: preview of the CMSIS-Core for Cortex-A                         
 - Coming soon: CMSIS-RTOS2 for Cortex-A                                       

So that the `External System Cortex-M3 Firmware` takes two out of five components of `CMSIS ver. 5`

`RTX 5` is described here https://www.keil.com/arm/rl-arm/kernel.asp

###