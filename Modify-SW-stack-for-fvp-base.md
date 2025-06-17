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
```