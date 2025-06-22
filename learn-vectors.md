`vectors` is a global variable. It is written to `X0` (`adr X0, vectors`). Read it on
```
info registers x0
print /x $x0
```

Save the x0 as it will get clobbered soon.
```
newvar $vectors = $x0 
```

Show assembly
```
disassemble $vectors +0x200
```