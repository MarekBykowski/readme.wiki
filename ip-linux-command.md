Show all interfaces
```
ip address show
```

Show only those up
```
ip address show up
```

Show only `eth0`
```
ip address show eth0
```

Assign `192.168.1.200/255.255.255.0`
```
ip address add 192.168.1.200/255.255.255.0 dev eth0
```

To delete `192.168.1.200/24` from device `eth0`
```
ip a del 192.168.1.200/24 dev eth0
```
```
ip link set dev enp1s0 down
ip link set dev enp1s0 up
```

Show arp --all
```
ip neigh show
```
