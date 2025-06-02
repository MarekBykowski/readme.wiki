The way I managed to boot my image with AVH was to uncompress, replace and compress back. Probably Yocto WIC can do it auto but had no time to investigate into it.

#### Download an image from `Correlium`

The Image I have at the time of the write-up is `imx-image-full-imx93evk-5.15.52-2.1.0.zip`                                                           

```
<create dir>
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

#### Mount the boot partion
```
LO="$(losetup -f)"                                                             
mkdir boot                                                                     
losetup -P "${LO}" nand                                                        
mount "${LO}p1" boot                                                           
                  
#### Mount the rootfs partition
```
mkdir rootfs
mount "${LO}p2" rootfs
```
```
echo "cp <dtb> devicetree"                                                     
echo "Not needed for imx: zcat <kernel.img> > kernel"                          

echo "run any changes to rootfs"                                               
                                                                               
cat << 'EOF'                                                                   
# List all loop devices                                                        
sudo losetup -l                                                                
mount                                                                          
sudo umount <mountpoitns>                                                      
sudo rm -rf <dirs>                                                             
sudo losetup -d <loop device>                                                  
EOF                                                                            
                                                                               
# create the Info plist that describes the model image                         
                                                                               
# zip image and its ready for use                                              
zip -r ../rpi4b-11.2-desktop.zip Info.plist nand devicetree kernel ramdisk.img 

