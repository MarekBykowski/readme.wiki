# C Embedded Cheat Sheet

## C standard versions in order

[[C standard versions]]  
[[GCC (GNU Compiler Collection)]]  


## Operator Precedence — the levels that bite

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

## 🧠 Memory Layout — where things live

```
High address
┌─────────────────┐
│   stack         │  local vars, function args, return addr — grows DOWN
│        ↓        │  fixed size (usually 8MB on Linux), overflow = segfault
├─────────────────┤
│   (gap)         │
│        ↑        │
│   heap          │  malloc/free — grows UP, you manage it manually
├─────────────────┤
│   BSS           │  uninitialised globals & statics → zero-initialised by OS
├─────────────────┤
│   data          │  initialised globals & statics (e.g. int x = 42;)
├─────────────────┤
│   text (code)   │  executable instructions — read-only
└─────────────────┘
Low address
```

```c
int g_init   = 42;      // data segment
int g_uninit;           // BSS — zeroed automatically

void foo() {
    int local  = 1;     // stack
    int *p     = malloc(4); // p on stack, *p on heap
    static int s = 0;   // BSS (uninit static) or data (init static)
}
```

> 💡 In embedded (no OS): BSS is zeroed by startup code (crt0), heap may not exist at all — everything on stack or statically allocated.

---

## 🗑️ `malloc` / `free` — and what goes wrong

```c
// Basic usage
int *p = malloc(sizeof(int) * 10);
if (!p) { /* always check! malloc returns NULL on failure */ }
memset(p, 0, sizeof(int) * 10);   // heap memory is NOT zeroed
free(p);
p = NULL;   // good habit — prevents use-after-free

// calloc — allocates AND zeroes
int *p2 = calloc(10, sizeof(int));

// realloc — resize existing allocation
p2 = realloc(p2, 20 * sizeof(int));  // may move the block!
```

| Bug | What happens | How to detect |
|-----|-------------|---------------|
| **Memory leak** | `malloc` without `free` — heap grows until OOM | Valgrind, AddressSanitizer |
| **Double-free** | `free(p); free(p);` → UB, heap corruption | ASan, guard pages |
| **Use-after-free** | access `*p` after `free(p)` → UB, stale data or crash | ASan |
| **Buffer overflow** | write past end of malloc'd block → heap corruption | ASan, bounds checking |
| **NULL deref** | skipping the `if (!p)` check → crash | code review |

```c
// Safe pattern
void *safe_malloc(size_t n) {
    void *p = malloc(n);
    if (!p) { perror("malloc"); exit(EXIT_FAILURE); }
    return p;
}
```

> ⚠️ In embedded: avoid dynamic allocation entirely if possible. Heap fragmentation on a microcontroller with 64KB RAM can cause allocation failures hours into a flight.

---

## 📋 `memcpy` vs `memmove`

```c
void *memcpy (void *dst, const void *src, size_t n);  // UB if regions overlap
void *memmove(void *dst, const void *src, size_t n);  // safe if regions overlap
```

```
memcpy  — assumes NO overlap, may use SIMD/vectorised copy → faster
memmove — handles overlap: copies via temp buffer or adjusts direction
```

```c
char buf[] = "hello world";

// Safe — regions don't overlap
memcpy(buf + 6, "there", 5);    // "hello there"

// UNSAFE with memcpy — overlapping regions
memcpy(buf + 1, buf, 5);        // UB! use memmove instead
memmove(buf + 1, buf, 5);       // correct

// Classic use: shifting array elements
memmove(&a[1], &a[0], n * sizeof(int));  // insert at front
```

> 💡 Rule of thumb: if in doubt, use `memmove`. The performance difference is negligible unless you're in a hot loop.

---

## 🔧 Function Pointers — syntax, callbacks, dispatch tables

```c
// Declaration: pointer to function taking int, returning int
int (*fp)(int);

// Assign and call
int square(int x) { return x * x; }
fp = square;
int result = fp(5);    // → 25
int result = (*fp)(5); // same — both are valid

// typedef makes it readable
typedef int (*transform_fn)(int);
transform_fn fn = square;

// As function parameter (callback)
void apply(int *arr, int n, transform_fn fn) {
    for (int i = 0; i < n; i++) arr[i] = fn(arr[i]);
}

// Dispatch table — replaces switch/if-else chains
typedef void (*cmd_handler)(void);
cmd_handler dispatch[] = {
    [CMD_ARM]    = handle_arm,
    [CMD_DISARM] = handle_disarm,
    [CMD_TAKEOFF]= handle_takeoff,
};
dispatch[cmd]();  // O(1) dispatch, no branching
```

