
```
                         Cortex-M7 (ARMv7-M, 500 MHz)
                    ┌──────────────┼──────────────┐
                    │              │              │
               I-TCM (32 KB)   D-TCM (32 KB)   AXIM (64-bit)
                64-bit port     2x32-bit port          │
                                                       │
                                           I-Cache 32 KB (64-bit)
                                           D-Cache 32 KB (32-bit)
                                                       │
                                                AXI Master
                                                       │
                                                 NoC @300 MHz
                                                       │
        ┌───────────────────────┬──────────────────────────┬────────────────────┐
        │                       │                          │                    │
   BOOT & LIB ROM         MAIN RAM (~5 MB)            qSPI Controller        Other AXI
      928 KB             (32/64-bit wide)                  │                  Slaves
                                                           │
                                                   Memory-Mapped
                                                     Interface
                                                           │
                                                   HyperRAM
                                                  (External)

```