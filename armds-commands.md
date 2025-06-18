`info memory` from u-boot (el2ns)

```
info memory
1:  y   SP:0x0000000000000000   SP:0xFFFFFFFFFFFFFFFF   rw, nocache, verify Memory accessed using secure world physical addresses
2:  y   S:0x00000000            S:0xFFFFFFFF            rw, nocache, verify Memory accessed using secure world addresses
3:  y   NP:0x0000000000000000   NP:0xFFFFFFFFFFFFFFFF   rw, nocache, verify Memory accessed using normal world physical addresses
4:  y   N:0x00000000            N:0xFFFFFFFF            rw, nocache, verify Memory accessed using normal world addresses
5:  y   H:0x00000000            H:0xFFFFFFFF            rw, nocache, verify Memory accessed via hypervisor address
6:  y   EL3:0x0000000000000000  EL3:0xFFFFFFFFFFFFFFFF  rw, nocache, verify Memory accessed using EL3 addresses
7:  y   EL2N:0x0000000000000000 EL2N:0xFFFFFFFFFFFFFFFF rw, nocache, verify Memory accessed using normal world EL2 addresses
10: y   EL2N:0x0000000088000000 EL2N:0x00000000880001B7 cache               [.text]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
11: y   EL2N:0x00000000880001B8 EL2N:0x0000000088000D67 cache               [.efi_runtime]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
12: y   EL2N:0x0000000088001000 EL2N:0x000000008804F3D7 cache               [.text_rest]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
13: y   EL2N:0x000000008804F3D8 EL2N:0x0000000088060356 cache               [.rodata]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
14: y   EL2N:0x0000000088060370 EL2N:0x00000000880629EF cache               [.data]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
15: y   EL2N:0x00000000880629F0 EL2N:0x00000000880629F7 cache               [.got]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
16: y   EL2N:0x00000000880629F8 EL2N:0x0000000088062A0F cache               [.got.plt]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
17: y   EL2N:0x0000000088062A10 EL2N:0x00000000880651EF cache               [__u_boot_list]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
18: y   EL2N:0x000000008806FB80 EL2N:0x000000008807A0EF cache               [.bss]/home/ubuntu/yocto/poky/arm-aem-build/tmp/work/fvp_base-poky-linux/u-boot/2024.01/build/u-boot
8:  y   EL1S:0x0000000000000000 EL1S:0xFFFFFFFFFFFFFFFF rw, nocache, verify Memory accessed using EL1 secure world addresses
9:  y   EL1N:0x0000000000000000 EL1N:0xFFFFFFFFFFFFFFFF rw, nocache, verify Memory accessed using EL1 normal world addresses
```