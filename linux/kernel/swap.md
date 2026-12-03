---
aliases:
- Linux swap
- swap cache
- zswap zram
tags:
  - linux
  - kernel
  - memory
  - swap
  - zswap
  - cheatsheet
---

# Swap: evicting anonymous pages to backing store
> an anonymous page cannot be dropped like clean file data; swap writes it to a swap area and leaves a swap entry in the PTE so a later fault can bring it back

## 1. Why swap

File-backed pages can be dropped and re-read from their file. Anonymous pages (heap, stack, private mappings) have no file to re-read from, so reclaim needs a backing store: **swap**.

Swap is not a substitute for RAM; it trades memory pressure for I/O. On a fast NVMe device it can prevent OOM kills; on a slow device it can turn a memory problem into a latency problem.

## 2. Swap areas

A swap area is a block device partition or a swap file. Each area has a `struct swap_info_struct` describing:

- the backing device/inode;
- the swap map (which slots are used);
- priorities (areas with higher priority are used first);
- flags such as discard/SSD hints.

Swap slots are indexed by a swap entry stored in the page-table entry. The entry encodes the swap type, the slot number and, for some architectures, a protection or offset field.

## 3. Swap-out

Reclaim selects an anonymous folio and:

1. allocates a swap slot;
2. writes the page to the swap area;
3. stores the swap entry in the PTE, clearing the present bit;
4. releases the physical page.

The folio may remain in the **swap cache** while it is still mapped or dirty, so a quick re-fault can find it in memory without reading the disk again.

## 4. Swap-in

A not-present PTE with a swap entry causes a minor/major fault:

```mermaid
sequenceDiagram
  participant cpu
  participant mm
  participant swap
  cpu->>mm: page fault on swap entry
  mm->>swap: lookup swap cache
  alt cached
    swap-->>mm: folio in memory
  else not cached
    mm->>swap: read swap slot
    swap-->>mm: page data
  end
  mm->>mm: install PTE, release swap slot when safe
  mm-->>cpu: retry instruction
```

Swap-in can read ahead neighboring slots, and zswap/zram may satisfy the read from compressed memory instead of storage.

## 5. zswap and zram

- **zswap** is a compressed front swap cache: pages are compressed in RAM before being written to the real swap device; a hit avoids the disk write/read.
- **zram** is a compressed block device in RAM used as a swap area; it trades CPU for memory and is common on small devices.

Both reduce swap I/O at the cost of CPU and memory for compressed data. They are not a replacement for measuring actual memory demand.

## 6. Swappiness and thrashing

`vm.swappiness` biases the kernel toward evicting anonymous pages versus dropping file pages. Higher values favor swap; lower values favor file-cache reclaim.

**Thrashing** is the pathological case: the working set does not fit, pages are swapped out and immediately faulted back, and the system spends its time in I/O. Symptoms:

- high `pgmajfault` and swap in/out;
- low CPU utilization with high I/O wait;
- long direct-reclaim stalls.

The fix is to reduce the working set, add memory, or fix an application leak, not to tune swap harder.

## 7. Commands

```bash
swapon --show
cat /proc/swaps
grep -E 'Swap|MemAvailable' /proc/meminfo
```

To add a swap file:

```bash
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
```

The file must not have holes (use `fallocate` or `dd`), and the filesystem must support swap files; some filesystems or configurations do not.

## 8. Pitfalls

- Putting swap on a slow device and expecting low latency.
- Ignoring major faults; a high rate means the working set is being evicted.
- Using a sparse swap file; the kernel may reject it or behave badly.
- Enabling zram/zswap without enough CPU headroom.
- Forgetting that swap-in requires free memory; the fault can trigger reclaim again.
- Assuming swap prevents OOM; it only delays it if demand keeps growing.
- Tuning swappiness as a fix for an application leak.
- Ignoring cgroup memory limits, which can trigger reclaim/OOM inside a container regardless of host swap.

## Sources

- Mel Gorman, *Understanding the Linux Virtual Memory Manager* (2004): chapter 11 (swap management, swap cache, swap-out/in).
- Linux kernel documentation, *Swap*: <https://docs.kernel.org/mm/swap.html>
- Linux kernel documentation, *zswap*: <https://docs.kernel.org/admin-guide/mm/zswap.html>
- Current kernel source: `mm/swap.c`, `mm/swapfile.c`, `mm/swap_state.c`, `mm/zswap.c`.
- The fault sequence is a conceptual summary; it is not compiled.

## Related

- [[reclaim]] — the pressure that triggers swap-out
- [[page_allocator]] — where freed swap pages return to the free lists
- [[memory_management]] — allocation contexts and page-cache reclaim
- [[block_io]] — the block layer beneath a swap device
- [[vfs]] — file-backed pages that are reclaimed without swap
