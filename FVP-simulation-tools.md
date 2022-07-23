[**HOME**](Home) -> [FVP simulation tools](FVP-simulation-tools)

For having a MODEL running you will need vncserver/client. Install [*tigerVNC*](https://help.ubuntu.com/community/VNC/Servers#TigerVNC) fopr xranrd support.  

```vncserver -list; vncserver -kill :1; vncserver```

https://developer.arm.com/documentation/ka001803/latest

```
alex@E103913-LIN:/usr/local/FlexNet/11-16-6$ ./lmutil lmdown -c license.dat
lmutil - Copyright (c) 1989-2019 Flexera. All Rights Reserved.

Port@Host            Vendors
1) 8224@E103913-LIN     armlmd

Are you sure (y/n)?  y
    1 FlexNet License Server shut down
alex@E103913-LIN:/usr/local/FlexNet/11-16-6$

alex@E103913-LIN:/usr/local/FlexNet/11-16-6$ nohup ./lmgrd -c license.dat -l my_logfile.log &
alex@E103913-LIN:/usr/local/FlexNet/11-16-6$ nohup: ignoring input and appending output to 'nohup.out'

alex@E103913-LIN:/usr/local/FlexNet/11-16-6$ ls -l my_logfile.log
-rw-rw-r-- 1 alex alex 6061 Oct  2 10:56 my_logfile.log
```