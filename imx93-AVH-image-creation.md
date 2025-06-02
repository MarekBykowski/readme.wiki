The way I managed to boot my image with AVH was to uncompress, replace and compress back. Probably Yocto WIC can do it auto but had no time to investigate into it.

#### Download an image from `Correlium`

The Image I have at the time of the write-up is `imx-image-full-imx93evk-5.15.52-2.1.0.zip`                                                           

```
mkdir -p $HOME/imx93-components; cd !$
[ -d pi ] || mkdir imx93
cd imx93; rm -rf *
cp ../imx-image-full-imx93evk-5.15.52-2.1.0.zip .
unzip imx-image-full-imx93evk-5.15.52-2.1.0.zip
```

#### Use `losetup` to replace the artifacts

The zip contains `nand`. It is storage containing the artifacts to replace. `losetup` is a tool for creating and managing loopback devices. You typically work cycle as  
```
losetup -P /dev/<loop device> /path/to/your/img
mkdir <dir_partitionX>
mount /dev/<loop device><partitionX> <dir_partitionX>
<modify here>
umount /dev/<loop device><partitionX>
rm -rf <dir_partitionX>    
losetup -d /dev/<loop device>
```

#### Mount the boot and rootfs partions
```
LO="$(losetup -f)"
losetup -P "${LO}" nand
mkdir boot; mount "${LO}p1" boot
mkdir rootfs; mount "${LO}p2" rootfs
```

#### Replace what ever you want
#### Umount the remove the loop device
```
losetup -l
mount
umount boot; 
sudo rm -rf <dirs>
sudo losetup -d <loop device>                                                  
```
                                                                               
# create the Info plist that describes the model image                         
                                                                               
# zip image and its ready for use                                              
zip -r ../rpi4b-11.2-desktop.zip Info.plist nand devicetree kernel ramdisk.img 

