# SYSCACHE_ONLY_MODE — booting U-Boot from the L3 System Cache, with no DDR

Booting U-Boot entirely out of the **L3 System Cache** used as RAM, **without initializing
DDR**. Developed on Axxia (Lionfish, Cortex-A53; Nokia 3x), U-Boot BSP repo
`bsp_u-boot_gen2`, branch `nokia_3x_images_SYSCACHE_outer_fixed`.

Use case: bring the platform up far enough to run U-Boot (diagnostics, secure provisioning,
field recovery) **before** external DRAM is trained — DDR PHY training is slow and
failure-prone, so for these flows we skip it and run from cache.

---

## Why the L3 (and not L1/L2)

Axxia Lionfish is Cortex-A53. Cache hierarchy:

| level | where | size | usable as RAM? |
|-------|-------|------|----------------|
| **L1** | per core, split I$/D$ | ~32 KB + 32 KB | no — tiny, per-core, private |
| **L2** | per A53 cluster, unified | ~1–2 MB | no — too small, cluster-local |
| **L3 / System Cache** | on the **CCN interconnect** (Arm CoreLink; codenames **DICKENS** / **SHELLEY**) | **24 MB** | **yes** |

The L3 is a **memory-side** (outer) cache on the interconnect, shared and coherent for every
master — CPU and GPDMA alike. It is the only level that is (a) large enough (24 MB) to hold
U-Boot, and (b) system-wide/coherent, so it can stand in for DRAM.

`inner` vs `outer` (Arm terminology): inner = L1/L2 near the core, **outer = L3/system
cache** on the way to memory. Hence the branch name `..._outer_...`.

---

## Three images on flash

The branch is `nokia_3x_images` because the boot firmware is laid out as **three separate
images** on SPI-NOR (commit `a379a81290` — *"Updates to SPL, ATF, Uboot as a separate images
on flash"*). Before that commit SPL was combined with the secure monitor (fewer images to
load); this split them:

```
Boot ROM (on-chip)
   → SPL             small loader (runs in on-chip SRAM, then uses L3)
   → Secure Monitor / ATF (BL31)   EL3 runtime: PSCI, secure services
   → U-Boot (BL33)   normal world
   → Linux
```

Flash layout (`include/configs/axc6700.h`):

```
offset 0                                    : SPL
CONFIG_UBOOT_OFFSET        = 1 MB  (:1632)  : U-Boot (primary)
CONFIG_UBOOT_OFFSET_REDUND = 3 MB  (:1634)  : U-Boot (redundant)
+ ATF at its own offset
```

Splitting them costs the SPL more work (more images to load) — which is what the rest of the
SYSCACHE work handles.

---

## Enabling the feature

```c
/* include/configs/axc6700.h:358 — off by default */
/*#define SYSCACHE_ONLY_MODE*/
```
```make
# board/axxia/axc6700/config.mk:21
ifdef SYSCACHE_ONLY_MODE
KBUILD_CFLAGS += -DSYSCACHE_ONLY_MODE
endif
```

---

## The boot sequence

All orchestration is in **`board/axxia/common/spl.c:1558–1612`** (`board_init_f`, the
`#ifdef SYSCACHE_ONLY_MODE` block). Each step below: **why**, then the code, with
**file:line**.

### Step 0 — put the L3 into FULL mode · `board/axxia/common/outer_cache.S`

**Why:** the L3 is not "always RAM". Each **HN-F** node (Home Node – Fully coherent; these
manage the L3 and the snoop filter) has a mode. To hold data, every HN-F must be **FULL**.

```asm
/*  0b00 OFF  |  0b01 SFONLY (snoop filter only, holds NO data)
    0b10 HALF |  0b11 FULL   (full capacity — L3 holds data = usable as RAM)  */

set_outer_cache_state:                 ; write mode w0 to every HN-F node
    mov  x10, 0x20                     ; node_id = first HN-F
1:  mov  x11, 0x10000
    mul  x11, x10, x11                 ; node base = 0x10000 * node_id
    mov  x12, #0x10                    ; +0x10 = mode-select register
    movk x12, #0x40, lsl #32           ; + CCN base (0x40_00000000 on XLF; 0x80.. on 56xx)
    add  x11, x11, x12
    str  w0, [x11]                     ; >>> write the mode <<<
    add  w10, w10, 1
    cmp  w10, 0x27
    ble  1b                            ; node_id 0x20..0x26 → 7 HN-F nodes
    dsb  sy ; isb
    ; ... then a second loop polls status at +0x18, bits [3:2], until == w0
```
Wrappers used elsewhere:
```asm
__asm_enable_l3_cache  : mov x0, 3 (FULL)   ; "turn L3 into RAM"
__asm_disable_l3_cache : mov x0, 0 (OFF)
__asm_flush_l3_cache   : OFF then FULL       ; toggle = flush/reinit
__diable_ecc_parity_l3 : set bit in hnf_cfg_ctrl (offset 0x0) → disable L3 ECC/parity
```

