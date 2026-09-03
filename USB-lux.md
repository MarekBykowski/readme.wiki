Teoria z commita: gdy obie pary SS są podłączone do kontrolera, a płyta nie ma SS-muxa, i detekcja orientacji USB-C (PD tps25750) nie zdąży się ustalić przed pierwszym treningiem — DWC3 trenuje na złej/pływającej parze SS → Compliance.
Based on axxia

```
Device Tree: dr_mode = "host"
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│ DWC3 core.c  (DWC3 = DesignWare USB3 — blok IP Synopsys) │
│                                                           │
│  dwc3_probe()                                            │
│      │                                                    │
│      ├─ dwc3_get_dr_mode()   ← czyta/weryfikuje dr_mode  │
│      │  (dr_mode = "dual role mode": host/peripheral/otg)│
│      │                                                    │
│      ├─ dwc3_core_init()     ← init rejestrów, PHY       │
│      │                                                    │
│      └─ dwc3_core_init_mode()                            │
│               │                                          │
│               │  (bo dr_mode == HOST)                    │
│               ▼                                          │
│         dwc3_host_init()   [host.c]                      │
└─────────────────────────────────────────────────────────┘
        │
        │  platform_device_alloc("xhci-hcd", ...)
        ▼
┌─────────────────────────────────────────────────────────┐
│ nowe urządzenie platformowe: "xhci-hcd"                  │
│ (rodzic = urządzenie DWC3, dostaje zasoby MMIO + IRQ)    │
└─────────────────────────────────────────────────────────┘
        │
        │  binduje się do sterownika
        ▼
┌─────────────────────────────────────────────────────────┐
│ xhci-plat.c  (glue driver dla xHCI na platform_device)   │
│      │                                                    │
│      ▼                                                    │
│ xhci.c  (rdzeń logiki zgodnej ze specyfikacją xHCI)      │
│                                                           │
│ xHCI = eXtensible Host Controller Interface              │
│ (standard Intela: jak software steruje kontrolerem       │
│  hosta USB — enumeracja portów, transfery, zarządzanie   │
│  deskryptorami TRB itd.)                                 │
└─────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────┐
│ usbcore  (ogólna warstwa USB w jądrze Linuksa)           │
│      │                                                    │
│      ▼                                                    │
│ realne urządzenia USB podłączone do portu                │
│ (pendrive, kamera, hub, itd. — enumerowane standardowo)  │
└─────────────────────────────────────────────────────────┘
```


Czyli finalnie: dr_mode → dwc3_host_init → urządzenie "xhci-hcd" → xhci_plat_probe → dwa usb_hcd (USB2 + USB3) → usbcore → realne urządzenie na porcie


```
xhci_plat_probe()
    └─ usb_add_hcd(hcd, irq, ...)
           └─ (standardowy callback hc_driver->reset)
                  └─ xhci_init()   [xhci.c:574]
                         └─ xhci_mem_init()   [xhci.c:589 → xhci-mem.c:2359]
                                ├─ alokuje DCBAA
                                ├─ xhci_ring_alloc(..., TYPE_COMMAND, ...)  → cmd_ring
                                └─ xhci_ring_alloc(..., TYPE_EVENT, ...)   → event_ring
```