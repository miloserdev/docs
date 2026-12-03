---
aliases:
- MTX memory management
- MTX paging
- MTX protected mode memory
tags:
  - os
  - mtx
  - memory
  - paging
  - segmentation
  - cheatsheet
---

# MTX memory management: from a free list to demand paging
> the book starts with variable partitions and a free list, then adds segmentation, paging, demand paging and protection in protected mode

## 1. What has to be managed

Memory management answers four questions:

- where does a process's code, data and stack live;
- how is a virtual address translated to a physical one;
- what happens when the requested page is not resident;
- how are processes prevented from touching each other's memory.

MTX develops the answer in stages because the x86 offers several mechanisms: real-mode segmentation, protected-mode segmentation, and paging.

## 2. Real-mode MTX: a free list

In real mode MTX manages a heap with a free list. Allocation searches for a block large enough, splits it, and returns the payload; free returns the block and coalesces adjacent free blocks. This is the classic variable-partition allocator:

- **first fit** — take the first block that fits; fast, can fragment the low end;
- **best fit** — take the smallest sufficient block; less waste, slower search;
- **worst fit** — take the largest block; leaves larger remainders.

Fragmentation is the main problem. Compaction can move allocated blocks together, but it requires relocating pointers or copying data. The book discusses overlay and swapping as ways to fit a program into less memory than it logically needs.

## 3. Segmentation

An x86 segment is a base/limit pair plus protection bits. A logical address is `segment:offset`; the CPU adds the segment base to the offset and checks the limit. Segments can describe code, data, stack and per-process address spaces.

In protected mode the descriptors live in the GDT or LDT. Each descriptor has:

- a base and limit;
- a present bit;
- a descriptor privilege level (DPL);
- code/data/stack type and read/write/execute permissions.

MTX32.1 uses protected-mode segments to give each process its own space. The advantage is fine-grained protection; the disadvantage is that segment management and sharing become complex.

## 4. Paging

Paging divides memory into fixed-size pages (4 KiB on x86) and maps virtual pages to physical frames through a page directory and page tables. The page-table entry carries:

- the physical frame number;
- present, writable and user bits;
- accessed and dirty bits;
- cache control bits.

```mermaid
flowchart LR
  va["virtual address"] --> seg["segment base + offset"]
  seg --> pdir["page directory"]
  pdir --> ptab["page table"]
  ptab --> frame["physical frame"]
  frame --> pa["physical address"]
```

MTX32.2 uses **static paging**: page tables are set up for the known process images. PMTX adds **dynamic paging**: pages are allocated on demand, page tables grow, and a page fault can bring in a page from disk or allocate a zero page.

## 5. Demand paging

A demand-paged system does not load every page at exec time:

1. the page table entry is marked not-present;
2. the first access raises a page fault;
3. the fault handler finds or allocates a frame;
4. it reads the page from the executable or swap;
5. it updates the PTE and returns; the faulting instruction retries.

If no free frame exists, the kernel evicts a victim page. A clean page can be dropped; a dirty page must be written back first. Replacement policies in the book include FIFO and LRU-style approximations; the exact policy is less important than the invariants: never evict a pinned/kernel page, and update the TLB after changing a PTE.

The page fault handler must distinguish:

- a **not-present** page that can be supplied;
- a **protection violation** (write to read-only, user access to supervisor);
- an access outside the process's valid range, which kills the process.

## 6. Protection

Protection appears at several levels:

- segment DPL and type bits;
- page directory/table user/supervisor and read/write bits;
- the kernel/user address-space split;
- validating user pointers before the kernel follows them.

A kernel that maps user pages into its own address space must be careful: a malicious user pointer can otherwise make the kernel read or write arbitrary memory. The copy helpers and explicit range checks are part of the memory-management design, not an afterthought.

## 7. The MTX versions

| Version | Mechanism |
|---|---|
| real-mode MTX | free-list heap, no paging |
| MTX32.1 | protected-mode segmentation |
| MTX32.2 | static paging for known images |
| PMTX | dynamic paging, demand paging and protection |

Each version keeps the same process abstraction but changes how an address becomes a physical byte. Reading the versions in order shows why hardware support matters: segmentation gives protection without paging; paging gives demand loading and a flat address space; combining them gives the modern model.

## 8. Pitfalls

- Forgetting the segment limit check or using the wrong DPL; protection is bypassed.
- Assuming a page is present because the virtual address is valid; check the PTE.
- Not flushing the TLB after changing a PTE; the old translation survives.
- Evicting a dirty page without writeback; data is lost.
- Evicting a kernel or pinned page; the kernel faults inside the fault handler.
- Treating a page fault as always "allocate a page"; a protection fault must kill or signal the process.
- Ignoring fragmentation in the free-list allocator; a large request fails despite enough total free memory.
- Letting user pointers bypass the user/supervisor boundary in a copy routine.

## Sources

- K.C. Wang, *Design and Implementation of the MTX Operating System*, Springer 2015: chapter 7 (memory-management goals, virtual/physical addresses, variable partitions, overlay, swapping, segmentation, paging, demand paging, file mapping, real-mode MTX memory management, compaction, protection) and chapter 14.2/14.6–14.8 (protected-mode memory, MTX32.1 segmentation, MTX32.2 static paging, PMTX dynamic paging).
- Intel 64 and IA-32 Architectures Software Developer's Manual, volume 3A (segmentation and paging).
- The page-walk sketch is an original summary; it is not compiled here.

## Related

- [[mtx_processes]] — the process whose address space is being managed
- [[memory_management]] — Linux zones, buddy/slab and GFP allocation
- [[xv6_page_tables]] — a simpler two-level x86 page-table implementation
- [[arm_virtualization]] — stage-2 translation as another form of memory protection
