```
# No reboot possible for the users
Cmnd_Alias  SHUTDOWN = /sbin/shutdown,/sbin/reboot,/sbin/halt,/sbin/poweroff
amangla  ALL=(ALL:ALL) ALL, !SHUTDOWN
csmx  ALL=(ALL:ALL) ALL, !SHUTDOWN
markhox  ALL=(ALL:ALL) ALL, !SHUTDOWN
rvranax  ALL=(ALL:ALL) ALL, !SHUTDOWN
svellipx  ALL=(ALL:ALL) ALL, !SHUTDOWN
tonyhunx  ALL=(ALL:ALL) ALL, !SHUTDOWN
tziyangx  ALL=(ALL:ALL) ALL, !SHUTDOWN
```