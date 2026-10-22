# SYSCACHE_ONLY_MODE — cheat sheet

**What:** boot U-Boot entirely from the **24 MB L3 System Cache** used as RAM, **no DDR init**.
Axxia Lionfish (Cortex-A53, Nokia 3x), `bsp_u-boot_gen2`, branch `nokia_3x_images_SYSCACHE_outer_fixed`.  
**Why:** Customer had a requirement it is U-Boot toinit memory not SPL **before** DDR PHY training.

## Why L3
- L1 (per core, ~32K) / L2 (per cluster, ~1–2M) → too small, private.
- **L3 = 24 MB System Cache on the CCN interconnect** (codenames **DICKENS/SHELLEY**),
  **memory-side (outer), coherent for all masters** (CPU + GPDMA) → only level usable as RAM.
- inner = L1/L2 (core-side), **outer = L3** → branch name `..._outer_...`.

## 3 images on flash
Branch `nokia_3x_images`: **SPL / ATF(BL31) / U-Boot** as separate images (before: SPL+monitor
combined). `Boot ROM → SPL → ATF → U-Boot → Linux`.
Offsets (`axc6700.h`): U-Boot @1M, redundant @3M.

## Boot flow: standard vs SYSCACHE

Same TBBR BL skeleton (BL1→BL2→BL31→BL33). The difference: **BL2/SPL skips DDR and turns the
L3 into RAM**, so BL31+BL33 run from cache.

**Standard**
```mermaid
flowchart TD
  R[Reset: CPU0 enters Boot ROM] --> BL1[BL1 · Boot ROM · EL3/S]
  BL1 --> BL2["BL2 · u-boot-spl · EL3/S<br/>init DDR<br/>load BL31+BL33 → DRAM"]
  BL2 --> BL31[BL31 · Secure Monitor · EL3/S · in DRAM]
  BL31 --> BL33[BL33 · U-Boot · EL2/NS · in DRAM]
  BL33 --> OS[Hypervisor EL2 → OS EL1 → App EL0]
```

**SYSCACHE_ONLY_MODE** — SPL jumps to U-Boot at **EL3** (runs from L3, inits DDR there);
U-Boot drops to EL2 by **loading the Secure Monitor (BL31) on demand and calling it** — the
`eret` is in the monitor, which then returns control to U-Boot now at EL2/NS.
```mermaid
flowchart TD
  R[Reset: CPU0 enters Boot ROM] --> BL1[BL1 · Boot ROM · EL3/S]
  BL1 --> SPL["BL2 · u-boot-spl · EL3 · NO DDR<br/>start.S stays EL3 → board_init_f (spl.c)<br/>setup_security · L3→FULL · set_cluster_coherency<br/>init_l3 GPDMA 24M · page tables Outer Shareable<br/>enable D-cache · load U-Boot SPI→L3"]
  SPL -->|jump 0x0, still EL3| UB["BL33 · U-Boot · EL3 · runs from L3<br/>init_sequence_f: init_mem_axxia (DDR) · flush · memmove"]
  UB --> SW["switch_to_EL2_non_secure · common/board_f.c:825<br/>load Secure Monitor BL31 from flash 0x300000 → LSM+0x1000<br/>migrate SP_EL2 / VBAR_EL2 · entry(cfg)"]
  SW --> MON["Secure Monitor / BL31 (TF-A binary) · EL3<br/>set SCR_EL3.NS · SPSR_EL3=EL2 · ELR_EL3<br/>ERET EL3→EL2/NS → returns to U-Boot"]
  MON -->|back in U-Boot, now EL2/NS| UB2["U-Boot continues · EL2/NS<br/>boot kernel — spin-table releases secondaries"]
  UB2 --> K[Linux kernel · EL2/NS]
```

Diffs vs standard:
1. **BL2 turns the 24 MB L3 into RAM** instead of initing DDR; U-Boot is loaded into L3.
2. **U-Boot runs at EL3 from L3** and inits DDR there (`init_mem_axxia`). `start.S` enters at
   EL3 and stays (the `armv8_switch_to_el2` in `start.S` is under `MULTIENTRY`, slaves only).
3. **EL3→EL2 is done by loading BL31 on demand** — `switch_to_EL2_non_secure`
   (`common/board_f.c:825`) reads the Secure Monitor from flash `0x300000` into `LSM+0x1000`,
   pre-migrates `SP_EL2`/`VBAR_EL2`, then **calls it** (`entry(NULL, cfg)`). The **`eret` is in
   the monitor (TF-A/BL31) binary**, not in U-Boot — which is why it is not in the U-Boot
   source. The monitor erets EL3→EL2/NS and **returns to U-Boot** (comment *"We are now at EL2,
   non-secure state"* right after `entry()`). (The board's own `armv8_switch_to_el2()` at
   `axxia.c:75` is dead `#if 0`.)

Caveat: PSCI is disabled; secondaries come up via spin-table (`enable-method = "spin-table"`,
`92c327575a`).

## The sequence (`board_init_f`, `spl.c:1558–1612`)
0. **L3 → FULL** — `outer_cache.S` sets HN-F mode FULL (`__asm_enable_l3_cache`). Modes:
   OFF / SFONLY / HALF / FULL; 7 HN-F nodes (id 0x20–0x26) on CCN.
1. **`setup_security()`** — unlock CCN + GPDMA (secure/external boot). `secure.c:51`
2. **`set_cluster_coherency(c,1)`** — add clusters to coherency domain (must precede L3 use).
   `l3_coherency.c:37`
3. **`init_l3()`** — GPDMA-zero all 24 MB → allocate the lines. `spl.c:923`
4. **`mmu_configure(pgt, DISABLE_DCACHE)`** — page tables **Normal, cacheable, Outer
   Shareable** (the crux: outer-share = held/coherent at L3). MMU on, **D-cache still off**.
   `cache_v8.c` (`PMD_SECT_OUTER_SHARE`)
5. **`pt_walk(...)`** — prime TLB (RAM, DICKENS, UART, LSM). `spl.c:1581`
6. **enable D-cache** — `set_sctlr(|CR_C)` (cache AFTER TLB — safe MMU→TLB→cache order).
7. **`load_image_mem(CONFIG_UBOOT_OFFSET)`** — CPU0 copies U-Boot SPI→addr 0 → lands in L3.
   `spl.c:938`
8. **flush D$ / invalidate I$** — `.text` written via D$, fetched via I$.
9. **jump** — `entry=(void*)0x0; (*entry)(NULL,NULL)` → U-Boot runs from L3, no DDR.

## Killer bug (commit `12c9f97fc8`)
PC-relative literal `ldr x13,=(DICKENS+0x10)` → `ldr x13,[pc-0x110]` pulled the literal's cache
line **Modified**; `cleanup_before_linux()` then cleared **C/M** bits → dirty line **dropped**
(lost the DICKENS address). **Rule:** between disabling and flushing caches, touch **only local
(stack) data**. Fix: no PC-relative literals in that window + barriers.

## Key commits
`a379a81290` 3 images · `96e3ab5dbd` drop GPDMA, CPU-load · `cf06f3dab3` SH→outer + cluster
coherency · `12c9f97fc8` critical cache fix · `1ecab7fd13` working finally.
