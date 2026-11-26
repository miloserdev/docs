---
aliases:
- RISC-V servers
- RVA23 server
- IMSIC
- RISC-V NUMA
- RISC-V IOMMU
tags:
  - architecture
  - riscv
  - server
  - numa
  - interrupt
  - interconnect
  - cheatsheet
---

# RISC-V servers: RVA23, AIA, IOMMU and NUMA
> the ISA leaves the machine structure open — the profile and the platform specs are what make a server bootable

## 1. What a server SoC is made of

```
   hart  hart  hart  hart        ← cluster with shared L2/L3
      \   |   |   /
     coherent fabric (vendor)    ← CHI-like or custom, no ISA-mandated topology
      /    |    \    \
   DDR/HBM  PCIe  CXL  IMSIC/IOMMU ← memory, I/O, interrupts, translation
```

RISC-V standardises the **hart** (hardware thread) and the supervisor interface, not the mesh. Each vendor ships its own coherent fabric, memory controller and power management; what a portable OS can rely on is the **RVA23S64 profile**, the **SBI** firmware interface, and platform tables (ACPI or device tree).

## 2. Server-class cores and the profile

| Core | Class | Notes |
|---|---|---|
| SiFive U74 (FU740) | in-order, dual-issue, 8 stages | the embedded/developer-board generation |
| Ventana Veyron V2 | out-of-order, 15-wide, 3.6 GHz, 4 nm | 32 cores per cluster, up to 192 cores per socket |

The important shift is the profile: **RVA23** makes vector (`V`) mandatory for user space and makes `Sha` (augmented hypervisor) and `Sstc` mandatory for supervisor mode. That is what lets a distro ship one binary for every 2024+ server: vector code, hypervisor guests and a direct timer no longer need runtime vetting.

RVA23S64 minimum for a server kernel:

- `Sv39` (39-bit VA) — **not** Sv48/Sv57; those are optional expansion options;
- `Svade` (A/D bits updated by fault), `Svpbmt` (page-based memory types), `Svinval`, `Svnapot` (64 KiB NAPOT);
- `Sstc` (per-hart `stimecmp`), `Sscofpmf` (PMU overflow), `Ssnpm` (pointer masking), `Ssu64xl`;
- `Sha` — the `Sh*` virtual-supervisor refinements, including `vsatp`/`hgatp` supporting every `satp` mode.

Everything else — cache sizes, mesh topology, NUMA layout — is platform data.

## 3. Firmware: M-mode, SBI and the boot contract

Server firmware (OpenSBI or a vendor implementation) runs in **M-mode** and exposes the **SBI** to the OS in S-mode. The extensions that matter on a server:

| SBI extension | Used for |
|---|---|
| TIME | one physical timer, multiplexed before `Sstc`; `sbi_set_timer()` |
| IPI | sending inter-processor interrupts by hart mask |
| RFENCE | remote `fence.i` / `sfence.vma`, e.g. `sbi_remote_sfence_vma()` |
| HSM | hart start/stop/suspend, CPU hotplug: `sbi_hart_start(hartid, start_addr, opaque)` |
| CPPC | ACPI collaborative processor performance control (frequency/perf hints) |
| system reset / suspend | power management |

`Sstc` removes the timer trap from this list; without it every timer rearm is an M-mode call. HSM's `sbi_hart_start()` starts a hart **with `satp=0`, `sstatus.SIE=0`, `a0=hartid`, `a1=opaque`** — the contract a secondary-CPU bring-up path is written against.

## 4. Interrupts at scale: from PLIC to AIA

The old **PLIC** is a non-ISA platform IP: one wired interrupt controller per SoC, no MSI, no guest support. The ratified **AIA** replaces it with two pieces:

| Block | Role |
|---|---|
| **IMSIC** | per-hart incoming MSI controller: one **4 KiB page per interrupt file** (M, S, VS), registers `eidelivery`, `eithreshold`, `eip0`–`eip63`, `eie0`–`eie63`, claim/complete via `mtopei`/`stopei`/`vstopei` |
| **APLIC** | wired-interrupt controller; can forward wired lines as MSIs into an IMSIC |

A device MSI is just a memory write to an IMSIC file, so no shared bus arbitration is involved. For VMs the hypervisor maps a **guest interrupt file** per vCPU and the hardware delivers directly to VS-mode; on vCPU migration it remaps the file. Memo: MSI-X affinity is IRQ affinity — the write target and the processing hart are the same decision.

Which hart gets which interrupt is therefore a **software routing table**, not a controller-wide config; with hundreds of harts this is the only model that scales.

## 5. I/O: IOMMU, SR-IOV and passthrough

The **RISC-V IOMMU** specification is ratified and Linux supports it through the usual IOMMU/VFIO layers:

- **DDT** indexed by `DeviceID` gives each device its context: first-stage tables (guest-owned) and a G-stage pointer (hypervisor-owned);
- **PDT** indexed by `process_id` (PASID) adds per-process address spaces inside one device;
- **MSI page table** redirects a device MSI write to the correct guest interrupt file;
- command, fault and page-request queues carry invalidations, faults, `ATS` and `PRI` transactions.

Consequences for a server:

- **SR-IOV**: each VF has its own `DeviceID`, so each VF can live in a different VM and be isolated by the IOMMU.
- **Passthrough**: VFIO programs the DDT with the guest's stage-1 tables and the VM's G-stage; without an IOMMU, a guest driver bug becomes host memory corruption.
- ACPI describes the IOMMU with the **RIMT** table (RISC-V IOMMU table); device tree platforms use the `riscv,iommu` compatible string.

