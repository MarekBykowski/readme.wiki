# ARMv8-A / A-profile — Interview Cheat Sheet

AArch64 focus, AArch32 where it differs. Source of truth: **Arm Architecture Reference Manual (A-profile)** + Arm *Learn the architecture* guides — <https://www.arm.com/architecture/learn-the-architecture/a-profile>. Use for recall; verify exact bit fields in the ARM ARM.

---

## 1. Execution States

|            | AArch64                              | AArch32                     |
|------------|--------------------------------------|-----------------------------|
| Reg width  | 64-bit                               | 32-bit                      |
| GPRs       | 31 × `X0–X30` (+`SP`,`PC`,`XZR`)      | 16 × `R0–R15` (banked)      |
| ISA        | A64                                  | A32 + T32 (Thumb)           |
| Exc model  | EL0–EL3                              | PL0/PL1/PL2 + modes         |

State is tied to the **Exception level**; it can change **only on an EL change**:

- **Taking an exception** (to higher EL): may move AArch32 → AArch64.
- **Exception return** (to lower EL): may move AArch64 → AArch32.

> **Key rule:** a *lower EL cannot be AArch64 while a higher EL is AArch32* (can’t run a wider world under a narrower one). Width of ELn is fixed by ELn+1 (`SCR_EL3.RW`, `HCR_EL2.RW`).

---

## 2. Exception Levels & Security

| EL     | Typical software                          | Privilege |
|--------|-------------------------------------------|-----------|
| `EL0`  | Apps (user)                               | lowest    |
| `EL1`  | OS kernel                                 | ↑         |
| `EL2`  | Hypervisor                                | ↑         |
| `EL3`  | Secure Monitor / firmware (TF-A/BL31)     | highest   |

Higher number = more privilege. Move **up only via exceptions**, **down only via `ERET`**.

**Security states (TrustZone):**

- **Secure** / **Non-secure** — selected by `SCR_EL3.NS`.
- `EL3` is the gatekeeper of the NS bit (firmware world).
- v9/v8.5 **RME** adds 4 worlds: **Root, Secure, Realm, Non-secure** (`SCR_EL3.NSE:NS`).

---

## 3. AArch64 Registers

- `X0–X30` 64-bit; `W0–W30` = low 32 bits (writes zero the top).
- `X30` = **LR** · `XZR/WZR` = zero register · `PC` is **not** a GPR.
- Banked SP: `SP_EL0/1/2/3`; `SPSel` picks SP_EL0 vs SP_ELx (`ELxt` / `ELxh`).

**Procedure Call Standard (AAPCS64):**

| Regs        | Role                     |
|-------------|--------------------------|
| `X0–X7`     | args / return            |
| `X8`        | indirect result pointer  |
| `X9–X15`    | caller-saved temp        |
| `X16/X17`   | IP0/IP1 (veneers)        |
| `X18`       | platform register (reserved) |
| `X19–X28`   | callee-saved             |
| `X29/X30`   | FP / LR                  |

### PSTATE & key system registers

**PSTATE:** `N Z C V` flags · `DAIF` masks (Debug, SError/A, IRQ, FIQ) · `EL` · `SP`(0/x) · `nRW` · `PAN/UAO/SSBS/BTYPE`. Accessed via `MRS`/`MSR`.

| Register (x = 1/2/3)                 | Purpose                                   |
|--------------------------------------|-------------------------------------------|
| `SCTLR_ELx`                          | MMU/cache/align: M, C, I, A, SA, EE, WXN  |
| `VBAR_ELx`                           | vector table base                         |
| `ELR_ELx`                            | return address                            |
| `SPSR_ELx`                           | saved PSTATE                              |
| `ESR_ELx`                            | syndrome (why the exception)              |
| `FAR_ELx`                            | faulting virtual address                  |
| `TTBR0/1_ELx`, `TCR_ELx`, `MAIR_ELx` | translation                               |

**Routing / enables:** `SCR_EL3` (NS, RW, EA, IRQ/FIQ, HCE, SMD) · `HCR_EL2` (RW, TGE, AMO/IMO/FMO, VM, E2H) · `CPACR_EL1`/`CPTR_ELx` (FP/SIMD/SVE traps).

---

## 4. Floating-point & NEON (SIMD)

- **32 × `V0–V31`, 128-bit.** Scalar FP and Advanced SIMD **share** them.
- Views: `Q`128 · `D`64 · `S`32 · `H`16 · `B`8.
- Control/status: `FPCR` (rounding, DN, FZ), `FPSR` (flags).
- Enable: `CPACR_EL1.FPEN` (+ `CPTR_EL2/EL3`). Disabled → trap (ESR `EC=0x07`).
- AAPCS: `V0–V7` args/ret · `V8–V15` callee-saved (**only `D8–D15`**) · `V16–V31` caller-saved.
- Data: FP16/FP32/FP64, BF16, integer SIMD, saturating, polynomial.

