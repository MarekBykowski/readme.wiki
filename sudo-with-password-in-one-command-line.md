```
echo <passwd> | sudo -S <command>
```

without password

```
$ sudo vim /etc/sudoers
$USER ALL=(ALL) NOPASSWD: ALL
```