## 6. NUMA and memory

Firmware describes locality either with ACPI (**SRAT** CPU/memory/device affinity, **SLIT** distance matrix) or, on DT platforms, with the `numa-node-id` property on CPU and memory nodes. Linux then exposes the usual interfaces:

```bash
lscpu                                # sockets, clusters, harts, caches
numactl -H                           # nodes, sizes, distances
cat /sys/devices/system/node/node0/distance
numastat -p $$                       # per-process local/remote counters
grep -E 'hart|isa|mmu|uarch' /proc/cpuinfo   # per-hart identity and the common ISA
```

Hardware details that shape the numbers:

- **Interleaving** across memory channels is chosen by firmware; "local" is still spread over channels.
- **`Svpbmt`** lets firmware/OS map non-cacheable or I/O memory in a PTE — the mechanism for device BARs and for memory tiers that must not be cached normally.
- **Huge pages**: Sv39 already provides 2 MiB and 1 GiB leaf mappings; `Svnapot` adds 64 KiB contiguous translations, and Linux THP/hugetlbfs work as on any other architecture.
- A **CXL type-3** memory device appears as another memory target behind the fabric; it is described like any other NUMA node (larger SLIT distance), and tiering is a software policy, not an automatic hardware behaviour.

## 7. Performance and RAS

- **Counters**: `Zicntr` (cycle/time/instret), `Zihpm` programmable events, `Sscofpmf` overflow interrupts and privilege filtering; Linux maps them to `perf`.
- **Frequency**: the SBI **CPPC** extension reads/writes ACPI CPPC registers, including those shared with a BMC — the RISC-V equivalent of x86 HWP/P-state mailboxes.
- **Heterogeneous harts**: `/proc/cpuinfo` prints the **intersection** ISA on the `isa` line and each hart's own list on `hart isa`; `riscv_hwprobe()` is the userspace API. A "big.LITTLE" RISC-V SoC is possible and must be pinned like any asymmetric machine.
- **RAS**: the ISA does not define error records; servers rely on platform firmware (ACPI APEI/GHES where provided) and on firmware-first handling. Treat it as platform-specific and verify with the vendor on real hardware.

## 8. Tuning checklist

1. `lscpu` + `numactl -H` before changing anything — the topology comes from firmware, not from the ISA.
2. Pin threads and buffers to the same node; verify with `numastat`.
3. Keep MSI affinity and the DMA buffer's node consistent (IMSIC target = processing hart).
4. Check whether the platform has AIA; if it is a PLIC system, keep interrupt lines in mind as a shared resource.
5. Check `sstc` in `/proc/cpuinfo`; if absent, timer frequency changes cost M-mode calls.
6. Use `perf stat -e cycles,instructions,cache-misses` and `perf c2c` for cross-fabric traffic, as on any NUMA machine.
7. On a heterogeneous SoC, pin to the harts that have the extensions and the performance you planned for.

## Pitfalls

- **Assuming PLIC** — the interrupt model of the older boards is nothing like AIA; do not write one driver for both without an abstraction.
- **Assuming hardware A/D updates** — RVA23 mandates `Svade`; the kernel must handle A/D faults.
- **Assuming 48-bit VA** — RVA23's mandatory mode is Sv39; `Sv48`/`Sv57` are options.
- **Assuming `V` is optional** — it is mandatory in RVA23U64 but not on older profiles; probe at runtime for portable binaries.
- **Assuming one ISA across the socket** — use `hart isa`/`riscv_hwprobe()`, and expect heterogeneous harts on some SoCs.
- **Assuming coherent DMA** — check the platform; without an IOMMU or coherent fabric, cache-block maintenance (`cbo.clean`/`cbo.inval`) is required.
- **Treating CXL memory as ordinary RAM** — it is a remote NUMA node with link-limited latency and bandwidth; give it a policy or keep it away from latency-sensitive threads.

## Related

- [[riscv_pipeline]] — core microarchitecture, profiles and `riscv_hwprobe`
- [[riscv_memory_model]] — PMA/PMP, `Svpbmt`, CMO and translation
- [[riscv_virtualization]] — H extension, `hgatp` and guest interrupt files
- [[arm_servers]] — the ARM counterpart: Neoverse, CMN-700, SRAT/SLIT and SMMU
- [[kernel_modules]] — driver-side DMA and IOMMU APIs

## Sources

- The RISC-V Instruction Set Manual — privileged architecture and RVA23S64 profile: <https://github.com/riscv/riscv-isa-manual>
- RISC-V Supervisor Binary Interface (SBI) — TIME, IPI, RFENCE, HSM, CPPC: <https://github.com/riscv-non-isa/riscv-sbi-doc>
- RISC-V Advanced Interrupt Architecture (AIA) — IMSIC, APLIC, VS-level interrupt files: <https://github.com/riscv/riscv-aia>
- RISC-V IOMMU Architecture Specification (ratified) — DDT, PDT, MSI page tables: <https://github.com/riscv-non-isa/riscv-iommu>
- Linux RISC-V documentation (ACPI, hwprobe, boot): <https://docs.kernel.org/arch/riscv/index.html>
- Ventana Veyron V2 announcement (15-wide OOO, up to 192 cores): <https://www.prnewswire.com/news-releases/ventana-introduces-veyron-v2--worlds-highest-performance-data-center-class-risc-v-processor-and-platform-301980591.html>
- SiFive Essential U series (U74: 8-stage, dual-issue in-order): <https://www.sifive.com/cores/essential-u-series>
