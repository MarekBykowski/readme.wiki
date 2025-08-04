### ARM processor modes

- TrustZone Security Extensions
- Virtualization Extensions add a hypervisor mode (Hyp), in addition to the existing privileged modes

<img width="792" height="515" alt="image" src="https://github.com/user-attachments/assets/12a0e3bb-8b63-4351-a8a4-c2366f1fc546" />

<img width="451" height="526" alt="image" src="https://github.com/user-attachments/assets/a6d6f9a0-8c99-40fa-bc9e-680a2798a5c4" />


### Virtualization

The PL2 MMU is used in Hyp mode to translate the virtual addresses that the Hypervisor uses
to address physical memory. Apart from setting up and managing its own translation tables, a
Hypervisor has to create and manage Stage 2 translation tables for each of its guests.