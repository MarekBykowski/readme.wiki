Break at vectors
```
hbreak -p mb_vectors
```

`vectors` is a global variable. It is written to `X0` (`adr X0, vectors`). Make sure the instruction got executed and then read on the `X0`
```
info registers x0
print /x $x0
```

Save the x0 as it will get clobbered soon.
```
newvar $vectors = $x0 
```

```
newvar $current_el_with_sp0 = $vectors
newvar $current_el_with_sp1 = $vectors +0x200
newvar $lower_el_using_aarch64 = $vectors +0x400
newvar $lower_el_using_aarch32 = $vectors +0x600
```

Show assembly
```
disassemble $current_el_with_sp0 +0x200
disassemble $current_el_with_sp1 +0x200
disassemble $lower_el_using_aarch64 +0x200
disassemble $lower_el_using_aarch32 +0x200
```