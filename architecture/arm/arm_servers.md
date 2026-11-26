---
aliases:
- Neoverse servers
- CMN-700 mesh
- ARM NUMA
- arm64 server topology
tags:
  - architecture
  - arm
  - server
  - numa
  - cache
  - interconnect
  - cheatsheet
---

# ARM servers: Neoverse, CMN-700 and NUMA
> how a pile of out-of-order cores becomes a coherent, non-uniform machine

## 1. Building blocks

A server-class Arm SoC is assembled from four kinds of blocks:

```
   core  core  core  core        ← DSU cluster (shared L3)
      \   |   |   /
        CMN-700 mesh             ← coherent interconnect (CHI)
      /    |    \    \
   DDR/HBM  PCIe  CXL  GIC/SMMU   ← memory, I/O, interrupts, translation
```

- **Core clusters.** A **DSU** (DynamIQ Shared Unit) groups cores with a shared L3 and the cluster's coherency point. Within a cluster, cores are symmetric; across clusters, the mesh takes over.
- **Mesh.** Arm's **CMN-700** is a 2D mesh of crosspoints (XP) carrying **CHI** transactions. It is the coherency home for the whole SoC, not a simple bus.
- **Memory controllers.** Attached to the mesh as slave nodes; HBM and DDR channels are interleaved by address, which is what makes the first level of NUMA visible.
- **I/O and system IP.** PCIe root complexes with **SMMU** for translation, **GIC** (with ITS for MSI), generic timers, and RAS/PMU blocks.

## 2. The Neoverse family

| Family | Target | Character |
|---|---|---|
| Neoverse **E** | edge, throughput | in-order, high efficiency per mm² |
| Neoverse **N** | cloud, scale-out | out-of-order, balanced performance/Watt (N1, N2, N3) |
| Neoverse **V** | HPC, large databases | widest out-of-order, largest ROB and L2, highest single-thread (V1, V2, V3) |

The family names are not a performance ladder you can assume in software: they differ in cache sizes, load-to-use latency and memory-level parallelism, so optimization must be tied to the **SOG/TRM** of the specific core (see [[arm_pipeline]]).

## 3. CMN-700: the coherent mesh

CMN-700 nodes you meet in TRM and in `lscpu`/perf topology output:

| Node | Role |
|---|---|
| **RN-F** | fully coherent request node — a core cluster (via DSU) |
| **RN-I** | I/O request node — non-coherent or I/O-coherent device traffic |
| **HN-F** | home node: snoop filter plus an **L3 cache slice**, the point of coherency for its address range |
| **SN-F** | slave node — memory controller interface |
| **CCG** | CXL/CCIX gateway — cache-coherent links to another chip or an accelerator |

Addresses are interleaved across HN-F slices, so L3 capacity and snoop-filter capacity scale with mesh size. Two properties follow directly:

1. **L3 is physically distributed** — every core sees one L3, but a line lives in one slice; crossing the mesh costs more than a local slice hit. This is the intra-socket NUMA effect that `perf c2c` and PMU "remote" events expose.
2. **Snoop filtering matters** — HN-F tracks which cores hold a line, so a cache-to-cache transfer does not broadcast to every core. Directory state is what makes 100+ core systems viable.

Multi-chip systems connect two meshes through **CCG** links (CCIX or CXL). The link is cache-coherent, but its latency is an order of magnitude above the local mesh, which is exactly what SLIT distances describe.

## 4. NUMA: where the numbers live

Firmware describes the topology to the OS through ACPI:

| Table | Contents |
|---|---|
| **SRAT** | which CPU, memory range and device belongs to which proximity domain (node) |
| **SLIT** | distance matrix between nodes; 10 = local, higher = further |
| **PPTT** | processor hierarchy: sockets, clusters, cores, SMT threads, and the caches at each level |

Linux turns that into `/sys/devices/system/node/node*/` and per-CPU topology:

```bash
numactl -H                    # nodes, sizes, distances
lscpu -e=CPU,NODE,SOCKET,CORE,CACHE   # where each CPU sits
cat /sys/devices/system/node/node0/distance
numastat -p $$                # per-process NUMA hit/miss counters
```

A machine with two sockets and CXL memory typically has three or more nodes: local DDR, remote DDR, and CXL memory with a larger distance. `numactl --membind` and `--cpunodebind` are the blunt tools; `set_mempolicy(MPOL_BIND)` and per-thread affinity are the precise ones.

Two hardware details shape the numbers:

- **Interleaving.** Memory is striped across channels within a node for bandwidth; a "local" access still has a channel-level spread. Firmware chooses the interleave, not the OS.
- **CXL memory.** Type-3 CXL memory appears as a separate NUMA node behind CCG; bandwidth and latency are link-limited, so treating it as ordinary RAM silently degrades latency-sensitive workloads. Tiering/promotion is a software policy.

