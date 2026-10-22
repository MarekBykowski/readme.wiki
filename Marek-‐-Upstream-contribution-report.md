[[HOME]]  

# Upstream contribution report

Generated: 2026-10-22 19:35 · pattern: `bykowski` · branch: default (HEAD) of each repo

## Summary

| Project | Commits | Files | +lines | -lines | First | Last | Trailers |
|---|---:|---:|---:|---:|---|---|---:|
| Linux kernel (mainline) | 3 | 3 | 4 | 0 | 2019-10-07 | 2022-09-09 | 0 |
| U-Boot | 2 | 3 | 53 | 4 | 2020-02-03 | 2020-04-29 | 0 |
| TF-A (Trusted Firmware-A) | 0 |  |  |  | — | — | 0 |
| tf-a-tests | 1 | 3 | 66 | 66 | 2019-12-17 | 2019-12-17 | 0 |

## Linux kernel (mainline)

### Identities

```
      3 Marek Bykowski <marek.bykowski@gmail.com>
```

### Authored commits (3)

| Commit | Date | Release | Files | +/- | Title |
|---|---|---|---:|---:|---|
| [`d5e3050c0feb`](https://git.kernel.org/torvalds/c/d5e3050c0feb8bf7b9a75482fafcc31b90257926) | 2022-09-09 | v6.1-rc1 | 1 | +2/-0 | of/fdt: Don't calculate initrd size from DT if start > end |
| [`05daff069f8f`](https://git.kernel.org/torvalds/c/05daff069f8f29436673e8f417b2d0ac805b6f69) | 2019-10-07 | v5.5-rc1 | 1 | +1/-0 | Documentation: Add documentation for CCN-512 DTS binding |
| [`126b0a1700c5`](https://git.kernel.org/torvalds/c/126b0a1700c5c2688d9319286d84db7f75627810) | 2019-10-16 | v5.5-rc1 | 1 | +1/-0 | perf: arm-ccn: Enable stats for CCN-512 interconnect |

### Trailers in others' commits (0)

_None._

## U-Boot

### Identities

```
      2 Marek Bykowski <marek.bykowski@gmail.com>
```

### Authored commits (2)

| Commit | Date | Release | Files | +/- | Title |
|---|---|---|---:|---:|---|
| [`9297e366d6a8`](https://source.denx.de/u-boot/u-boot/-/commit/9297e366d6a847f7ac64f4ec7102b236d8ebe1f4) | 2020-04-29 | v2020.07-rc2 | 2 | +52/-3 | malloc: dlmalloc: add an ability for the malloc to be re-init/init multiple times |
| [`2aa69c9b9d45`](https://source.denx.de/u-boot/u-boot/-/commit/2aa69c9b9d4511d35b372715d6ea4ccebb75a526) | 2020-02-03 | v2020.04-rc2 | 1 | +1/-1 | Kconfig: update LOGLEVEL range |

### Trailers in others' commits (0)

_None._

## TF-A (Trusted Firmware-A)

### Identities

_No matches._

### Authored commits (0)

_None._

### Trailers in others' commits (0)

_None._

## tf-a-tests

### Identities

```
      1 Marek Bykowski <marek.bykowski@gmail.com>
```

### Authored commits (1)

| Commit | Date | Release | Files | +/- | Title |
|---|---|---|---:|---:|---|
| [`d651444dbf8a`](https://review.trustedfirmware.org/plugins/gitiles/TF-A/tf-a-tests/+/d651444dbf8af93e21c4e205d6ada440d9c679ce) | 2019-12-17 | v2.3-rc0 | 3 | +66/-66 | arm: gic: Don't assume the GIC base addresses are within 4G range. |

### Trailers in others' commits (0)

_None._

## Patches posted to mailing lists (lore.kernel.org)

Full results: <https://lore.kernel.org/all/?q=f%3Abykowski>

Patches (excluding "Re:" replies), newest from the feed: 27

| Date | Subject |
|---|---|
| 2026-05-19 | [[PATCH] arm-bsp: use IMAGE_LINK_NAME for FVP disk image path](https://lore.kernel.org/all/20260519155835.3504405-1-marek.bykowski@gmail.com/) |
| 2022-09-09 | [[PATCH v3] of/fdt: Don't calculate initrd size from DT if start > end](https://lore.kernel.org/all/20220909023358.76881-1-marek.bykowski@gmail.com/) |
| 2022-09-08 | [[PATCH v2] of/fdt: Don't calculate phys_initrd_size from DT if start < end](https://lore.kernel.org/all/20220908160519.58041-1-marek.bykowski@gmail.com/) |
| 2022-08-26 | [[PATCH] of/fdt: Don't calculate initrd_start from the DT if 'linux,initrd-end' is 0](https://lore.kernel.org/all/20220826220017.188066-1-marek.bykowski@gmail.com/) |
| 2020-09-04 | [[PATCH v1] armv8: MMU: Fix the memory map for RAM](https://lore.kernel.org/all/20200904191207.GB1815@marek-VirtualBox/) |
| 2020-09-04 | [[PATCH v1] armv8: MMU: Fix the memory map for RAM](https://lore.kernel.org/all/20200904190550.GA1815@marek-VirtualBox/) |
| 2020-09-03 | [[PATCH v1] armv8: MMU: Fix the memory map for RAM](https://lore.kernel.org/all/20200903000106.5016-1-marek.bykowski@gmail.com/) |
| 2020-08-19 | [[PATCHv2] armv8: MMU: Mark code memory Executable, any other Non-Executable](https://lore.kernel.org/all/20200819131723.GA2195@marek-VirtualBox/) |
| 2020-07-21 | [[PATCHv2] armv8: MMU: Mark code memory Executable, any other Non-Executable](https://lore.kernel.org/all/CAHw2UgCbJQTNeUSqmouO_8dXV4JND4D5HghiYKjP2J8PYXzCig@mail.gmail.com/) |
| 2020-06-24 | [[PATCHv2] armv8: MMU: Mark code memory Executable, any other Non-Executable](https://lore.kernel.org/all/20200624123545.GA3926@marek-VirtualBox/) |
| 2020-06-19 | [[PATCHv2] armv8: MMU: Mark code memory Executable, any other Non-Executable](https://lore.kernel.org/all/20200619125332.27726-1-marek.bykowski@gmail.com/) |
| 2020-06-19 | [[PATCH] armv8: MMU: Mark code memory Executable, any other Non-Executable](https://lore.kernel.org/all/20200619112409.27523-1-marek.bykowski@gmail.com/) |
| 2020-04-29 | [[PATCH v3] malloc: dlmalloc: add an ability for the malloc to be re-init/init multiple times](https://lore.kernel.org/all/20200429162307.3685-1-marek.bykowski@gmail.com/) |
| 2020-04-29 | [[PATCH v2] malloc: dlmalloc: add an ability for the malloc to be re-init/init multiple times](https://lore.kernel.org/all/20200429123848.17418-1-marek.bykowski@gmail.com/) |
| 2020-04-29 | [[PATCH] malloc: dlmalloc: add an ability for the malloc to be re-init/init multiple times](https://lore.kernel.org/all/20200429121605.16910-1-marek.bykowski@gmail.com/) |
| 2020-04-24 | [[PATCH] dlmalloc: Add an option to default malloc to init](https://lore.kernel.org/all/20200424231935.GA10209@marek-VirtualBox/) |
| 2020-04-21 | [[PATCH] dlmalloc: Add an option to default malloc to init](https://lore.kernel.org/all/20200421110039.GB7613@marek-VirtualBox/) |
| 2020-04-21 | [[PATCH] dlmalloc: Add an option to default malloc to init](https://lore.kernel.org/all/20200421105336.GA7613@marek-VirtualBox/) |
| 2020-04-21 | [[PATCH] dlmalloc: Add an option to default malloc to init](https://lore.kernel.org/all/20200421002134.GB5655@marek-VirtualBox/) |
| 2020-03-18 | [[PATCH] dlmalloc: Add an option to default malloc to init](https://lore.kernel.org/all/20200318121443.14064-1-marek.bykowski@gmail.com/) |
| 2020-02-03 | [[PATCH] Kconfig: update LOGLEVEL range](https://lore.kernel.org/all/20200203104332.14609-1-marek.bykowski@gmail.com/) |
| 2019-10-15 | [[meta-oe] [PATCH] lmbench: fix/clean-up the build for lmbench](https://lore.kernel.org/all/1571141621-20235-1-git-send-email-marek.bykowski@gmail.com/) |
| 2019-10-07 | [[PATCH 2/2] Documentation: Add documentation for CCN-512 DTS binding](https://lore.kernel.org/all/1570454475-2848-2-git-send-email-marek.bykowski@gmail.com/) |
| 2019-10-07 | [[PATCH 1/2] bus: arm-ccn: Enable stats for CCN-512 interconnect](https://lore.kernel.org/all/1570454475-2848-1-git-send-email-marek.bykowski@gmail.com/) |
| 2019-10-07 | [[PATCH 2/2] Documentation: Add documentation for CCN-512 DTS binding](https://lore.kernel.org/all/1570454475-2848-2-git-send-email-marek.bykowski@gmail.com/) |
| 2019-10-07 | [[PATCH 1/2] bus: arm-ccn: Enable stats for CCN-512 interconnect](https://lore.kernel.org/all/1570454475-2848-1-git-send-email-marek.bykowski@gmail.com/) |
| 2019-04-09 | [[PATCH] drivers/firmware: arch64: Add SMC call testing module](https://lore.kernel.org/all/1554821161-4623-1-git-send-email-marek.bykowski@gmail.com/) |

## Changes in Gerrit (review.trustedfirmware.org)

Addresses checked: marek.bykowski@gmail.com

| Created | Project | Status | Subject |
|---|---|---|---|
| 2019-12-17 | TF-A/tf-a-tests | MERGED | [arm: gic: Don't assume the GIC base addresses are within 4G range.](https://review.trustedfirmware.org/c/TF-A/tf-a-tests/+/2834) |

## U-Boot Patchwork (patchwork.ozlabs.org)

_Fetch error: HTTP Error 502: Proxy Error_
