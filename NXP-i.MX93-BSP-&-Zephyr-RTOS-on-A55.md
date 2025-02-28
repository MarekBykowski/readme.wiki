##  i.XM93

![image](https://github.com/user-attachments/assets/0e90c03a-8674-4c9a-a3f2-427675cdcc83)

![image](https://github.com/user-attachments/assets/09902daf-83f1-4039-99d0-f8b5ed123ecc)

Cortex-A55 is ARMv8.2-A

## BSP for i.XM93

### i.XM supports Yocto building

```
git clone https://gerrit.googlesource.com/git-repo
./git-repo/repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-scarthgap -m imx-6.6.52-2.2.0.xml
./git-repo/repo sync

DISTRO=fsl-imx-xwayland MACHINE=imx93evk-lpddr4-evk source imx-setup-release.sh -b build_imx93evk
```

![image](https://github.com/user-attachments/assets/27034247-5abe-43d7-81f6-695db7584d7f)

### Typical boot sequence for Cortex-A55

`BL0` (`BootROM`) –> `BL1` (`SPL u-boot`) –> `BL31` ( from `arm-trusted-firmware`) –> `BL33` (`u-boot`) –> `Linux kernel` -> `rootfs`

If Trusted Zone than there is OPTEE-OS and Trusted Apps.

![image](https://github.com/user-attachments/assets/36eec0fe-dc13-4055-927f-1488fedb9879)

### Image for Cortex-M33

Image for Cortex-M33 is built but Yocto but it is taken as binary 

```
$ pwd
/yocto/yocto-team/mbykowsx/imx-yocto-bsp/build_imx93evk
[mbykowsx@GNR-JF04-5350 build_imx93evk]$ find ../sources/ -name "*imx-m33-demos*"
../sources/meta-freescale/recipes-fsl/mcore-demos/imx-m33-demos_2.16.000.bb
../sources/meta-imx/meta-imx-bsp/recipes-fsl/mcore-demos/imx-m33-demos_2.16.000.bb
```

SRC_URI="https://www.nxp.com/lgfiles/NMG/MAD/YOCTO//imx93-m33-demo-2.16.000.bin;fsl-eula=true;name=imx93"

Click here https://www.nxp.com/lgfiles/NMG/MAD/YOCTO//imx93-m33-demo-2.16.000.bin

## RTOS on A55 in i.XM93 on Zephyr example

Typically Zephyr has the code to bring A55 up. It can though integrate some, eg. `bl31`.

![image](https://github.com/user-attachments/assets/46c06187-4103-4178-a925-7aa449de3ec7)

## Run Zephyr on FVP

`FVP` is `FVP_Base_RevC-2xAEMvA`