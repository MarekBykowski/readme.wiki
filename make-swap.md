```
#!/bin/bash -e                                                             
                                                                           
cat /proc/swaps                                                            
if [[ ! -f /home/marek/yocto/swapfile.img ]]; then                         
        if=/dev/zero of=/home/marek/yocto/swapfile.img bs=1024 count=10M   
        mkswap /home/marek/yocto/swapfile.img                              
fi                                                                         
sudo swapon /home/marek/yocto/swapfile.img                                 
cat /proc/swaps                                                            
```