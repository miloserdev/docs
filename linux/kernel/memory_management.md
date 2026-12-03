---
aliases:
- Linux memory management
- kmalloc and vmalloc
- GFP flags
- Linux page allocator
tags:
  - linux
  - kernel
  - memory
  - allocator
  - gfp
  - cheatsheet
---

# Kernel memory management: pages, slabs and GFP flags
> pick the allocator from the object size, contiguity and context; `GFP_KERNEL` may sleep, `GFP_ATOMIC` is for contexts that cannot

## 1. The physical model

The kernel manages physical memory in **pages** (usually 4 KiB, but the base page size is architecture-dependent) grouped into:

- **NUMA nodes** — memory local to a CPU socket or cluster;
- **zones** — `ZONE_DMA`, `ZONE_DMA32`, `ZONE_NORMAL`, and the legacy `ZONE_HIGHMEM` on 32-bit systems;
- **folios** — a folio is one or more physically contiguous pages treated as a unit by the page cache and many modern APIs; `struct page` remains the per-page descriptor.

The **buddy allocator** hands out power-of-two page blocks (orders 0..MAX_PAGE_ORDER) and merges free buddies on release. Per-CPU page lists satisfy most order-0 allocations without taking the zone lock.

## 2. Choosing an allocator

```mermaid
flowchart TD
  need["allocation"] --> ctx{"can sleep?"}
  ctx -->|yes| gfp["GFP_KERNEL"]
  ctx -->|no| atomic["GFP_NOWAIT"]
  gfp --> kind{"what is needed?"}
  atomic --> kind
  kind -->|"small object"| slab["kmalloc / kmem_cache"]
  kind -->|"large, virtually contiguous"| vmalloc["vmalloc"]
  kind -->|"size unknown"| kvmalloc["kvmalloc"]
  kind -->|"raw pages"| pages["alloc_pages"]
```

| Need | API | Properties |
|---|---|---|
| small object | `kmalloc()` / `kzalloc()` | physically contiguous, slab-backed, bounded by `KMALLOC_MAX_SIZE` |
| many objects of one type | `kmem_cache_create()` + `kmem_cache_alloc()` | dedicated slab cache, constructor optional |
| large virtually contiguous buffer | `vmalloc()` / `vzalloc()` | virtually contiguous, not physically; page-table overhead |
| large, prefer contiguous | `kvmalloc()` | tries `kmalloc`, falls back to `vmalloc`; may be physically fragmented |
| raw pages | `alloc_pages()` / `alloc_page()` | returns `struct page *`; order-based |
| raw pages as a virtual address | `__get_free_pages()` | returns an address; `free_pages()` |
| driver-managed object | `devm_kzalloc()` and friends | freed automatically on device detach |

For a buffer, start with `kzalloc(size, GFP_KERNEL)`. For an array, use `kmalloc_array()`/`kcalloc()` and the `struct_size()`/`array_size()` helpers so the multiplication cannot overflow. If the size is unknown or may exceed the kmalloc limit, use `kvmalloc()`.

`kmalloc()` returns memory aligned to at least `ARCH_KMALLOC_MINALIGN`; the maximum allocation is limited by the page allocator's maximum order. Large `kmalloc` requests can fail even when total memory is available, because they need a contiguous block.

## 3. GFP flags and context

The GFP flags tell the allocator which zones are acceptable, how hard to try, and whether reclaim is allowed.

| Flag | Use |
|---|---|
| `GFP_KERNEL` | process context; may sleep and trigger direct reclaim |
| `GFP_NOWAIT` | atomic context; no direct reclaim or I/O, may fail |
| `GFP_ATOMIC` | emergency fallback; may dip into memory reserves |
| `GFP_KERNEL_ACCOUNT` | accounted kernel allocation for user-triggered data |
| `GFP_USER`, `GFP_HIGHUSER`, `GFP_HIGHUSER_MOVABLE` | user-space pages, increasing mobility |
| `__GFP_ZERO` | zero the returned memory |
| `__GFP_NORETRY` | fail early instead of disruptive reclaim |
| `__GFP_RETRY_MAYFAIL` | try hard but do not invoke the OOM killer |
| `__GFP_NOFAIL` | loop until success; dangerous for large orders |
| `GFP_DMA`, `GFP_DMA32` | legacy address limits; prefer the DMA API |

