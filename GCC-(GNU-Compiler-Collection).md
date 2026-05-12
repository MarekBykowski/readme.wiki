= GNU Compiler Collection (GCC) =

'''GNU Compiler Collection (GCC)''' is a free and open-source compiler system produced by the GNU Project. Originally called the ''GNU C Compiler'', it was expanded to support multiple programming languages and is now the standard compiler for Linux, embedded systems, and cross-platform development.

== Name ==

'''GNU''' stands for '''GNU's Not Unix''' — a recursive acronym coined by Richard Stallman in 1983 as part of the GNU Project to develop a free Unix-like operating system.

== Supported Languages ==

{| class="wikitable"
! Language !! Frontend !! Command
|-
| C || cc1 || <code>gcc</code>
|-
| C++ || cc1plus || <code>g++</code>
|-
| Fortran || gfortran || <code>gfortran</code>
|-
| Ada || gnat || <code>gnat</code>
|-
| Go || gccgo || <code>gccgo</code>
|}

All frontends share the same optimiser and backend — only the parser and AST differ.

== Compilation Pipeline ==

<pre>
source.c
   ↓  cpp          (preprocessor — expands #define, #include)
source.i
   ↓  cc1          (compiler — produces assembly)
source.s
   ↓  as           (assembler — produces object file)
source.o
   ↓  ld           (linker — produces final binary)
firmware.elf / a.out
</pre>

Each stage can be run separately:

<syntaxhighlight lang="bash">
gcc -E source.c -o source.i      # preprocessor only
gcc -S source.c -o source.s      # compile to assembly
gcc -c source.c -o source.o      # compile + assemble, no link
gcc source.o -o firmware         # link only
gcc source.c -o firmware         # all in one
</syntaxhighlight>

== GCC vs MSVC ==

{| class="wikitable"
! || GCC || MSVC
|-
| Vendor || GNU Project || Microsoft
|-
| Platforms || Linux, embedded, Windows (MinGW) || Windows
|-
| Object format || ELF || PE (.exe, .dll)
|-
| x86-64 calling convention || System V ABI (args: RDI, RSI, RDX...) || Microsoft ABI (args: RCX, RDX, R8...)
|-
| Used by || Linux kernel, U-Boot, GCC toolchains || Windows kernel, Visual Studio
|-
| Extensions || <code>__attribute__</code>, <code>__builtin_*</code> || <code>__declspec</code>, <code>__cdecl</code>
|}

== Embedded Cross-Compilation ==

For embedded targets, GCC is used as a cross-compiler — runs on the host machine but produces code for a different target architecture.

{| class="wikitable"
! Toolchain !! Target !! Use case
|-
| <code>arm-none-eabi-gcc</code> || ARM bare metal (no OS) || Cortex-M MCUs, flight controllers
|-
| <code>arm-linux-gnueabihf</code> || ARM Linux (hard float) || Raspberry Pi, companion computers
|-
| <code>aarch64-linux-gnu-gcc</code> || ARM64 Linux || Jetson, modern SBCs
|-
| <code>riscv32-unknown-elf-gcc</code> || RISC-V bare metal || RISC-V MCUs
|}

== C Standard Flags ==

<syntaxhighlight lang="makefile">
CFLAGS += -std=c99     # strict C99
CFLAGS += -std=c11     # strict C11
CFLAGS += -std=gnu11   # C11 + GCC extensions (most common for embedded)
CFLAGS += -std=gnu99   # C99 + GCC extensions

# Always recommended
CFLAGS += -Wall -Wextra -Wpedantic
</syntaxhighlight>

== GCC Extensions ==

GCC adds extensions beyond the C standard. Commonly used in Linux kernel and embedded firmware:

=== __attribute__ ===

<syntaxhighlight lang="c">
__attribute__((packed))              // remove struct padding
__attribute__((aligned(64)))         // force alignment
__attribute__((noreturn))            // function never returns
__attribute__((section(".ccmram")))  // place in specific memory section
__attribute__((weak))                // weak symbol — can be overridden
__attribute__((unused))              // suppress unused warning
</syntaxhighlight>

=== __builtin_* ===

<syntaxhighlight lang="c">
__builtin_expect(x, 1)        // branch prediction hint (likely)
__builtin_expect(x, 0)        // branch prediction hint (unlikely)
__builtin_popcount(x)         // count set bits
__builtin_clz(x)              // count leading zeros (UB on 0!)
__builtin_ctz(x)              // count trailing zeros (UB on 0!)
__builtin_bswap32(x)          // byte swap 32-bit
__builtin_bswap64(x)          // byte swap 64-bit
__builtin_unreachable()       // mark dead code path
</syntaxhighlight>

=== Likely / Unlikely macros (Linux kernel style) ===

<syntaxhighlight lang="c">
#define likely(x)   __builtin_expect(!!(x), 1)
#define unlikely(x) __builtin_expect(!!(x), 0)

if (unlikely(error)) {
    handle_error();   // compiler moves this out of hot path
}
</syntaxhighlight>

== GCC on Windows ==

GCC does not natively produce Windows PE binaries, but several ports exist:

{| class="wikitable"
! Port !! Description
|-
| '''MinGW''' || GCC for Windows, produces native PE binaries
|-
| '''MSYS2''' || MinGW + package manager, popular for embedded toolchains
|-
| '''Cygwin''' || GCC with POSIX compatibility layer
|-
| '''WSL''' || Full Linux subsystem on Windows, native GCC
|}

Most embedded developers on Windows use <code>arm-none-eabi-gcc</code> via MSYS2 or WSL.

== GNU Toolchain ==

GCC is part of the broader GNU toolchain:

{| class="wikitable"
! Tool !! Purpose
|-
| <code>gcc</code> || compiler
|-
| <code>ld</code> || linker
|-
| <code>as</code> || assembler
|-
| <code>objdump</code> || inspect object/binary files
|-
| <code>objcopy</code> || convert binary formats (ELF → .bin, .hex)
|-
| <code>nm</code> || list symbols in object file
|-
| <code>size</code> || report text/data/BSS sizes
|-
| <code>strip</code> || remove debug symbols
|-
| <code>gdb</code> || debugger
|-
| <code>glibc</code> || C standard library
|}

== Key Compiler Flags Reference ==

{| class="wikitable"
! Flag !! Meaning
|-
| <code>-c</code> || compile only, no link → produces <code>.o</code>
|-
| <code>-o name</code> || output filename
|-
| <code>-Wall -Wextra</code> || enable warnings (always use)
|-
| <code>-O0</code> || no optimisation (debug)
|-
| <code>-O2</code> || optimise (production)
|-
| <code>-O3</code> || aggressive optimisation
|-
| <code>-Os</code> || optimise for size (embedded)
|-
| <code>-g</code> || include debug symbols
|-
| <code>-I path</code> || add include search path
|-
| <code>-L path</code> || add library search path
|-
| <code>-l name</code> || link library <code>libname.a</code>
|-
| <code>-D NAME</code> || define preprocessor macro
|-
| <code>-mcpu=cortex-m4</code> || target CPU
|-
| <code>-mthumb</code> || use Thumb instruction set
|-
| <code>-fstack-usage</code> || report stack usage per function
|-
| <code>-fno-exceptions</code> || disable C++ exceptions (embedded)
|-
| <code>-ffreestanding</code> || no standard library assumed (bare metal)
|-
| <code>-Map=output.map</code> || generate linker map file
|}

----
''Generated during prep session · Swarmer Integra