### Step 1 — unlock CCN/GPDMA access · `board/axxia/axc6700/secure.c:51` (`setup_security`)

**Why:** in external/secure boot the CCN registers and the **GPDMA** are not accessible.
Without unlocking them the L3 init and transfers fault.

```c
/* spl.c:1564 */
if (0 != setup_security())
    acp_failure(__FILE__, __func__, __LINE__);
```

### Step 2 — add clusters to the coherency domain · `board/axxia/axc6700/l3_coherency.c:37` (`set_cluster_coherency`)

**Why:** the L3/snoop filter must *know about the cluster*, or CPU writes to L3 are not
tracked and go incoherent/lost. **Must happen before validating L3 lines.**

```c
/* spl.c:1567, 1570 */
if (0 != set_cluster_coherency(3, 1)) acp_failure(...);   /* cluster 3, state 1 = Add */
if (0 != set_cluster_coherency(1, 1)) acp_failure(...);   /* cluster 1 */
```
Internals (`l3_coherency.c`): write the cluster's bit-mask to the **SDCR** of each node
(DVM `0x00` + HN-F `0x20..0x27`), `+0x210` = add / `+0x220` = remove, poll `+0x200`:
```c
offset = (shelley_base | (sdcr_offsets[i] << 16));   /* shelley_base = DICKENS */
if (state) writel(mask, offset + 0x210);             /* ADD to coherency */
else       writel(mask, offset + 0x220);             /* remove */
do { value = readl(offset + 0x200); ... } while (retries-- && !done);
```
`mask` comes from `bit_by_cluster[]` (cluster → CCN bit).

### Step 3 — allocate/zero all 24 MB of L3 · `board/axxia/common/spl.c:923` (`init_l3`)

**Why:** L3 lines must be *allocated* (every location touched) so the cache starts holding
them. Done with **GPDMA**, writing zeros across the whole 24 MB (16M + 8M).

```c
void init_l3(void) {
    unsigned int buffer[64] __attribute__((aligned(16)));   /* GPDMA needs 16-byte align */
    memset(buffer, 0, sizeof(buffer));
    for (output = 0; output < (SZ_16M + SZ_8M); output += sizeof(buffer))
        gpdma_xfer((void *)output, (void *)buffer, sizeof(buffer), 1);
}
/* spl.c:1573 */  init_l3();
```

### Step 4 — page tables: Outer Shareable + cacheable · `arch/arm/cpu/armv8/cache_v8.c` (`mmu_configure`)

**Why:** this is the crux (commit `cf06f3dab3`). The RAM region (0–1 GB) must be mapped
**Normal, cacheable, Outer Shareable** — only *Outer Shareable* makes writes be held and kept
coherent at the **outer (L3)** level, not just inner (L1/L2).

```c
/* spl.c:1577 */  mmu_configure((u64*)pgt, DISABLE_DCACHE);

/* cache_v8.c — the attribute change */
set_pgtable_section(page_table, j, j << SECTION_SHIFT,
                    MT_NORMAL, PMD_SECT_OUTER_SHARE);   /* was NON_SHARE / INNER_SHARE */
```

**Why `DISABLE_DCACHE` here?** This step only turns on **address translation (MMU)**, with
the **D-cache still off**. Caching is enabled separately in Step 6, *after* the TLB has been
primed (Step 5) — the safe "MMU → TLB → cache" ordering: translation must be live so `pt_walk`
fills the TLB with the Outer-Shareable attributes, but you do not want to cache yet while the
cache regime (L3 FULL, cluster coherency, allocated lines) is still being established.

Note a quirk in `mmu_configure` (`cache_v8.c:127`): it computes `sctlr` with/without `CR_C`
from the flag, but the final line re-reads the register and only ORs in `CR_M`:
```c
if (flags == DISABLE_DCACHE) sctlr &= ~CR_C; else sctlr |= CR_C;   /* local var only */
set_sctlr(get_sctlr() | CR_M);   /* re-reads HW, sets ONLY the MMU bit */
```
so the C-bit computation is never written back — the D-cache stays off regardless, and Step 6
is the real enable.

### Step 5 — force TLB fills · `board/axxia/common/spl.c:1581–1586` (`pt_walk`)

**Why:** before enabling the D-cache, make sure key mappings (RAM, DICKENS, UART, USB, LSM)
are already in the TLB, so the first access does not page-walk at a bad moment.

```c
pt_walk(0ULL, (uint64_t)16 * SZ_1G);
pt_walk(DICKENS, 8);
pt_walk(UART0_ADDRESS, 8);
pt_walk(AXXIA_USB0_BASE, 8);
pt_walk(LSM, SZ_256K);
```

### Step 6 — enable the D-cache · `board/axxia/common/spl.c:1589–1590`

