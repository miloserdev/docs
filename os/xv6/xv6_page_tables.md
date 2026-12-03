---
aliases:
- xv6 page tables
- xv6 virtual memory
- x86 two-level paging
tags:
  - os
  - xv6
  - virtual-memory
  - paging
  - x86
  - cheatsheet
---

# xv6 page tables: two levels, one address space per process
> a 32-bit x86 two-level table, 4 KiB pages, and a kernel mapped above KERNBASE into every process

## 1. The translation

xv6 runs on 32-bit x86 without PAE. A virtual address is split into three fields:

```text
31        22 21        12 11          0
+-----------+------------+-------------+
| directory |   table    |   offset    |
|  10 bits  |  10 bits   |   12 bits   |
+-----------+------------+-------------+
```

The page directory has 1024 page-directory entries (PDEs), each pointing to a page table with 1024 page-table entries (PTEs). Each entry refers to a 4 KiB physical page. The page directory's physical address lives in `CR3`; the paging hardware walks two levels and raises a page fault when either level is not present.

```mermaid
flowchart LR
  va["virtual address"] --> pdx["PDE index (10 bits)"]
  pdx --> pd["page directory (CR3)"]
  pd --> pte["page table"]
  va --> ptx["PTE index (10 bits)"]
  ptx --> pte
  pte --> ppn["physical page number"]
  va --> off["offset (12 bits)"]
  ppn --> pa["physical address"]
  off --> pa
```

A small userspace program can show the index arithmetic without touching the kernel:

```c
#include <stdint.h>
#include <stdio.h>

#define PDX(va) (((uint32_t)(va) >> 22) & 0x3ff)
#define PTX(va) (((uint32_t)(va) >> 12) & 0x3ff)
#define OFF(va) ((uint32_t)(va) & 0xfff)

int main(void)
{
	uint32_t va = 0x8040a123;   /* a kernel-space example address */
	printf("PDX=%u PTX=%u OFF=0x%03x\n", PDX(va), PTX(va), OFF(va));
	return 0;
}
```

Compiled and run with GCC 16.2; it prints `PDX=513 PTX=10 OFF=0x123`.

## 2. Entry flags

The PDE and PTE share the same layout except that the PDE's dirty bit is unused. The important flags are:

| Flag | Meaning |
|---|---|
| `PTE_P` | present: without it, a reference faults |
| `PTE_W` | writable; clear means read-only |
| `PTE_U` | user-accessible; clear means supervisor-only |
| `PTE_WT` | write-through caching |
| `PTE_CD` | cache disabled |
| `PTE_A` | accessed |
| `PTE_D` | dirty (PTE only) |

xv6 sets `PTE_P` on every valid mapping, `PTE_W` for writable pages, and `PTE_U` only on user pages. Kernel mappings above `KERNBASE` deliberately leave `PTE_U` clear so user mode cannot read or write the kernel image.

## 3. The address-space layout

xv6 uses a split address space:

- user memory starts at virtual address 0 and grows upward, but cannot cross `KERNBASE`;
- `KERNBASE` is `0x80000000`;
- above `KERNBASE`, every process's page table maps the kernel's code, data and devices.

The kernel mapping is identical in every process, so entering the kernel on a system call or interrupt does not require switching page tables. The kernel can also access user memory directly by using the user part of the current page table.

The initial boot page table uses 4 MiB super pages (the `PTE_PS` bit in a PDE) to map low physical memory and the kernel. Per-process tables are built with ordinary 4 KiB mappings; this keeps user memory allocation fine-grained.

## 4. Building a mapping

xv6's `walkpgdir()` mirrors the hardware walk:

1. index the page directory with the top 10 bits;
2. if the PDE is not present and allocation is requested, allocate a zeroed page-table page and install it;
3. index that page table with the next 10 bits;
4. return the PTE address.

`mappages()` loops over a virtual range, calls `walkpgdir()` for each page, installs the physical page number and flags, and fails if an entry is already present. `setupkvm()` creates a new page directory and installs the kernel mappings; `allocuvm()` allocates and maps user pages; `deallocuvm()` unmaps and frees them; `loaduvm()` loads ELF segments.

```c
/* x86 pseudocode: the shape of the walk, not xv6 source */
uint32_t *walk(uint32_t *pgdir, uint32_t va, int alloc)
{
	uint32_t *pde = &pgdir[PDX(va)];
	if (!(*pde & PTE_P)) {
		if (!alloc) return 0;
		uint32_t *pt = alloc_page_table_page();
		*pde = V2P(pt) | PTE_P | PTE_W | PTE_U;
	}
	uint32_t *pt = P2V(*pde & ~0xfff);
	return &pt[PTX(va)];
}
```

The physical-address conversion is essential: page tables contain physical addresses, while the kernel manipulates them through the direct map above `KERNBASE` (`P2V`/`V2P` in xv6's `memlayout.h`).

## 5. Switching address spaces

- `switchuvm(p)` loads the process's page directory into `CR3` and sets up the TSS so the kernel has the process's kernel stack.
- `switchkvm()` loads the kernel's page directory when the CPU is idle.
- A CR3 reload flushes non-global TLB entries; changing a live mapping without a flush can leave the old translation in the TLB.

`fork()` calls `copyuvm()`: it creates a new page directory with the kernel mappings and copies every user page into newly allocated physical pages. `exec()` creates a fresh page table, loads the new image, and switches to it on success.

## 6. What xv6 does not do

- **No demand paging.** User pages are allocated and mapped eagerly by `sbrk`/`exec`; a page fault is a protection error, not a lazy allocation request.
- **No copy-on-write `fork`.** The child gets physical copies of the parent's user pages.
- **No swapping.** A page fault does not evict another page to disk.
- **No user/kernel page-table split.** The kernel is mapped in every process; a separate kernel page table would improve isolation but would require a switch on every entry.

These omissions keep the teaching kernel small. They are also the first differences to notice when comparing xv6 with a production kernel.

## 7. Pitfalls

- Setting `PTE_U` on a kernel mapping; user mode can then reach the kernel.
- Forgetting `PTE_P`; the mapping exists in memory but the hardware treats it as absent.
- Marking a page writable without `PTE_W`; writes fault even though the physical page is writable.
- Forgetting that page tables hold **physical** addresses, not kernel virtual addresses.
- Changing a page-table entry without invalidating the TLB.
- Assuming `fork` shares pages; xv6 copies them, so a write in the child does not affect the parent.
- Letting user `sbrk` grow past `KERNBASE`; the kernel must reject the request.
- Freeing a page table or user page twice after an error path.

## Sources

- Russ Cox, Frans Kaashoek, Robert Morris, *xv6*, draft 4 Sep 2018: chapter 2 (page tables: hardware walk, PTE flags, kernel/user layout, `walkpgdir`, `setupkvm`, `switchuvm`, `copyuvm`, super pages), chapter 1 (address-space creation) and chapter 3 (trap interaction).
- xv6 source: `vm.c`, `mmu.h`, `memlayout.h` (`KERNBASE`, `P2V`, `V2P`).
- Intel 64 and IA-32 Architectures Software Developer's Manual, volume 3A, chapter 4 (paging).
- The index-arithmetic example was compiled and run with GCC 16.2.

## Related

- [[xv6_processes]] — the `struct proc` whose `pgdir` owns this address space
- [[xv6_traps]] — the user/kernel transition that relies on the kernel mapping
- [[memory_management]] — Linux page allocation and address-space management
- [[abi]] — how virtual addresses and page layouts cross the program/kernel boundary
