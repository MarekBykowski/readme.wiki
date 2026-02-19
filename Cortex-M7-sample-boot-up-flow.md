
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

## Execution Paths Now Clear
### If code in ITCM:
Core → ITCM (direct, no cache, deterministic)

### If code in MAIN RAM:
Core → I-Cache → AXI → NoC → MAIN RAM

### If code in HyperRAM:
Core → I-Cache → AXI → NoC → qSPI → HyperBus → HyperRAM


This path is:
- Longer
- Higher latency
- Dependent on qSPI configuration
- Dependent on burst mode
- Dependent on dummy cycles

Why This Matters For Your Crash

Executing from HyperRAM means:
* Instruction fetch goes through I-Cache
* Cache miss triggers AXI burst
* AXI request goes through NoC
* Hits qSPI
* qSPI translates to HyperBus transaction
* HyperRAM returns data

If any of these is misconfigured:
* wrong latency
* no burst
* MPU region wrong
* cache disabled
* qSPI not in memory-mapped mode

→ HardFault / IBUSERR / PRECISERR

## If your Cortex-M7 (ARMv7-M) crashes when executing code from HyperRAM, this is almost always a cache + MPU + memory attribute issue — not the CPU itself.

### MPU not configured for executable memory

By default:
* External memory may be marked XN (Execute Never)
* Or as Device memory
* Or as Strongly Ordered

If MPU region is wrong → HardFault on first instruction fetch

Check:
* CFSR
* HFSR
* MMFSR