## 5. Caches, bandwidth and partitioning

- **MPAM** (Memory System Resource Partitioning and Monitoring) lets firmware/OS assign cache ways and memory bandwidth to partitions; the platform describes them in ACPI, and the hardware enforces them on the mesh. It is the Arm answer to Intel RDT/CAT for shared-L3 isolation.
- **Prefetchers** live in the cores and in the mesh; streaming workloads benefit, pointer-chasing does not. SOGs document prefetch behavior per core.
- **Huge pages**: arm64 supports 64 KiB base pages and contiguous-PTE/THP; 2 MiB and 1 GiB blocks reduce TLB pressure. `hugetlbfs` and THP both work; the trade-off is memory waste versus TLB reach.
- **52-bit VA/PA** (FEAT_LVA/LPA) matters for large in-memory databases and for mapping device memory above 48 bits.

## 6. I/O path on a server

A packet or NVMe command crosses: PCIe root complex → **SMMU** (stream table lookup by StreamID, stage-2 for VMs) → mesh RN-I → HN-F slice → memory. Interrupts go the other way as MSIs: the device writes an MSI message, the **GIC ITS** translates (DeviceID, EventID) into an **LPI**, and the target redistributor delivers it.

Consequences for drivers and tuning:

- MSI-X affinity is IRQ affinity: moving the interrupt moves the processing core, but the DMA still lands in the node that owns the buffer — keep both on the same node.
- **SR-IOV** virtual functions each get a StreamID, so each VF can be isolated by the SMMU and assigned to a different VM.
- Non-coherent devices need cache maintenance; coherent ones (`dma-coherent`) do not. See [[arm_memory_model]].

## 7. RAS: errors at scale

The Arm **RAS extension** defines error records and the signaling: corrected errors counted, deferred errors reported as `SError`, fatal errors as `SEI`. Firmware-first handling is the norm — firmware owns the error records (ACPI **HEST**/BERT describe them), and the OS gets a notification through **APEI**/**GHES**. A server kernel logs, isolates the page, and optionally offlines the affected memory; a userspace daemon (rasdaemon) consumes the trace events.

ECC on DDR/HBM and parity on the mesh are platform features, not architecture requirements; the RAS extension is how the platform reports them uniformly.

## 8. Tuning checklist

1. `numactl -H` and `lscpu -e` first — know the topology before changing anything.
2. Pin threads and their buffers to the same node; check with `numastat`.
3. Keep IRQ affinity aligned with the DMA buffer's node.
4. Prefer huge pages for large working sets; measure TLB misses with `perf stat -e dTLB-load-misses`.
5. For shared-L3 isolation, check whether MPAM is described by firmware and enabled.
6. Use `perf c2c` to find cross-slice cache-to-cache traffic; a hot shared line in a remote slice is a design bug, not a hardware one.

## Pitfalls

- **Assuming one NUMA node on a multi-socket Arm server** — SLIT is populated by firmware; if it is missing, the kernel treats the machine as flat and every "optimization" averages two very different latencies.
- **Binding memory but not CPUs** (or the reverse) — half the benefit disappears and the benchmark becomes noise.
- **Treating L3 as one uniform cache** — slice placement is address-based; two threads sharing data can be one mesh hop or several apart.
- **Ignoring CXL distance** — memory tiering needs a policy; the hardware will not migrate hot pages for you by default.
- **Expecting x86-style uncore counters** — Arm uses PMUv3 plus CMN-specific PMU events; the names and availability differ per SoC.

## Related

- [[arm_pipeline]] — core microarchitecture behind the cluster
- [[arm_memory_model]] — CHI, PoC/PoU, DMA coherence rules
- [[arm_virtualization]] — SMMU and GIC virtualization on the same mesh
- [[riscv_servers]] — the RISC-V counterpart: AIA, IOMMU, RVA23

## Sources

- Arm Neoverse CMN-700 Technical Reference Manual (102308): <https://developer.arm.com/documentation/102308/latest/>
- Arm Neoverse V2 Core Technical Reference Manual (102375): <https://developer.arm.com/documentation/102375/latest/>
- Arm Neoverse N2 Core Technical Reference Manual (102099): <https://developer.arm.com/documentation/102099/latest/>
- Arm Generic Interrupt Controller architecture specification, GICv3/v4 (IHI 0069): <https://developer.arm.com/documentation/ihi0069/latest/>
- Arm SMMUv3 architecture specification (IHI 0070): <https://developer.arm.com/documentation/ihi0070/latest/>
- ACPI specification, SRAT/SLIT/PPTT/HEST tables: <https://uefi.org/specifications>
