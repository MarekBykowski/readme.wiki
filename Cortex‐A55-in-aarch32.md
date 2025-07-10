### Intro

* by default `Yocto` (`meta-arm`) for the `fvp-base` platform model builds the SW for `fvp-base` `armv8.4-a` supporting `aarch64`. Whenever referenced `fvp-base` it is silently `fvp-base-arm64` (see `cluster0.has_arm_v8-4=1` for the version support below)

```
FVP_Base_RevC-2xAEMvA
...
--parameter bp.secureflashloader.fname=bl1-fvp.bin
--parameter bp.flashloader0.fname=fip-fvp.bin
--parameter bp.virtioblockdevice.image_path=core-image-minimal-fvp-base-arm32-20250630100348.rootfs.wic
--parameter cluster0.has_arm_v8-4=1
```

* if `fvp-base` in `aarch32` requested then we build for `armv7` and run it on `fvp=base-arm32`. Note `--parameter cluster0.cpu2.CONFIG64=0`

```
FVP_Base_RevC-2xAEMvA
...
--parameter bp.secureflashloader.fname=bl1-fvp.bin
--parameter bp.flashloader0.fname=fip-fvp.bin
--parameter bp.virtioblockdevice.image_path=core-image-minimal-fvp-base-arm32-20250630100348.rootfs.wic
--parameter cluster0.has_arm_v8-4=1
--parameter cluster0.cpu2.CONFIG64=0
```

* I have a variant, different branches on the git repo, in which Yocto supports for `armv8.2-a`

### Quickly build and run BSP on fvp-base

Clone `meta-arm` and `poky`
```
cd <your_path>
git clone -b arm-aem-scarthgap https://github.com/MarekBykowski/meta-arm.git
git clone -b arm-aem-scarthgap https://github.com/MarekBykowski/poky.git
```

Build
```
cd <your_path>/poky
source oe-init-build-env arm-aem-build
bitbake core-image-minimal
```

Run
```
cd <your_path>/poky
source oe-init-build-env arm-aem-build
./run.sh
```

![image](https://github.com/user-attachments/assets/f46b520a-efbc-47f5-98bc-1697034002dc)