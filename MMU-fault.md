[**HOME**](Home) » MMU fault  

* generic_access_phys() is a generic fault handler for vma  
* follow_phys() does a page table walk to find the pte followed by phys from virt for EL0. It is what I wanted to do with _at s1e1r_. Note it is for raw pte (aka with struct page) or for VM_IO and as a result not for a "normal" memory.  