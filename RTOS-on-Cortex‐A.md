## RTOS support for Cortex-A

We target two RTOS's, `ThreadX` and `Zephyr`.

### ThreadX

https://github.com/eclipse-threadx

~MCUXpresso SDK https://mcuxpresso.nxp.com/en~
~ThreadX and at al. are available as extention to `MCUXpresso IDE` https://nxp.flexnetoperations.com/control/frse/download?agree=Accept&element=6642171~

#### Try to run a sample project

- git clone --recursive https://github.com/azure-rtos/getting-started.git  
  `cd ~; git clone --recursive https://github.com/azure-rtos/getting-started.git`

- Use `vcpkg`, an open source package manager by Microsoft https://learn.arm.com/learning-paths/embedded-and-microcontrollers/vcpkg-tool-installation/. 
  - Do not follow the `vcpkg` howto from `threadx` as these are unprecise and won't work. Follow `vcpkg` the arm link above. Steps are:
  - Install
  `. <(curl https://aka.ms/vcpkg-init.sh -L)`
  - Init vcpkg
  `. ~/.vcpkg/vcpkg-init`
  - Go to `cd getting-started/NXP/MIMXRT1060-EVK` and use `vcpkg` against `vcpkg-configuration.json` there. This activates all tools specified by the configuration file
  `vcpkg-shell activate`

```
xxbykowm@ubuntu:~/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK$ vcpkg-shell activate
warning: vcpkg-artifacts is experimental and may change at any time.
A suitable version of node was not found (required v16.15.1).
Downloading https://nodejs.org/dist/v16.15.1/node-v16.15.1-linux-x64.tar.gz -> node-v16.15.1-linux-x64.tar.gz
Successfully downloaded node-v16.15.1-linux-x64.tar.gz
Extracting node...
Artifact                           Version   Status       Dependency Summary                                                        
microsoft:compilers/arm/gcc 2020.10.0 will install            GCC compiler for ARM CPUs.                                     
microsoft:tools/compuphase/termite 3.4.0     will install            Termite is an easy to use and easy to configure RS232 terminal.
microsoft:tools/kitware/cmake 3.20.1    will install            Kitware's cmake tool                                           
microsoft:tools/ninja-build/ninja 1.10.2    will install            Ninja is a small build system with a focus on speed.           

warning: microsoft:compilers/arm/gcc - Ensure libncurses5 is installed with your system package manager before running arm-none-eabi-gdb.
                                         [0/4] microsoft:compilers/arm/gcc
*          (progress unknown)           * unpacking /home/xxbykowm/.vcpkg/downloads/compilers.arm.gcc-2020.10.0-(21134CAA478BBF5352E239FBC6E2DA3038F8D2207E089EFC96C3B55F1EDCD618).tar

```

- Requires the json file defining all the tools required by the project




### Zephyr

https://github.com/zephyrproject-rtos

![image](https://github.com/user-attachments/assets/451b7d57-5012-4b8e-826f-bb7e215ae898)

`Zephyr` is already ported:
-  to `fvp_base_revc_2xaemv8a` https://docs.zephyrproject.org/latest/boards/arm/fvp_base_revc_2xaemv8a/doc/index.html
-  to `i.mx93` to run on one of the `Cortex-A55` cores (no-SMP) https://docs.zephyrproject.org/latest/boards/nxp/imx93_evk/doc/index.html