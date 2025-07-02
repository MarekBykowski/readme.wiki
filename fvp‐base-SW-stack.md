
### BSP components

[[u‐boot]]  
[[Linux kernel]]  


### Extra test/training layer

Add extra training layer to `conf/bblayers.conf` in your build dir
```
${YOCTOROOT}/../meta-arm-training
```


When you make any changes to BSP components and want to rebuild it is enough to
```
bitbake trusted-firmware-a
```

See u-boot's config
```
bitbake -c listtasks u-boot
bitbake u-boot -c showconfig
```

Other config plays are described here https://github.com/MarekBykowski/meta-cxl/wiki/kernel-.config-in-Yocto