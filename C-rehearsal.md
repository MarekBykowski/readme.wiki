### From Claude

https://claude.ai/public/artifacts/5767a791-55b7-405d-a939-d30c8a814c78

https://claude.ai/public/artifacts/d957c682-05fe-42ce-8525-8030e87f6725

# C Embedded Cheat Sheet
> Swarmer Integration Engineer Interview Prep · 2026

---

## ⚡ Operator Precedence — the levels that bite

| Level | Operators | Note |
|-------|-----------|------|
| **1 (highest)** | `()` `[]` `->` `.` postfix`++` `--` | always wins |
| **2** | prefix`++` `--` `*` `&` `!` `~` `sizeof` | right→left |
| **3–4** | `*` `/` `%` `+` `-` | arithmetic |
| **5** | `<<` `>>` | shifts |
| **6–7** | `<` `<=` `>=` `>` `==` `!=` | `==` is **above** `&` ! |
| **8** | `&` | bitwise AND |
| **9** | `^` | bitwise XOR |
| **10** | `\|` | bitwise OR |
| **11–12** | `&&` `\|\|` | logical |
| **14 (lowest)** | `=` `+=` `-=` … | assignment |

```c
// TRAP — == binds tighter than &
val & 0x01 == 0      // → val & (0x01==0) → val & 0 → always 0!
(val & 0x01) == 0    // correct

// TRAP — postfix++ beats *
*p++    // → *(p++) — deref old p, then advance
(*p)++  // increment the value p points to
```

---

## 🔒 `const` and Pointers

```c
const int *p1 = &x;        // pointer to const int
int *const p2 = &x;        // const pointer to int
const int *const p3 = &x;  // const pointer to const int
```

| Pointer | `*p` (value) | `p` (address) |
|---------|-------------|---------------|
| `const int *p1` | ✗ locked | ✓ allowed |
| `int *const p2` | ✓ allowed | ✗ locked |
| `const int *const p3` | ✗ locked | ✗ locked |

> 💡 Read **right→left**: `const int *p` = "p is a pointer to const int"

---

## ⚙ Bit Operations — set / clear / toggle

```c
// Macros (Linux kernel style)
#define BIT(n)       (1u << (n))
#define GENMASK(h,l) (((1u << ((h)-(l)+1))-1) << (l))

val |=  (1u << n);           // SET bit n
val &= ~(1u << n);           // CLEAR bit n
val ^=  (1u << n);           // TOGGLE bit n

// SET bits 3–7 to 'mode' — raw, no macros
val = (val & ~(0x1Fu << 3)) | ((mode & 0x1Fu) << 3);
//    step 1: build mask → shift to pos 3 → negate → AND (clears bits 3-7)
//    step 2: shift mode to pos 3 → OR (writes new value)

// READ bits 3–7
uint32_t m = (*reg >> 3) & 0x1F;
```

> ⚠️ Always **clear first, then set**. `|=` alone cannot zero bits already set to 1.

---

## 📦 Struct Padding & Alignment

```c
// Bad — 12 bytes (wasted padding)
struct foo { char a; int b; char c; };
// offsets: a=0, [3B pad], b=4, c=8, [3B pad] = 12B

// Good — 8 bytes (largest field first)
struct bar { int b; char a; char c; };
// offsets: b=0, a=4, c=5, [2B pad] = 8B
```

| Tool | What it does | When to use |
|------|-------------|-------------|
| `offsetof(T, f)` | field offset in bytes | always safe |
| `sizeof(struct T)` | total size with padding | always |
| `__attribute__((packed))` | removes all padding | protocols, not HW registers |
| `_Alignas(N)` | forces alignment to N | DMA buffers, cache lines |

> ⚠️ `packed` = slower load (4× `LDRB` instead of `LDR`). On Cortex-M0 → **HardFault** on unaligned pointer access.

---

## 🔄 Endianness

`uint32_t x = 0x12345678`

```
LITTLE ENDIAN (ARM / x86)     BIG ENDIAN (network / TCP)
addr  byte                    addr  byte
+0    0x78  ← *p  (LSB)       +0    0x12  ← *p  (MSB)
+1    0x56                    +1    0x34
+2    0x34                    +2    0x56
+3    0x12        (MSB)       +3    0x78        (LSB)
```

```c
// Endianness test
uint32_t x = 0x12345678;
uint8_t *p = (uint8_t *)&x;
if (*p == 0x78) puts("little endian");
else             puts("big endian");

htonl(val);   // host → network (big endian)
ntohl(val);   // network → host
```

> 💡 **MAVLink** = little endian · **TCP/IP** = big endian · **ARM** = little endian by default

---

## ⚡ `volatile` & Hardware Registers

```c
// Bad — compiler caches the read at -O2
uint32_t *reg = (uint32_t *)0x40011004;
while (*reg & 0x01 == 0);    // also a precedence bug!

// Correct
volatile uint32_t *reg = (volatile uint32_t *)0x40011004;
while ((*reg & 0x01) == 0);  // fresh load every iteration
```

| Requirement | Why |
|-------------|-----|
| `volatile` | compiler must not cache — every access = actual load/store |
| aligned address | `LDR` requires `addr % sizeof(type) == 0` |
| `~MASK` before `\|=` | `OR` alone cannot clear bits already set to 1 |

