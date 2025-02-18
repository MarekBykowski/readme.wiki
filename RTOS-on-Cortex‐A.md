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
  - Go to the git repo cloned  
  `cd getting-started/NXP/MIMXRT1060-EVK` 
  - and use `vcpkg` against `vcpkg-configuration.json` there. This activates and downloads all tools specified by the configuration file  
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
Deactivating: /home/xxbykowm/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK
Activating: /home/xxbykowm/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK
```
  - switch to `./tools` there and run `rebuild.sh`

```
xxbykowm@ubuntu:~/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK/tools$ ./rebuild.sh 
mb: /home/xxbykowm/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK
-- Using ARM GCC from path = /home/xxbykowm/.vcpkg/downloads/artifacts/vcpkg-ce-default/compilers.arm.gcc/2020.10.0/bin
-- Using ARM GCC from path = /home/xxbykowm/.vcpkg/downloads/artifacts/vcpkg-ce-default/compilers.arm.gcc/2020.10.0/bin
-- The C compiler identification is GNU 10.2.1
-- The CXX compiler identification is GNU 10.2.1
-- The ASM compiler identification is GNU
-- Found assembler: /home/xxbykowm/.vcpkg/downloads/artifacts/vcpkg-ce-default/compilers.arm.gcc/2020.10.0/bin/arm-none-eabi-gcc
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /home/xxbykowm/.vcpkg/downloads/artifacts/vcpkg-ce-default/compilers.arm.gcc/2020.10.0/bin/arm-none-eabi-gcc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /home/xxbykowm/.vcpkg/downloads/artifacts/vcpkg-ce-default/compilers.arm.gcc/2020.10.0/bin/arm-none-eabi-g++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- THREADX_ARCH: cortex_m7
-- THREADX_TOOLCHAIN: gnu
-- Using custom tx_user.h file from /home/xxbykowm/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK/lib/threadx/tx_user.h
-- NXD_ENABLE_AZURE_IOT - defined
-- Read version from /home/xxbykowm/eclipse-threadx/getting-started/shared/lib/netxduo/addons/azure_iot/azure-sdk-for-c/sdk/inc/azure/core/az_version.h
-- AZ_SDK_VERSION_MAJOR 1
-- AZ_SDK_VERSION_MINOR 3
-- AZ_SDK_VERSION_PATCH 2
-- AZ_SDK_VERSION_PRERELEASE 
Target Distribution Undefined, setting default 'RTOS_BASE'
Seting distribution RTOS_BASE
Merging platform asc_config.h.in
-- target architecture: ARM
-- setTargetCompileOptions for target asc_security_core
-- Using '-Wpedantic' flag for compilation as warning only for target asc_security_core
-- setTargetCompileOptions for target iot_security_module
-- Using '-Wpedantic' flag for compilation as warning only for target iot_security_module
-- Using custom nx_user.h file from /home/xxbykowm/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK/lib/netxduo/nx_user.h
-- Configuring done
-- Generating done
-- Build files have been written to: /home/xxbykowm/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK/build
[1210/1211] Linking C executable app/mimxrt1060_azure_iot.elf
Memory region         Used Size  Region Size  %age Used
  m_flash_config:         512 B         4 KB     12.50%
           m_ivt:        1088 B         4 KB     26.56%
    m_interrupts:          1 KB         1 KB    100.00%
          m_text:      378440 B      8183 KB      4.52%
          m_data:         12 KB       128 KB      9.38%
         m_data2:      177888 B       768 KB     22.62%
[1211/1211] cd /home/xxbykowm/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK/build/app && /home/xxbykowm/.vcpkg/d...efault/compilers.arm.gcc/2020.10.0/bin/arm-none-eabi-objcopy -Oihex mimxrt1060_azure_iot.elf mimxrt1060_azure_iot.hex
```


### Zephyr

https://github.com/zephyrproject-rtos

![image](https://github.com/user-attachments/assets/451b7d57-5012-4b8e-826f-bb7e215ae898)

`Zephyr` is already ported:
-  to `fvp_base_revc_2xaemv8a` https://docs.zephyrproject.org/latest/boards/arm/fvp_base_revc_2xaemv8a/doc/index.html
-  to `i.mx93` to run on one of the `Cortex-A55` cores (no-SMP) https://docs.zephyrproject.org/latest/boards/nxp/imx93_evk/doc/index.html

#### Run Zephyr on Cortex-A FVP simulator

`Zephyr` is thourought documentation that you can rely on. Follow `Getting Started Guide` https://docs.zephyrproject.org/latest/develop/getting_started/index.html#

In the doc the steps decribe `Install the Host Dependencies`, run `west` (for managing multiple Git repositories under a single directory using a single file, called the `west manifest`), `Install the Zephyr SDK` and `Build & Run`

In addtition of running `Zephyr` on `FVP` you can run it on `QEMU` as well shipped along with the `Zephyr SDK`.

`QEMU` -> `~/zephyr-sdk-0.17.0/sysroots/x86_64-pokysdk-linux/usr/bin/qemu-system-i386`
`FVP` -> `/home/xxbykowm/Downloads/Base_RevC_AEM_Fast_Models_11.26/Base_RevC_AEMvA_pkg/models/Linux64_GCC-9.3/FVP_Base_RevC-2xAEMvA`

Create two files facilitating running "Hello World" on QEMU and FVP/home/xxbykowm/Downloads/Base_RevC_AEM_Fast_Models_11.26/Base_RevC_AEMvA_pkg/models/Linux64_GCC-9.3/FVP_Base_RevC-2xAEMvA

```
cat << 'EOF' >> run_hello_on_qemu.sh
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr              
west build -p always -b qemu_x86 samples/hello_world
west -v build -t run                                
EOF
chmod +x run_hello_on_qemu.sh
```

```
cat << 'EOF' >> run_hello_fvp_cortex-a.sh
export ARMFVP_BIN_PATH=~/Downloads/Base_RevC_AEM_Fast_Models_11.26/Base_RevC_AEMvA_pkg/models/Linux64_GCC-9.3
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr                                          
west build -p always -b fvp_base_revc_2xaemv8a samples/synchronization          
west -v build -t run
EOF
chmod +x run_hello_fvp_cortex-a.sh
```



