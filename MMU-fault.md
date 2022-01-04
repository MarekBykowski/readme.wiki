[**HOME**](Home) » MMU fault  

Only if CONFIG_HAVE_IOREMAP_PROT. arm64 aparently doesn't have it:  
* generic_access_phys() is a generic fault handler for vma  
* follow_phys() does a page table walk to find the pte followed by phys from virt for EL0. It is what I wanted to do with _at s1e0r (Address Translate Stage 1 EL0 Read)_. Note, it is for a raw pte (aka without "struct page" just pure PFN) or for VM_IO (memory mapped IO) and as a result not for a normal memory.  