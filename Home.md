Welcome to the readme wiki!

# Floating-point in Linux Kernel
http://porterchen-note.blogspot.com/2011/03/linux-kernel-and-floating-point.html

```
/* 
 * Goal here is to save needless saving/storing the NEON context at each task switch for the NEON, lightly said,
 * not being used by each task. To serve it: 
 * - for each userland task using NEON we keep a track of what CPU it used before it got switched out.
 *   If NULL then it was a kernel
 * - for each CPU (per-cpu) we keep what task used the context 
 * 
 * If the two are in sync/the same then we save/store the context. If not we leave it as-is.
 */
kernel_neon_begin();                       
xor_block_neon_inner.do_2(bytes, p1, p2);  
kernel_neon_end();                         
```

# Set/clear bit

```
#define NTH_BIT 4                                                              
                                                                               
unsigned int addr = 0xffffffff;                                        
enum flags { clear, set };                                             
                                                                               
addr &= ~(1<<NTH_BIT);                                                 
printf("mb: clearing %dth bit %x of %x\n", NTH_BIT, addr, 0xffffffff); 
                                                                               
addr |= (1<<NTH_BIT);                                                  
printf("mb: setting %dth bit %x\n", NTH_BIT, addr);                    
```
