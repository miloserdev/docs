---
aliases:
- Linux page allocator
- buddy allocator
- per-CPU pages
- zone watermarks
tags:
  - linux
  - kernel
  - memory
  - page-allocator
  - numa
  - cheatsheet
---

# The Linux page allocator: zones, buddies and per-CPU pages
> the allocator turns a GFP request into pages by walking per-CPU caches, buddy free lists, watermarks, reclaim and compaction

## 1. Physical memory model

Linux describes physical memory as:

- **nodes** — one per NUMA node, each with its own zones;
- **zones** — `ZONE_DMA`, `ZONE_DMA32`, `ZONE_NORMAL`, and `ZONE_HIGHMEM` on 32-bit systems;
- **pages** — the base 4 KiB (or architecture page-size) unit;
- **folios** — one or more contiguous pages managed as a unit by the page cache and many current APIs.

A zone has free lists per **order** and per **migratetype** (unmovable, reclaimable, movable, and reserved/CMA variants). The migratetype separation reduces fragmentation: movable allocations can be grouped so a large contiguous block can still be formed later.

## 2. Buddy allocation

The buddy allocator keeps free blocks of size `2^order` pages. On allocation it takes the smallest suitable block; if only a larger block exists, it splits it and returns the unused half to the free list. On free it merges a block with its buddy when the buddy is free, recursively.

```mermaid
flowchart TD
  req["alloc_pages(order, gfp)"] --> pcp{"order 0 and local PCP has a page?"}
  pcp -->|yes| ret["return page"]
  pcp -->|no| buddy["buddy free list for order"]
  buddy -->|found| ret
  buddy -->|not found| split["split a higher-order block"]
  split --> ret
  buddy -->|none| reclaim["reclaim / compaction / watermark check"]
  reclaim -->|success| buddy
  reclaim -->|fail| fail["return NULL"]
```

The maximum order is `MAX_PAGE_ORDER`. Large requests are naturally harder: they need a contiguous run and may trigger compaction or reclaim.

## 3. Per-CPU pages

Most allocations are order 0. Each CPU keeps a **per-CPU page list (PCP)** containing recently freed pages. An order-0 allocation usually takes a page from the local PCP without touching the zone lock; a free usually returns it there. The PCP is refilled from the buddy lists in batches.

This is why the allocator scales on many-core systems: the common path is a per-CPU operation, and the global zone lock is paid only on the slow path.

## 4. Watermarks and reclaim

Each zone has three watermarks:

- **min** — the reserve that only emergency allocations may dip into;
- **low** — below this, `kswapd` is woken to reclaim in the background;
- **high** — reclaim stops once the zone is back above this mark.

An allocation can:

- succeed from the free lists;
- wake `kswapd` and retry;
- perform **direct reclaim** in the caller's context;
- compact memory to form a higher-order block;
- fail, possibly invoking the OOM killer depending on the GFP flags.

`GFP_KERNEL` allows direct reclaim and may sleep. `GFP_NOWAIT`/`GFP_ATOMIC` avoid direct reclaim; they may fail and must have a fallback.

## 5. A minimal allocation

```c
/* kernel-side sketch; not compiled here */
struct page *page = alloc_pages(GFP_KERNEL | __GFP_ZERO, order);
if (!page)
	return -ENOMEM;

void *addr = page_address(page);   /* lowmem; use kmap_local_page on highmem */
/* ... use the pages ... */
__free_pages(page, order);
```

`alloc_page()` is the order-0 shorthand. `__get_free_pages()` returns a virtual address and is freed with `free_pages()`.

## 6. Compaction and fragmentation

Fragmentation is about the *arrangement* of free pages, not the total count. Compaction moves movable pages to create a contiguous block; it can fail if pages are pinned or unmovable. `CMA` reserves regions for large contiguous allocations by movable pages that can be migrated away.

Tools to inspect the state:

```bash
cat /proc/buddyinfo
cat /proc/pagetypeinfo
cat /proc/zoneinfo
```

`buddyinfo` shows free blocks per order and zone; `pagetypeinfo` shows the migratetype mix; `zoneinfo` shows watermarks and counters.

## 7. NUMA placement

A zone belongs to a node. The allocator prefers the local node; `GFP_THISNODE` forbids fallback, and a memory policy can bind or interleave allocations across nodes. Remote allocation is allowed by default when the local node is under pressure, at a latency cost.

See [[numa_memory]] for policies, balancing and migration.

## 8. Pitfalls

- Allocating a high order in an atomic context; compaction/reclaim cannot run and the request fails.
- Assuming `GFP_ATOMIC` is free; it may consume reserves.
- Forgetting `__GFP_ZERO` and exposing stale page contents.
- Using `page_address()` on highmem; use `kmap_local_page()`.
- Retrying a failed high-order allocation forever instead of falling back to `vmalloc` or smaller pages.
- Mixing migratetypes and fragmenting a movable block.
- Ignoring watermarks when tuning; a zone below `min` is in emergency mode.
- Freeing with the wrong order or freeing an already-free page.

## Sources

- Mel Gorman, *Understanding the Linux Virtual Memory Manager* (2004): chapters 2–4 (physical page allocation, zones, per-CPU allocator).
- Linux kernel documentation, *Physical Memory* and *Page Allocation*: <https://docs.kernel.org/mm/physical_memory.html>, <https://docs.kernel.org/mm/page_allocation.html>
- Linux kernel documentation, *Memory Allocation Guide*: <https://docs.kernel.org/core-api/memory-allocation.html>
- Current kernel source: `mm/page_alloc.c`, `include/linux/gfp_types.h`, `include/linux/mmzone.h`.
- The allocation sketch is a summary; it is not compiled here.

## Related

- [[reclaim]] — what happens when free lists and watermarks are exhausted
- [[swap]] — evicting anonymous pages to make room
- [[numa_memory]] — node placement, policies and migration
- [[memory_management]] — the allocator overview and GFP flags
- [[mtx_memory]] — a teaching OS's simpler free-list and page management
