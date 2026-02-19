
```
                    Cortex-M7
             ┌─────────┼──────────┐
             │         │          │
           ITCM      DTCM       AXIM
                                   │
                             I-Cache / D-Cache
                                   │
                            AXI Interconnect
                                   │
        ┌────────────┬────────────┬─────────────┐
        │            │            │             │
   On-chip SRAM   Radar ACC    HyperRAM    Peripherals
```