**SVE / SVE2 (scalable):** `Z0–Z31`, vector length 128–2048 bits (impl-defined; VL-agnostic code) · predicates `P0–P15` · `FFR`. Separate enable `CPACR.ZEN`.

---

## 5. A64 vs A32/T32 ISA

|              | A64                         | A32 / T32                       |
|--------------|-----------------------------|---------------------------------|
| Width        | fixed 32-bit                | A32 32b / T32 16+32b            |
| PC           | not a GPR                   | R15 = PC (reads +8/+4)          |
| Cond. exec   | only `B.cond`, `CSEL`, `CCMP`… | most instrs conditional (IT) |
| Regs         | 31 flat GPRs                | 16, banked per mode             |
| Imm/addr     | richer, PC-rel `ADRP`       | barrel shifter, literal pools   |

A64 drops: conditional execution on most instructions, `LDM/STM`, register banking, PC as a GPR; adds 64-bit ops, more registers, cleaner encodings.

---

## 6. LPAE (AArch32)

**Large Physical Address Extension** — the 64-bit “long descriptor” format for A32.

|            | Short descriptor         | Long descriptor (LPAE)   |
|------------|--------------------------|--------------------------|
| Enable     | default                  | `TTBCR.EAE = 1`          |
| Levels     | 2                        | 3                        |
| Descriptor | 32-bit                   | 64-bit                   |
| VA         | 32-bit (4 GB)            | 32-bit in, split TTBR0/1 |
| PA         | 32b (40b supersections)  | **up to 40-bit**         |

Needed for >4 GB RAM and for **Stage-2** (virtualization) on A32. In AArch64 this is just the normal long-descriptor translation (no “LPAE” switch).

---

## 7. Exception Handling

**Types**

- **Synchronous:** `SVC` (→EL1), `HVC` (→EL2), `SMC` (→EL3); aborts (MMU/permission), undefined, alignment, PC/SP misalignment.
- **IRQ / FIQ:** async interrupts (via GIC).
- **SError:** async external abort.

**On entry (HW does):**

- PSTATE → `SPSR_ELx`; return address → `ELR_ELx`.
- cause → `ESR_ELx`; fault VA → `FAR_ELx`.
- mask `DAIF`; select target EL + its `SP_ELx`; branch to `VBAR_ELx` + offset.

Return with `ERET`: restores PSTATE from `SPSR_ELx`, PC from `ELR_ELx`.

**Routing:** `HCR_EL2.{AMO,IMO,FMO}` route SError/IRQ/FIQ to EL2; `TGE` traps EL0 to EL2 (host). `SCR_EL3.{EA,IRQ,FIQ}` route to EL3.

**Vector table (`VBAR_ELx`, 16 entries × 0x80):**

| Offset | Source            | Sync | IRQ | FIQ | SError |
|--------|-------------------|------|-----|-----|--------|
| 0x000  | Current EL, SP0   | 000  | 080 | 100 | 180    |
| 0x200  | Current EL, SPx   | 200  | 280 | 300 | 380    |
| 0x400  | Lower EL, AArch64 | 400  | 480 | 500 | 580    |
| 0x600  | Lower EL, AArch32 | 600  | 680 | 700 | 780    |

Each entry = 0x80 bytes (32 instructions); table = 0x800.

> `SVC`/`HVC`/`SMC` are the deliberate “call up” instructions; `SMC` at EL1→EL3 is the SMCCC path to firmware/PSCI.

---

## 8. Caches

- L1 split I+D (Harvard), L2/L3 unified; line usually **64 B**, set-associative.
- Typically **PIPT** data cache (no aliasing); I-cache VIPT/PIPT.
- Cacheability & shareability come from **page tables** (`AttrIndx`→`MAIR`, `SH`).
- Enable via `SCTLR_ELx.{M,C,I}`.

**Points:** **PoU** (Point of Unification) — I-cache, D-cache, TLB of a core agree. **PoC** (Point of Coherency) — all observers agree.

**Maintenance:**

| Scope       | Ops                                               |
|-------------|---------------------------------------------------|
| by VA       | `DC CVAC/CVAU/CIVAC/IVAC`, `IC IVAU`              |
| by set/way  | `DC CSW/CISW/ISW`                                 |

> **Self-modifying / freshly loaded code:** `DC CVAU` → `DSB` → `IC IVAU` → `DSB` → `ISB`. The I-cache is **not** automatically coherent with the D-cache.

---

## 9. MMU — EL1 & EL0, TTBR0/TTBR1

EL0 and EL1 share one **translation regime (EL1&0)** with **two VA ranges**:

| Range | VA        | Base         | Size by      |
|-------|-----------|--------------|--------------|
| Low   | `0x0000…` | `TTBR0_EL1`  | `TCR.T0SZ`   |
| High  | `0xFFFF…` | `TTBR1_EL1`  | `TCR.T1SZ`   |

Top VA bits select which TTBR (typically user = low, kernel = high). `TCR_EL1` holds granule (`TG0/TG1`), `IPS`, walk cacheability/shareability, `EPD0/1`.