**Why:** only now — L3 FULL, cluster coherent, lines allocated, page tables Outer Shareable —
turn on the D-cache (bit **C** in `SCTLR`). From here CPU writes land in L3.

```c
set_sctlr(get_sctlr() | CR_C);
invalidate_dcache_all();
```

### Step 7 — load U-Boot from SPI into (cacheable) RAM = L3 · `board/axxia/common/spl.c:938` (`load_image_mem`)

**Why:** CPU0 reads the image from SPI-NOR and writes it to address 0, which is
cacheable + Outer Shareable → it **lands in L3**.

```c
/* spl.c:1596 */  load_image_mem(CONFIG_UBOOT_OFFSET);

/* load_image_mem: a write to address 0 is swallowed (/dev/null), so split the first word */
spi_flash_read(flash, offset, 4, (void*)0x100);
*(uint32_t *)0 = *(uint32_t *)0x100;             /* first 4 bytes separately */
spi_flash_read(flash, offset+4, size-4, (void*)4);
/* optional gunzip if the image is compressed */
```

### Step 8 — flush D$ / invalidate I$ before the jump · `board/axxia/common/spl.c:1598–1599`

**Why:** U-Boot `.text` was written through the **D-cache**; the CPU fetches instructions
through the **I-cache**. Clean data to the fetch point and invalidate the I-cache.

```c
__asm_flush_dcache_level(0 /*L1*/, 0 /*clean&inval*/);
__asm_invalidate_icache_all();
```

### Step 9 — jump to U-Boot (running from L3) · `board/axxia/common/spl.c:1593,1601`

```c
entry = (void (*)(void *, void *))0x0;   /* U-Boot sits at address 0 in L3 */
(*entry)(NULL, NULL);                    /* jump — no DDR */
```
(The jump-to-monitor variant is `jump_to_monitor()` · `board/axxia/common/spl.c:757`.)

---

## The killer bug (commit `12c9f97fc8`)

Files: `board/axxia/common/outer_cache.S`, `arch/arm/cpu/armv8/cache.S`,
`arch/arm/include/asm/system.h`, `board/axxia/common/spl.c`.

The L3 (outer cache) management used a PC-relative literal load:

```asm
ldr x13, =(DICKENS + 0x10)    ; compiled to:  ldr x13, [pc-0x110]
```

That load pulled the cache line **containing the literal** (at `pc-0x110`, which held the
`DICKENS` address) into the **Modified** state — dirty, not coherent with memory or other
caches. Then the generic `cleanup_before_linux()` cleared the **C and M** bits (disabling the
caches), and that dirty line was **dropped** — taking the `DICKENS` define with it.

**Lesson:** between disabling caches and flushing them you must touch **only local (stack)
data** — nothing that lives in a cache line that could be evicted. Fix: no PC-relative
literals in that window, plus memory barriers around the instruction invalidation and L3
management.

This is the one-screen summary the commit message itself spells out — a concrete example of
cache coherency states (Modified/MOESI), the `SCTLR` C/M bits, the hazard window during cache
teardown, and AArch64 literal pools.

---

## One-line summary

> FULL L3 (`outer_cache.S`) → unlock CCN/GPDMA (`setup_security`) → add clusters to coherency
> (`set_cluster_coherency`) → allocate 24 MB of lines (`init_l3` via GPDMA) → page tables
> **Outer Shareable, cacheable** (`mmu_configure`) → force TLB (`pt_walk`) → enable D-cache →
> load U-Boot from SPI (it lands in L3) → flush D$ / invalidate I$ → **jump, no DDR**.

## File / symbol index

| what | file:line |
|------|-----------|
| orchestration (`board_init_f`) | `board/axxia/common/spl.c:1558–1612` |
| L3 HN-F mode control | `board/axxia/common/outer_cache.S` |
| `setup_security` | `board/axxia/axc6700/secure.c:51` |
| `set_cluster_coherency` | `board/axxia/axc6700/l3_coherency.c:37` |
| `init_l3` | `board/axxia/common/spl.c:923` |
| page-table Outer Shareable | `arch/arm/cpu/armv8/cache_v8.c` (`set_pgtable_section`) |
| `load_image_mem` | `board/axxia/common/spl.c:938` |
| `jump_to_monitor` | `board/axxia/common/spl.c:757` |
| config define / build flag | `include/configs/axc6700.h:358`, `board/axxia/axc6700/config.mk:21` |
| flash offsets | `include/configs/axc6700.h:1632,1634` |

Key commits (branch `nokia_3x_images_SYSCACHE_outer_fixed`, `bsp_u-boot_gen2`):
`a379a81290` (3 images) · `96e3ab5dbd` (drop GPDMA, CPU-load) · `cf06f3dab3` (SH→outer +
cluster coherency) · `12c9f97fc8` (the critical cache fix) · `1ecab7fd13`
("working finally").
