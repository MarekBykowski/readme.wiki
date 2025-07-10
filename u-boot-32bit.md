### Add symbols and tell the debugger where the sources are

```
add-symbol-file /home/ubuntu/yocto/poky/arm32-aem-build/tmp/work/fvp_base_arm32-poky-linux-gnueabi/u-boot/1_2022.04-r0/build/u-boot
directory /home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/git
```

If u-boot relocated add relocation offset to the symbols. Read it from the console.
```
add-symbol-file /home/ubuntu/yocto/poky/arm32-aem-build/tmp/work/fvp_base_arm32-poky-linux-gnueabi/u-boot/1_2022.04-r0/build/u-boot 0x76fb5000
```

### Fix mmu translations in u-boot

First, find out how to write/read on the c15 system/control registers `B3.17 Organization of the CP15 registers in a VMSA implementation`


