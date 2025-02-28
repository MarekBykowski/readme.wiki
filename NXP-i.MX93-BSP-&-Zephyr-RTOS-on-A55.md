##  i.XM93

![image](https://github.com/user-attachments/assets/0e90c03a-8674-4c9a-a3f2-427675cdcc83)

![image](https://github.com/user-attachments/assets/09902daf-83f1-4039-99d0-f8b5ed123ecc)

Cortex-A55 is ARMv8.2-A

## BSP for i.XM93

### Typical boot sequence for Cortex-A55

BL0 (BootROM) –> BL1 (SPL u-boot) –> BL31 (arm-trusted-firmware) –> BL33(u-boot) –> Linux kernel -> rootfs

If Trusted Zone than there is OPTEE-OS and Trusted Apps.

![image](https://github.com/user-attachments/assets/36eec0fe-dc13-4055-927f-1488fedb9879)

### i.XM supports Yocto building

```
git clone https://gerrit.googlesource.com/git-repo
./git-repo/repo init -u https://github.com/nxp-imx/imx-manifest -b imx-linux-scarthgap -m imx-6.6.52-2.2.0.xml
./git-repo/repo sync

DISTRO=fsl-imx-xwayland MACHINE=imx93evk-lpddr4-evk source imx-setup-release.sh -b build_imx93evk
```

![image](https://github.com/user-attachments/assets/27034247-5abe-43d7-81f6-695db7584d7f)


### But we want RTOS on A55

All the boot-up is done in Zephyr. It doesn't use typically any external BSP component.

![image](https://github.com/user-attachments/assets/46c06187-4103-4178-a925-7aa449de3ec7)
