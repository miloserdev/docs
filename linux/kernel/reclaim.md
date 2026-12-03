---
aliases:
- Linux page reclaim
- kswapd direct reclaim
- MGLRU
- OOM killer
tags:
  - linux
  - kernel
  - memory
  - reclaim
  - lru
  - oom
  - cheatsheet
---

# Page reclaim: LRU, kswapd and the OOM killer
> when free pages fall below the watermarks the kernel reclaims clean file pages, writes back dirty ones, swaps anonymous pages, and finally invokes the OOM killer if nothing else works

## 1. What reclaim is trying to do

Reclaim frees memory without losing data:

- **clean file pages** can be dropped and re-read from storage later;
- **dirty file pages** must be written back first;
- **anonymous pages** must be swapped out (or dropped with their process) before their frames are freed;
- **kernel objects** are released through shrinkers (caches, slabs, inode/dentry caches).

Reclaim is triggered by the page allocator when a zone falls below its **low** watermark (`kswapd`) or when an allocation cannot proceed (**direct reclaim** in the caller's context).

## 2. The LRU lists

Traditional reclaim keeps pages on LRU lists:

- active and inactive **anonymous** pages;
- active and inactive **file** pages;
- unevictable pages (mlock, ramfs) are kept off the reclaimable lists.

A page is promoted to the active list when it is accessed again; reclaim scans the inactive list first and demotes or evicts. Current kernels manage these lists with **folios**, not individual `struct page` objects, and offer the **multi-generational LRU (MGLRU)** as an alternative that tracks generations of pages and can evict in larger batches.

```mermaid
flowchart TD
  alloc["allocation below watermark"] --> kswapd["wake kswapd / direct reclaim"]
  kswapd --> scan["scan inactive LRU"]
  scan --> clean{"clean file page?"}
  clean -->|yes| free["free the folio"]
  clean -->|no| dirty{"dirty file page?"}
  dirty -->|yes| wb["writeback, then free"]
  dirty -->|no| anon{"anonymous page?"}
  anon -->|yes| swap["swap out (if swap exists)"]
  anon -->|no| shrinker["shrinker / slab reclaim"]
  free --> ok["zone above high watermark"]
  wb --> ok
  swap --> ok
  shrinker --> ok
  ok -->|still short| oom["OOM killer"]
```

## 3. kswapd and direct reclaim

- **kswapd** is a per-node kernel thread that reclaims in the background when a zone drops below `low`; it stops at `high`.
- **Direct reclaim** runs in the allocating task when the allocation cannot wait for kswapd. It can stall the task and perform I/O; `GFP_KERNEL` allows it, `GFP_NOWAIT`/`GFP_ATOMIC` do not.
- **Watermark boosting** can temporarily raise the watermark for a fragmented zone to encourage reclaim/compaction.

Direct reclaim is a latency source: a task that allocates under pressure may spend milliseconds in writeback or swap I/O. Real-time paths avoid `GFP_KERNEL` for this reason.

## 4. Writeback and dirty pages

Dirty file folios cannot be freed until their data reaches storage. Reclaim therefore:

1. starts or waits for writeback;
2. leaves the folio on the LRU until the write completes;
3. frees it once clean.

Dirty throttling limits how much a task can dirty before it is forced to wait, which prevents one writer from filling memory with unflushed data.

## 5. Shrinkers

Caches that are not page-cache LRU pages register **shrinkers**:

- dentry and inode caches;
- filesystem-specific caches;
- slab caches with reclaimable objects.

A shrinker reports how many objects it could free and is asked to free a batch. It must not block indefinitely and must respect the reclaim context (`GFP_NOFS`-style scope is handled by the caller's scoped allocation APIs).

## 6. OOM

If reclaim cannot free enough memory, the OOM killer selects a victim:

- it scores processes by memory use, oom_score_adj, privileges and other heuristics;
- it kills the victim to free its address space;
- the allocation may then succeed.

`/proc/<pid>/oom_score`, `/proc/<pid>/oom_score_adj` and `/proc/<pid>/oom_score_adj` (plus cgroup OOM controls) let administrators influence the choice. An OOM kill is a last resort, not a memory-management strategy.

## 7. Observing reclaim

```bash
grep -E 'pgscan|pgsteal|allocstall|kswapd' /proc/vmstat
cat /proc/zoneinfo
cat /sys/kernel/debug/lru_gen 2>/dev/null   # when MGLRU/debugfs is available
```

- `pgscan`/`pgsteal` — pages scanned and reclaimed;
- `allocstall` — direct reclaim stalls;
- `pgmajfault` — major faults, often from swapped or dropped pages;
- `zoneinfo` — watermarks and per-zone counters.

## 8. Pitfalls

- Assuming reclaim is free; it can perform I/O and stall the allocating task.
- Using `GFP_KERNEL` in a latency-critical path and hitting direct reclaim.
- Pinning pages (`mlock`, `get_user_pages`) and expecting them to be reclaimable.
- Dirtying memory faster than writeback can drain it; dirty throttling exists for a reason.
- Forgetting that anonymous reclaim requires swap; without swap the only option is OOM.
- Misreading `pgscan` as "pages freed"; scan and steal are different.
- Tuning watermarks without measuring; too high wastes memory, too low causes stalls.
- Treating the OOM killer as deterministic; the score is a heuristic.

## Sources

- Mel Gorman, *Understanding the Linux Virtual Memory Manager* (2004): chapter 10 (page reclaim: LRU, kswapd, direct reclaim, shrinkers).
- Linux kernel documentation, *Page Reclaim*: <https://docs.kernel.org/mm/page_reclaim.html>
- Linux kernel documentation, *Multi-Gen LRU*: <https://docs.kernel.org/mm/multigen_lru.html>
- Linux kernel documentation, *Out Of Memory Handling*: <https://docs.kernel.org/mm/oom.html>
- Current kernel source: `mm/vmscan.c`, `mm/lru_gen.c`, `mm/oom_kill.c`.
- The reclaim flow is a conceptual summary; it is not compiled.

## Related

- [[page_allocator]] — watermarks, free lists and the allocation slow path
- [[swap]] — anonymous-page eviction and swap-in
- [[numa_memory]] — per-node reclaim and NUMA balancing
- [[memory_management]] — the overall allocator and GFP context
- [[vfs]] — the page cache and filesystem shrinkers that reclaim calls into