`GFP_KERNEL` implies `__GFP_RECLAIM`: it can call direct reclaim, perform I/O and sleep. Calling it from a hardirq handler, a spinlock-protected section or an RCU read-side section is a bug. Use `GFP_NOWAIT` in atomic context and provide a fallback when it fails.

`GFP_NOFS`/`GFP_NOIO` historically prevented reclaim recursion into filesystem or block paths. Since 4.12 the preferred approach is the scoped `memalloc_nofs_save()`/`memalloc_noio_save()` APIs around the critical section.

## 4. The page allocator

```c
/* kernel-side sketch; not compiled here */
struct page *page = alloc_pages(GFP_KERNEL | __GFP_ZERO, order);
void *addr = page_address(page);

if (!page)
	return -ENOMEM;

__free_pages(page, order);
```

`alloc_pages()` allocates `2^order` contiguous pages; `alloc_page()` is order 0. `__get_free_pages()` returns a kernel virtual address directly and is freed with `free_pages()`. On highmem systems, use `kmap_local_page()`/`kunmap_local()` around access; on 64-bit systems highmem is normally absent.

Pages from the page allocator are not zeroed unless `__GFP_ZERO` is set, and they are not a general-purpose object allocator. Prefer `kmalloc`/slab for structured kernel objects.

## 5. Slab caches

`kmalloc` is backed by a slab allocator (SLUB on most systems). For many identical objects, create a dedicated cache:

```c
/* kernel-side sketch */
struct demo_obj {
	u64 value;
};

static struct kmem_cache *demo_cache;

demo_cache = kmem_cache_create("demo_obj", sizeof(struct demo_obj),
                               0, 0, NULL);
struct demo_obj *obj = kmem_cache_alloc(demo_cache, GFP_KERNEL);
```

`kmem_cache_create()` takes the object size, alignment, flags and an optional constructor. `kmem_cache_alloc()` returns one object; `kmem_cache_free()` returns it. Free every object before `kmem_cache_destroy()`. A slab cache reduces fragmentation and improves locality compared with many independent `kmalloc` calls.

`kmalloc` objects can be freed with `kfree()` or `kvfree()`; slab objects with `kmem_cache_free()`, `kfree()` or `kvfree()`. Use the allocator's matching free function unless you are deliberately using the generic `kvfree()` for a pointer whose origin you track.

## 6. vmalloc and kvmalloc

`vmalloc()` builds a virtually contiguous mapping from non-contiguous pages. It is useful for large buffers that do not need physical contiguity, but it consumes page-table entries and is slower on the mapping path.

`kvmalloc()` tries `kmalloc()` first and falls back to `vmalloc()`; the result may be physically fragmented, so do not pass it to a device that requires contiguous DMA. Free it with `kvfree()`. Check the documentation before combining `kvmalloc()` with unusual GFP flags.

## 7. Address spaces and the page cache

User processes have an `mm_struct` with a list of VMAs (`struct vm_area_struct`). A page fault asks the VMA's `vm_operations_struct` (or the file's `address_space`) to provide the page. Drivers that map device memory use `remap_pfn_range()` or `vm_insert_page()`; long-term pinning uses `pin_user_pages()` and must be paired with the corresponding unpin.

The page cache holds file data in memory. Current kernels organize it with **folios**, which track one or more pages, dirty/writeback state and the owning `address_space`. The page cache is the reason a second read of a file does not hit storage; reclaim decides when those folios can be dropped.

## 8. Reclaim, pressure and NUMA

When free pages fall below the zone watermarks, the kernel wakes `kswapd` and, if necessary, performs direct reclaim in the allocating task. Reclaim walks the LRU lists, calls shrinkers and writes back dirty data. If reclaim cannot free enough memory, the OOM killer may select a victim; `__GFP_NOFAIL` and `GFP_KERNEL` allocations have different failure semantics.

