Set breakpoint, then run to it
```
hbreak -p cache_v8.c:setup_all_pgtables
```

Read the page table address, set a `watchpoint` there and print the memory afterwards
```
watch *0xfeff0000
x /4g 0xfeff0000
```

Print translation table at `EL2N` pointed to from `TTBR0_EL2`
```
mmu print EL2N_S1_TTBR0_EL2
```