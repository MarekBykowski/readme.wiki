Set breakpoint, then run to it
```
hbreak -p cache_v8.c:setup_all_pgtables
```

Read the page table address, set a `watchpoint` there and print the memory afterwards
```
watch *0xfeff0000
x /4g 0xfeff0000
```
Upon filling in the translation tables `x /4g 0xfeff0000` may return
```
EL2N:0x00000000FEFF0000:  0x0060000000000401	0x0060000040000401	0x0000000080000711	0x00000000C0000711
```

`0x0060000000000401` is a block descriptor. Let us decipher it. Bits [54], [53], [10], [0] are set, the remaining are cleared. OA (Output Address) noted below is on bits [74:42]. It is 0 so that VA 0 translates to PA 0.

![image](https://github.com/user-attachments/assets/a7f2b681-7354-4c85-aa5e-c96d7650709d)

Print translation table at `EL2N` pointed to from `TTBR0_EL2`
```
mmu print EL2N_S1_TTBR0_EL2
```