On NUMA systems, `alloc_pages_node()` and `numa_node_id()` steer allocations to a node; `GFP_THISNODE` forbids fallback to another node. Per-CPU page lists absorb most order-0 traffic. Memory policies and cpusets further constrain placement.

## 9. A verified API sketch: all the allocators together

```c
/* kernel-side sketch; not compiled here */
#include <linux/gfp.h>
#include <linux/mm.h>
#include <linux/slab.h>
#include <linux/vmalloc.h>

struct demo_obj {
	u64 value;
};

static struct kmem_cache *cache;

static int __init demo_init(void)
{
	struct demo_obj *obj = NULL;
	struct page *page = NULL;
	void *buf = NULL, *v = NULL, *kv = NULL;
	int ret = -ENOMEM;

	cache = kmem_cache_create("demo_obj", sizeof(struct demo_obj),
	                          0, 0, NULL);
	if (!cache)
		return -ENOMEM;

	buf = kzalloc(4096, GFP_KERNEL);
	page = alloc_page(GFP_KERNEL | __GFP_ZERO);
	v = vmalloc(1 << 20);
	kv = kvmalloc(1 << 20, GFP_KERNEL);
	obj = kmem_cache_alloc(cache, GFP_KERNEL);
	if (!buf || !page || !v || !kv || !obj)
		goto out;

	obj->value = 42;
	ret = 0;

out:
	if (obj)
		kmem_cache_free(cache, obj);
	kvfree(kv);
	vfree(v);
	if (page)
		__free_page(page);
	kfree(buf);
	kmem_cache_destroy(cache);
	return ret;
}
```

Every allocation is checked, every free is in reverse order, and `kmem_cache_destroy()` happens after the objects are released. The code is a sketch: building it requires kernel headers and a target tree.

## 10. Pitfalls

- Calling `kmalloc(GFP_KERNEL)` from a hardirq handler or while holding a spinlock; it may sleep and reclaim.
- Using `GFP_ATOMIC` as a default; it can drain memory reserves. Prefer `GFP_NOWAIT` with a fallback.
- Assuming `vmalloc` memory is physically contiguous; it is not, so it is unsuitable for most DMA.
- Freeing a `vmalloc` pointer with `kfree`, or a `kmalloc` pointer with `vfree`. Use `kvfree` when the origin is genuinely mixed.
- Forgetting to free the slab objects before `kmem_cache_destroy`.
- Ignoring the return value of `kmalloc`/`alloc_pages`; large allocations fail.
- Integer overflow in `count * size`; use `kmalloc_array`/`struct_size`.
- Using an order-0 page allocator result as if it were zeroed or as a general object.
- Holding a page reference or user-page pin without releasing it.
- Treating `GFP_KERNEL` as "never fails"; the OOM path and `__GFP_NORETRY` change the semantics.

## Sources

- Robert Love, *Linux Kernel Development*, 3rd ed., chapter 12 (memory management) — pages, zones, slabs, `vmalloc` and allocation contexts.
- Linux kernel documentation, *Memory Allocation Guide*: <https://docs.kernel.org/core-api/memory-allocation.html>
- Linux kernel documentation, *Memory Management APIs*: <https://docs.kernel.org/core-api/mm-api.html>
- Current kernel source: `include/linux/slab.h`, `include/linux/gfp_types.h`, `mm/page_alloc.c`, `mm/slub.c`, `mm/vmalloc.c`.
- The allocator API sketch was checked against the current documentation; it is not compiled here because it requires a kernel build tree.

## Related

- [[kernel_modules]] — module init/exit lifetime and devres allocation
- [[kernel_synchronization]] — which allocations are legal under spinlocks and RCU
- [[processes_scheduling]] — process context, sleeping and `GFP_KERNEL`
- [[kernel_timers]] — deferred work that allocates from process context
- [[page_allocator]] — zones, buddy lists, per-CPU pages and watermarks
- [[reclaim]] — LRU, kswapd, direct reclaim, shrinkers and OOM
- [[swap]] — swapping anonymous pages, zswap and zram
- [[numa_memory]] — node placement, policies and migration
