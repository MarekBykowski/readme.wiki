### CXL validation
- Yocto build for tailroed `QEMU` and `Simics`
  - BIOS?, intiramfs, Linux kernel, rootfs
- Yocto-CI:
  - `bitbake core-image-minimal -c testimage`
  - `oe-test` tool is a shell-like `testimage`
  - based on `yocto autobuilder 2` and `yocto autobuilder helper`
    - official CI build system used by the Yocto Project
- Docker/Singularity

### ARM