## RTOS support for Cortex-A

We target two RTOS's, `ThreadX` and `Zephyr`.

### ThreadX

https://github.com/eclipse-threadx

~MCUXpresso SDK https://mcuxpresso.nxp.com/en~
~ThreadX and at al. are available as extention to `MCUXpresso IDE` https://nxp.flexnetoperations.com/control/frse/download?agree=Accept&element=6642171~

#### Try to run a sample project

- git clone --recursive https://github.com/azure-rtos/getting-started.git
```
cd ~; git clone --recursive https://github.com/azure-rtos/getting-started.git
```
- https://github.com/eclipse-threadx/getting-started/blob/master/NXP/MIMXRT1060-EVK/vscode.md  
- Use `vcpkg`, an open source package manager by Microsoft https://learn.arm.com/learning-paths/embedded-and-microcontrollers/vcpkg-tool-installation/. 
  - it requires the json file defining all the tools required by the project
- Do not follow the `vcpkg` init howto from threadx as these are unprecise and won't work. Follow `vcpkg` init from arm reference
- Start VS Code (`code`) and go for `File` -> `Open Workspace From File...` and browse for `~/eclipse-threadx/getting-started/NXP/MIMXRT1060-EVK/mimxrt1060.code-workspace`
- Build and run





### Zephyr

https://github.com/zephyrproject-rtos

![image](https://github.com/user-attachments/assets/451b7d57-5012-4b8e-826f-bb7e215ae898)

`Zephyr` is already ported:
-  to `fvp_base_revc_2xaemv8a` https://docs.zephyrproject.org/latest/boards/arm/fvp_base_revc_2xaemv8a/doc/index.html
-  to `i.mx93` to run on one of the `Cortex-A55` cores (no-SMP) https://docs.zephyrproject.org/latest/boards/nxp/imx93_evk/doc/index.html