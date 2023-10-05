```
ip address show
ip address add 192.168.1.200/255.255.255.0 dev enp1s0
ip link set dev enp1s0 down
ip link set dev enp1s0 up
```

Show arp --all
```
ip neigh show
```