> 💡 Dispatch tables are the embedded alternative to virtual functions in C++. Used heavily in drone firmware for command handling.

---

## 🔗 `static`, `inline`, `extern` — linkage and visibility

```c
// static at file scope — internal linkage (invisible outside this .c file)
static int counter = 0;        // not accessible from other .c files
static void helper(void) {}    // private function

// static at function scope — persistent across calls
void count(void) {
    static int n = 0;   // initialised once, lives for program lifetime
    printf("%d\n", ++n);
}

// extern — declared here, defined in another .c file
extern int g_system_state;     // tells compiler "trust me, it exists"
extern void uart_init(void);

// inline — hint to compiler to expand inline (no function call overhead)
static inline uint32_t clamp(uint32_t v, uint32_t lo, uint32_t hi) {
    return v < lo ? lo : v > hi ? hi : v;
}
// static inline = inline + internal linkage — the correct pattern for headers
```

| Keyword | Scope | Effect |
|---------|-------|--------|
| `static` (file) | translation unit | internal linkage — invisible to linker |
| `static` (local) | function | persistent storage, init once |
| `extern` | file | external linkage — defined elsewhere |
| `inline` | function | hint to expand inline, no call overhead |
| `static inline` | header | inline + no multiple-definition linker error |

---

## ⚛️ `volatile` vs atomics — difference and when each is needed

```c
// volatile — prevents compiler caching, does NOT guarantee atomicity
volatile uint32_t *reg = (volatile uint32_t *)0x40011004;
while ((*reg & 0x01) == 0);   // compiler must re-read every iteration

// C11 atomics — guarantee both visibility AND atomicity
#include <stdatomic.h>
atomic_int shared = ATOMIC_VAR_INIT(0);
atomic_fetch_add(&shared, 1);                         // thread-safe increment
int v = atomic_load_explicit(&shared, memory_order_acquire);
```

| | `volatile` | `atomic` |
|--|-----------|---------|
| Prevents compiler caching | ✓ | ✓ |
| Prevents CPU reordering | ✗ | ✓ |
| Atomic read-modify-write | ✗ | ✓ |
| Use for HW registers | ✓ | ✗ |
| Use for shared variables (threads/ISR) | ✗ alone | ✓ |

```c
// Classic ISR pattern — volatile is correct here (single read/write, no RMW)
volatile bool flag = false;

void ISR_handler(void) {
    flag = true;   // single store — atomic on most architectures
}

void main_loop(void) {
    while (!flag);   // volatile ensures re-read every time
    flag = false;
    process();
}
```

> ⚠️ `volatile` is NOT a substitute for atomics in multi-threaded code. On multi-core ARM, you need memory barriers too.

---

## ⚡ Interrupt Handlers — volatile, reentrancy, critical sections

```c
// Variables shared between ISR and main must be volatile
volatile uint32_t tick_count = 0;

void SysTick_Handler(void) {   // ISR — called by hardware
    tick_count++;               // write
}

void main(void) {
    while (1) {
        uint32_t t = tick_count;  // volatile — reads fresh value
        do_work(t);
    }
}
```

**Critical section — disable interrupts for atomic read-modify-write:**

```c
// ARM Cortex-M
uint32_t save = __get_PRIMASK();
__disable_irq();           // enter critical section
shared_var += 1;           // safe — interrupts disabled
__set_PRIMASK(save);       // restore (don't just re-enable blindly)

// Linux kernel equivalent
unsigned long flags;
spin_lock_irqsave(&lock, flags);
shared_var += 1;
spin_unlock_irqrestore(&lock, flags);
```

**ISR rules:**
| Rule | Why |
|------|-----|
| Keep ISR short | interrupts blocked while ISR runs |
| No `malloc`/`free` in ISR | heap is not reentrant |
| No blocking calls (`printf`, `sleep`) | will deadlock or corrupt |
| Set a flag, process in main loop | standard pattern |
| All shared vars must be `volatile` | or compiler optimises reads away |

---

## 🐕 Watchdog Timer

A hardware counter that resets the CPU if not "petted" (reset) within a timeout. Prevents firmware from hanging silently.

```c
// Initialise watchdog with 1s timeout
watchdog_init(1000);  // 1000ms

// Main loop — must pet before timeout
while (1) {
    watchdog_kick();   // reset the counter ("I'm alive")
    do_work();
}

// If do_work() hangs → watchdog fires → CPU reset → system recovers
```

> 💡 In drone firmware: watchdog is critical. A hung flight controller that doesn't reset is more dangerous than one that reboots. Always enable it in production.

---

## 🛡️ Include Guards vs `#pragma once`

