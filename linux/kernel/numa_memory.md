---
aliases:
- Linux NUMA
- NUMA memory policy
- NUMA balancing
tags:
  - linux
  - kernel
  - memory
  - numa
  - migration
  - cheatsheet
---

# NUMA memory: nodes, policies and balancing
> each node has local memory and a distance to every other node; the allocator prefers local memory, and policies or balancing decide when remote access is acceptable

## 1. Nodes and distances

A NUMA system has multiple memory nodes. Each node has:

- its own zones and free lists;
- local CPUs (usually);
- a distance to every other node (SLIT on ACPI systems);
- NUMA statistics (`numastat`).

Local access is faster than remote access across the interconnect. The kernel's default is **local allocation with fallback**: try the local node, then fall back to other nodes if the local one cannot satisfy the request.

Firmware tables (SRAT/SLIT, or device tree on arm64/RISC-V) describe which CPUs and memory belong to which node and the relative distances.

## 2. Memory policies

A process can constrain where its pages are allocated:

| Policy | Behavior |
|---|---|
| default | local node, fallback allowed |
| bind | allocate only on the specified nodes |
| preferred | prefer one node, fall back to others |
| interleave | round-robin across a node set |

The policy is applied through:

- `mbind()` — set the policy for a memory range;
- `set_mempolicy()` — set the policy for future allocations by the thread;
- `numactl --membind/--preferred/--interleave` — command-line wrapper;
- cpuset memory nodes — a hard restriction on the allowed nodes.

`GFP_THISNODE` in kernel code forbids fallback for one allocation.

## 3. First-touch and balancing

Anonymous memory is usually allocated on the node where the faulting thread runs (**first touch**). A thread that later migrates to another node may keep accessing remote memory.

**NUMA balancing** samples faults and periodically migrates pages or tasks:

- a page heavily accessed by a task on another node can be migrated closer;
- a task can be moved toward its memory;
- the policy is heuristic, not a guarantee.

`/proc/sys/kernel/numa_balancing` controls it; `numactl --balancing` or the sysctl can disable it for latency-sensitive workloads.

```mermaid
flowchart TD
  fault["page fault"] --> policy{"explicit policy?"}
  policy -->|bind/preferred/interleave| target["chosen node set"]
  policy -->|default| local["local node, fallback"]
  local --> balance{"NUMA balancing enabled?"}
  balance -->|yes| sample["sample remote/local faults, migrate"]
  balance -->|no| stay["keep placement"]
  target --> alloc["allocate on node"]
```

## 4. Page migration

Migration moves a page to another node while preserving its contents:

- the page is locked and unmapped or a migration PTE is installed;
- a new page is allocated on the target node;
- the contents are copied;
- the PTE is updated and the old page is freed.

Migration fails if the page is pinned, if the target node has no free memory, or if the page is not migratable (some kernel pages). `move_pages()` exposes migration to user space for selected pages.

Compaction also uses migration: it moves movable pages to create contiguous blocks for huge pages or high-order allocations.

## 5. Observing NUMA

```bash
numactl --hardware
numastat
cat /proc/<pid>/numa_maps
cat /sys/devices/system/node/node*/meminfo
```

- `numastat` — per-node hit/miss and allocation counts;
- `numa_maps` — the policy and node placement of a process's mappings;
- `--hardware` — node count, CPU lists and distances.

A high remote-access rate with available local memory usually means the policy is wrong, the task moved, or first-touch placed the pages on the wrong node.

## 6. Memory tiers and heterogeneous memory

Newer systems add memory tiers (for example DRAM plus CXL memory) with different latency/bandwidth. The kernel can demote cold pages to a slower tier and promote hot pages back, using a tier-aware NUMA policy. The same principles apply: placement is a policy decision, migration is the mechanism, and measurement is required before tuning.

## 7. Pitfalls

- Assuming `numactl --interleave` fixes a bandwidth problem; it may increase latency.
- Binding to a node that has no free memory, causing allocation failure or OOM.
- Ignoring first-touch placement when a process starts on the wrong CPU.
- Pinning pages and expecting NUMA balancing to migrate them.
- Forgetting that cpusets can restrict the allowed nodes independently of the policy.
- Measuring only CPU utilization; remote memory stalls show up as lower IPC and higher latency.
- Migrating pages without accounting for the copy cost and TLB shootdowns.
- Treating NUMA balancing as a hard real-time guarantee.

## Sources

- Mel Gorman, *Understanding the Linux Virtual Memory Manager* (2004): chapters 2–3 (nodes, zones and page allocation) for the placement model; current NUMA details are verified against current kernel documentation.
- Linux kernel documentation, *What is NUMA?*: <https://docs.kernel.org/mm/numa.html>
- Linux kernel documentation, *NUMA Memory Policy*: <https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html>
- Linux kernel documentation, *Page migration*: <https://docs.kernel.org/mm/page_migration.html>
- Current kernel source: `mm/mempolicy.c`, `mm/migrate.c`, `mm/page_alloc.c`.
- The flow diagram is a conceptual summary; it is not compiled.

## Related

- [[page_allocator]] — zones, free lists and local/remote allocation
- [[reclaim]] — per-node reclaim and watermark pressure
- [[memory_management]] — the allocation overview and GFP flags
- [[arm_servers]] — NUMA topology and distance on Arm servers
- [[riscv_servers]] — NUMA and memory layout on RISC-V servers