---

## 🧩 Bitfield vs Packed

```c
// PACKED — removes padding between fields
struct __attribute__((packed)) pkt {
    uint8_t  magic;   // offset 0
    uint32_t seq;     // offset 1 — no padding inserted
};  // sizeof = 5

// BITFIELD — controls field size in bits
struct uart_reg {
    uint32_t enable   : 1;   // 1 bit,  values 0–1
    uint32_t mode     : 3;   // 3 bits, values 0–7
    uint32_t baud     : 4;   // 4 bits, values 0–15
    uint32_t reserved : 24;  // 24 bits — 1+3+4+24 = 32 total
};  // sizeof = 4
```

| | `packed` | `bitfield` |
|--|---------|-----------|
| Controls | padding between fields | field size in bits |
| Min. field | 1 byte | 1 bit |
| `&field` | works | ✗ compile error |
| Bit order | N/A | unspecified by standard |
| Linux kernel | network protocols | IP header only |

> ⚠️ Mixing container types (`uint8_t` + `uint32_t`) in bitfields → unexpected padding between groups. Use **one type throughout**.

---

## 💀 Undefined Behaviour — the big ones

| # | Name | What happens | Fix |
|---|------|-------------|-----|
| ☠ | **Signed overflow** | `INT_MAX + 1` — compiler may remove checks | use `unsigned` or check before |
| ☠ | **Strict aliasing** | `*(uint32_t*)&float_var` — wrong value at `-O2` | use `memcpy()` or `union` |
| ☠ | **No sequence point** | `printf("%d %d", *p++, *p++)` — anything goes | one `*p++` per statement |
| ☠ | **Null deref before check** | `*p = 42; if(p==NULL)` — branch eliminated | check **before** deref |

```c
// ; is a sequence point — side effects committed before next statement
printf("%d ", *p++);   // ok — p++ committed after ;
printf("%d ", *p++);   // ok — p already advanced
printf("%d\n", *p);    // ok — no modification
```

---

## 📐 Pointer Arithmetic

```c
int a[] = {1,2,3,4,5};
int *p = &a[1];   // points to a[1]
int *q = &a[4];   // points to a[4]

q - p;   // → 3  (elements, not bytes!)  type: ptrdiff_t
p + 2;   // → &a[3], advances 2×sizeof(int) bytes in memory

// Pointer TO an array (not to an element)
int (*ap)[3] = &a;   // type: int(*)[3]
(*ap)[0];            // → 1: deref first (→ array), then index
ap++;                // advances sizeof(int[3]) = 12 bytes!

*ap[0]   // → *(ap[0]) — [] beats * — DIFFERENT THING!
```

| Type | 32-bit | 64-bit (Linux) |
|------|--------|----------------|
| `int` | 4 bytes | 4 bytes |
| `long` | 4 bytes | 8 bytes |
| pointer | 4 bytes | 8 bytes |
| `ptrdiff_t` | 4 bytes | 8 bytes |
| `uint32_t` | 4 bytes | 4 bytes — **always, use this in embedded!** |

---

## 🔢 Two's Complement

```
How to compute -x: flip all bits, add 1

+3  =  0000 0011
    →  1111 1100  (flip bits)
    →  1111 1101  (+1) = -3

Why it works: 2ⁿ - x  (complement to a power of two)
2⁴ - 3 = 13 = 1101
check: 0011 + 1101 = 10000 → carry discarded → 0000 ✓
```

| 4-bit | value | 4-bit | value |
|-------|-------|-------|-------|
| `0111` | +7 (MAX) | `1000` | -8 (MIN) |
| `0001` | +1 | `1111` | -1 |
| `0000` | 0 | `1001` | -7 |

```c
// Trap: INT_MIN has no positive counterpart!
INT_MAX =  2147483647  =  0x7FFFFFFF
INT_MIN = -2147483648  =  0x80000000
abs(INT_MIN)  →  UB!  (result doesn't fit in int)
```

---

## 🦾 ARM LDR — Alignment & Packed

| Instruction | Size | Required alignment |
|-------------|------|--------------------|
| `LDR X0, [X1]` | 8 bytes (64-bit) | `addr % 8 == 0` |
| `LDR W0, [X1]` | 4 bytes (32-bit) | `addr % 4 == 0` |
| `LDRH W0, [X1]` | 2 bytes | `addr % 2 == 0` |
| `LDRB W0, [X1]` | 1 byte | none |

```asm
; packed: int at offset 1 (unaligned)
; compiler replaces one LDR with 4× LDRB + bit-shifts:
LDRB W0, [X1, #1]   ; byte 0 of int
LDRB W1, [X1, #2]   ; byte 1 of int
LDRB W2, [X1, #3]   ; byte 2 of int
LDRB W3, [X1, #4]   ; byte 3 of int
```

| Architecture | Unaligned access result |
|--------------|------------------------|
| ARMv8-A Linux (`SCTLR.A=0`) | hardware fixup, slower |
| Cortex-M0 / M0+ | **HardFault!** |
| Cortex-M3 / M4 / M7 | partial fixup (`LDR` ok, `LDM`/`STM` no) |
| x86 | works, slightly slower |

---

*Generated during prep session · Swarmer Integration Engineer · 2026*
