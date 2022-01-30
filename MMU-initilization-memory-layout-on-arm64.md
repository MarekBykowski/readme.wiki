locatioon counter  
```
arch/arm64/kernel/vmlinux.lds.S
. = KIMAGE_VADDR + TEXT_OFFSET;
```
TEXT_OFFSET := 0x00080000 - The byte offset of the kernel image in RAM from the start of RAM (arch/arm64/Makefile)  
KIMAGE_VADDR - the virtual address of the start of the kernel image (arch/arm64/include/asm/memory.h)  
__PHYS_OFFSET (KERNEL_START - TEXT_OFFSET) - the physical address of the start of memory (arch/arm64/kernel/head.S)  
