### CXL validation
- Yocto build for tailroed `QEMU` and `Simics`
  - BIOS?, intiramfs, Linux kernel, rootfs
- Yocto-CI:
  - `bitbake core-image-minimal -c testimage`
  - `oe-test` tool is a shell-like `testimage`
  - based on `yocto autobuilder 2` and `yocto autobuilder helper`
    - official `CI build system` used by the Yocto Project
    - `yocto-autobuilder2` = the engine
    - `yocto-autobuilder-helper` = the tools that operate and configure that engine
    - https://autobuilder.yoctoproject.org/typhoon/#/
- Docker/Singularity Containers

### ARM