**ASID** lives in TTBR (`A1` picks TTBR0/1) → tags the TLB; `nG` bit = non-global entry. Global kernel entries are not ASID-tagged.

**Granules & levels:**

| Granule | VA / levels                       |
|---------|-----------------------------------|
| 4 KB    | 48-bit → L0–L3 (52b with LPA2)    |
| 16 KB   | up to 48/52-bit                   |
| 64 KB   | 42/48-bit, 3 levels               |

Descriptors: **table** (→ next level), **block** (huge page), **page** (leaf). Attrs: `AP` (perm), `UXN/PXN` (exec-never), `AF` (access flag), `SH` (shareability), `AttrIndx` (→ `MAIR`).

**Other regimes:**

- **EL2:** `TTBR0_EL2` (+ `TTBR1_EL2` with VHE/E2H).
- **EL3:** `TTBR0_EL3` only (single VA range).
- **Stage-2** (virtualization): IPA→PA via `VTTBR_EL2`/`VTCR_EL2`. Guest VA→IPA (stage-1) → PA (stage-2).

---

## 10. Memory Ordering

Arm is a **weakly-ordered** (relaxed), **other-multi-copy-atomic** model. HW may reorder/merge/speculate **Normal** memory; program order is preserved only for dependencies.

**Memory types (from page tables):**

- **Normal** — cacheable/non-cacheable, reorderable; for RAM/ROM.
- **Device** — `nGnRnE` (strongest) · `nGnRE` · `nGRE` · `GRE`. (**G**ather, **R**eorder, **E**arly write-ack)

Ordering guaranteed: data/address/control dependencies, same-location accesses (coherence), `nGnRnE` Device.

**Barriers:**

| Barrier | Meaning                                                      |
|---------|--------------------------------------------------------------|
| `DMB`   | orders memory accesses before/after (no completion)          |
| `DSB`   | DMB + **completion** (also waits for cache/TLB maintenance)  |
| `ISB`   | flush pipeline / context sync (after sysreg change)          |

Options (domain + access): `SY, ISH, OSH, NSH` × `LD/ST` → e.g. `DMB ISHST`.

**Ordered access / atomics:**

- **Acquire/Release:** `LDAR` (acquire), `STLR` (release) — one-way barriers.
- **Exclusives:** `LDXR`/`STXR` (+ local monitor) for CAS loops.
- **LSE** (v8.1): `LDADD, SWP, CAS, STADD…` single-instruction atomics.

---

## Extras

### Virtualization (EL2)

- Two-stage translation: guest **stage-1** (VA→IPA) + host **stage-2** (IPA→PA).
- Traps/emulation via `HCR_EL2` (TWI/TWE, TVM, sysreg traps).
- **VHE** (`HCR_EL2.E2H=1`): run host kernel directly at EL2, EL2&0 regime, `TTBR1_EL2`.
- Virtual interrupts: `vIRQ/vFIQ/vSError`; GICv3 virtualization.

### TrustZone / world switch

- `SCR_EL3.NS` selects Secure vs Non-secure; the EL3 monitor owns the switch.
- **SMCCC:** `SMC` → EL3; used by **PSCI** (CPU_ON/OFF, SYSTEM_RESET), SiP, TRNG.
- Secure memory filtered by the interconnect/TZASC; separate Secure translation.
- Boot: BL1 → BL2 → BL31 (EL3 monitor) → BL33 (U-Boot/UEFI) → OS.

### Timers, GIC, power

- **Generic Timer:** `CNTPCT_EL0`, `CNTFRQ_EL0`, per-EL compare `CNTP/CNTV/CNTHP`.
- **GIC** (v3/v4): SGI/PPI/SPI/LPI; sysreg CPU interface `ICC_*_EL1`.
- Power hints: `WFI` (wait for interrupt), `WFE/SEV` (events, spinlocks).

### Versions & notable features

| Version | Features                                  |
|---------|-------------------------------------------|
| v8.1    | LSE atomics, VHE, PAN, RDMA               |
| v8.2    | FP16, RAS, LPA/LVA (52-bit)               |
| v8.3    | **PAuth** (pointer authentication)        |
| v8.4    | Secure-EL2, nested virtualization         |
| v8.5    | **BTI**, **MTE**, RNG                     |
| v9.0    | SVE2 baseline                             |
| v9.2+   | **RME/CCA** (Realms, 4 worlds)            |

Endianness: `SCTLR.EE`/`E0E` (A64 data LE/BE; instructions always LE). Alignment: `SCTLR.A`.

### TLB / context maintenance — quick ref

- **After changing page tables:** write entries → `DSB ISH` → `TLBI` (e.g. `VAE1IS`, `ASIDE1IS`, `VMALLE1IS`) → `DSB ISH` → `ISB`.
- **After changing a system register** affecting fetch/translation (SCTLR, TTBR, TCR, VBAR): `ISB` to make it take effect.
- **Break-before-make** when changing a live block/table mapping.