```c
// Traditional include guard — portable, standard C
#ifndef MY_HEADER_H
#define MY_HEADER_H

// ... header content ...

#endif  // MY_HEADER_H

// #pragma once — simpler, supported by GCC/Clang/MSVC, not standard C
#pragma once

// ... header content ...
```

| | Include guard | `#pragma once` |
|--|--------------|----------------|
| Standard C | ✓ | ✗ (compiler extension) |
| GCC / Clang / MSVC | ✓ | ✓ |
| Handles symlinks/copies | ✓ | ✗ (may include twice) |
| Less boilerplate | ✗ | ✓ |
| Linux kernel uses | ✓ guards | — |

> 💡 For embedded/cross-compiler work: use include guards. `#pragma once` is fine for most projects but fails edge cases with symlinked headers.

---

## 🔨 Preprocessor — `#define`, args, token pasting

```c
// Object-like macro
#define MAX_DRONES  16
#define PI          3.14159f

// Function-like macro — parenthesise everything!
#define MAX(a, b)   ((a) > (b) ? (a) : (b))  // safe
#define SQUARE(x)   ((x) * (x))               // safe
#define BAD(x)      x * x                     // unsafe: BAD(1+2) → 1+2*1+2 = 5!

// Stringification — # turns token into string literal
#define STRINGIFY(x)   #x
STRINGIFY(hello)  →  "hello"

// Token pasting — ## concatenates tokens
#define REG(n)   reg_##n
REG(status)  →  reg_status

// Conditional compilation
#ifdef DEBUG
    #define LOG(msg)  printf("[DBG] %s\n", msg)
#else
    #define LOG(msg)  ((void)0)   // compiles to nothing
#endif

// X-macro pattern — define list once, generate multiple things
#define STATES(X)  X(IDLE) X(ARMED) X(FLYING) X(FAULT)

typedef enum {
#define ENTRY(n) STATE_##n,
    STATES(ENTRY)
#undef ENTRY
} state_t;

static const char *state_names[] = {
#define ENTRY(n) [STATE_##n] = #n,
    STATES(ENTRY)
#undef ENTRY
};
```

---

##
# C Memory & Strings — Wiki

## 1. Typy zmiennych i literały

```c
int a = 42;
//  ↑       ↑
// zmienna  integer literal
```

| Element | Co to jest |
|---------|-----------|
| `int a` | zmienna — ma adres w pamięci |
| `42` | integer literal — wartość w kodzie źródłowym |

Literały w C:
```c
"HI!"        // string literal
42           // integer literal
3.14         // float literal
'A'          // char literal
'\0'         // null literal
```

---

## 2. String w C — cs50 vs raw C

```c
// cs50.h
string s = "HI!";

// raw C — to samo!
char *s = "HI!";
```

cs50.h robi tylko:
```c
typedef char* string;  // alias
```

---

## 3. Gdzie alokowany jest string?

### a) String literal (RODATA)
```c
char *s = "HI!";
```

## 🔧 Makefile Basics — compilation pipeline

**The pipeline:**
```
source.c  →  [preprocessor]  →  source.i
source.i  →  [compiler]      →  source.s  (assembly)
source.s  →  [assembler]     →  source.o  (object file)
source.o  →  [linker]        →  binary / .elf / .so
```

```makefile
CC      = arm-none-eabi-gcc
CFLAGS  = -Wall -Wextra -O2 -mcpu=cortex-m4 -mthumb
LDFLAGS = -T linker.ld -lc

# Pattern rule — compile any .c to .o
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# Link all objects into final binary
firmware.elf: main.o uart.o mavlink.o
	$(CC) $(LDFLAGS) $^ -o $@

# Useful targets
clean:
	rm -f *.o *.elf

# Force rebuild if header changes
main.o: main.c uart.h mavlink.h
```

**Key flags to know:**

| Flag | Meaning |
|------|---------|
| `-c` | compile only, don't link → produces `.o` |
| `-o` | output filename |
| `-Wall -Wextra` | enable warnings (always use) |
| `-O0` | no optimisation (debug) |
| `-O2` | optimise (production) |
| `-g` | include debug symbols |
| `-I path` | add include search path |
| `-L path` | add library search path |
| `-l name` | link library `libname.a` |
| `-D NAME` | define preprocessor macro |
| `-mcpu=cortex-m4` | target CPU (embedded) |
| `-mthumb` | use Thumb instruction set |
| `-fstack-usage` | report stack usage per function |

> 💡 For embedded: always check `.map` file after linking — it shows exactly where each symbol lands in flash/RAM. Critical for catching BSS/data overflows on small MCUs.


