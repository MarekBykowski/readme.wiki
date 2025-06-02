The way I managed to use my image was to uncompress, replace and compress back. Probably Yocto WIC can do it auto but had no time to investigate into it.

* Download image from correlium. The Image I have at the time of this write-up is `imx-image-full-imx93evk-5.15.52-2.1.0.zip`                                                           

```
<create dir>
[ -d pi ] || mkdir imx93                                                       
cd imx93; rm -rf *                                                             
cp ../imx-image-full-imx93evk-5.15.52-2.1.0.zip .                              
unzip imx-image-full-imx93evk-5.15.52-2.1.0.zip                                
       

* The `nand` within the image has to partitions. Use `losetup` 
> losetup is a tool for creating and managing loopback devices
>   losetup -P /dev/<loop device> /path/to/your/img
>   mount /dev/<loop device><partitionX> /dir_partitionX
>   mount /dev/<loop device><partitionY> /dir_partitionY


# Mount the firmware image and extract the kernel and device tree              
LO="$(losetup -f)"                                                             
mkdir boot                                                                     
losetup -P "${LO}" nand                                                        
mount "${LO}p1" boot                                                           
echo "cp <dtb> devicetree"                                                     
echo "Not needed for imx: zcat <kernel.img> > kernel"                          
                                                                               
mkdir rootfs                                                                   
mount "${LO}p2" rootfs                                                         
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

