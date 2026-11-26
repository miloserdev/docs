---
aliases:
- RISC-V virtualization
- RISC-V H extension
- hgatp
- HFENCE
- KVM RISC-V
tags:
  - architecture
  - riscv
  - virtualization
  - kvm
  - hypervisor
  - cheatsheet
---

# RISC-V virtualization: the H extension, two stages and AIA
> no separate exception level — a hypervisor is HS-mode software, and the ISA grows two translation stages and a second set of interrupt files

## 1. Privilege levels with H

The base privilege model is M/S/U. The **H extension** adds two more levels and a second translation stage, without adding a new "EL2":

| Mode | Who runs there | Role |
|---|---|---|
| M | firmware (OpenSBI) | machine mode, owns PMP and the platform |
| HS | hypervisor (KVM, Xen) | hypervisor mode: `hgatp`, `hstatus`, `hideleg`, `hvip` |
| U | host user space | unprivileged |
| VS | guest kernel | virtual supervisor — a guest's S-mode |
| VU | guest user space | virtual user — a guest's U-mode |

The guest kernel runs in **VS-mode** and sees the usual `satp`, `stvec`, `sip`/`sie`; the hypervisor runs in **HS-mode** and owns everything that could escape the VM. RVA23S64 makes the **`Sha`** ("augmented hypervisor") bundle mandatory, which among other things requires `vsatp` and `hgatp` to support the same translation modes as `satp`.

## 2. Two stages of translation

```
guest VA ──VS-stage──▶ GPA ──G-stage──▶ SPA
           vsatp              hgatp
           (owned by guest)   (owned by hypervisor)
```

- **VS-stage** is the guest's own page table, rooted at `vsatp` (same Sv39/Sv48/Sv57 formats as `satp`). While the guest runs (`V=1`), its `satp` accesses *are* `vsatp` accesses. Its output is a **guest physical address (GPA)**, not real memory.
- **G-stage** is rooted at `hgatp` and maps GPA → supervisor physical address. Its modes are the "x4" variants: **Sv39x4, Sv48x4, Sv57x4** — the incoming address is two bits wider, so the **root page table is 16 KiB and must be 16 KiB aligned** (non-root tables stay 4 KiB).
- `hgatp` also carries the **VMID** (up to 14 bits), and `vsatp` carries the guest's ASID; switching VMs does not need a flush when VMIDs are managed.
- A fault in either stage is reported to HS-mode: `htval` holds the faulting GPA **shifted right by 2 bits**, and `stval` holds the faulting guest VA.

The guest can change `vsatp` freely; it can never name a real physical address. That is the whole isolation mechanism — and the reason a guest-page fault is the hypervisor's main emulation hook.

## 3. Traps, delegation and emulation

- `hedeleg`/`hideleg` decide which traps and interrupts cross into VS-mode directly. In `hideleg`, bits **10, 6, 2** are the virtual external, timer and software interrupts (`VSEI`, `VSTI`, `VSSI`).
- `hstatus` describes the trap context: `GVA` (the faulting address in `stval` is a guest VA), `SPV`/`SPVP` (the trap came from VS/VU and its previous privilege), `HU`, and the trap bits `VTVM`/`VTW`/`VTSR` that make guest `satp` writes, `WFI` and `SRET` trap.
- `htinst` can carry a **transformed copy of the faulting instruction**, which saves the hypervisor from re-reading guest memory to decode an MMIO access.
- **`HLV`/`HLVX`/`HSV`** let HS-mode read and write guest memory *with the guest's own translation* — the primitive behind debugging, device emulation and page-table walks on behalf of the guest.
- Any attempt in VS/VU-mode to execute a hypervisor instruction (`HLV`, `HLVX`, `HSV`, `HFENCE`) or to access an implemented hypervisor CSR raises a **virtual-instruction exception** — the hook a nested hypervisor uses to emulate the H extension for its own guest.

MMIO emulation follows the same pattern as on ARM: the GPA is mapped as faulting, the trap gives the hypervisor the address, and if the access was a simple load/store it decodes it and writes the result back into the guest register. Complex accesses (e.g. misaligned, or those that cross a page) need instruction emulation.

## 4. Interrupts: hvip and the AIA

Without AIA, a hypervisor injects interrupts through CSRs:

| CSR | Role |
|---|---|
| `hvip` | pending VS-level interrupts (`VSSIP`, `VSTIP`, `VSEIP`, plus AIA-extended bits) |
| `hie` / `hip` | enable/pending for HS-level interrupts, including guest external interrupts |
| `hgeip` / `hgeie` | pending/enable for **guest external** interrupts (one bit per guest interrupt source) |
| `hcounteren` | which counters the guest may read |

The **AIA** changes the model fundamentally: each hart has an **IMSIC** (incoming MSI controller), a 4 KiB page per interrupt file (M, S, VS), with registers `eidelivery`, `eithreshold`, `eip0`–`eip63`, `eie0`–`eie63` and the claim/complete CSR `stopei` (`vstopei` for VS). A device MSI is a memory write to an IMSIC interrupt file; **guest interrupt files** deliver MSIs **directly to VS-mode**, with no hypervisor trap.

AIA also adds `hvictl`, `hviprio1`/`hviprio2` and the `vsiselect`/`vsireg` indirect CSRs; a guest can run its own interrupt controller, and the hypervisor only has to map and migrate the guest interrupt files when a vCPU moves. Wired interrupts go through the **APLIC**, which the hypervisor must emulate (or configure to forward as MSIs) for a virtual hart.

That is why AIA is the practical baseline for RISC-V servers: without guest interrupt files, every device interrupt in a VM costs an HS-mode exit.

## 5. Time

- `htimedelta` is added to the real `time` for the guest's view; it is the run-time offset that makes guest time survive pause/resume and migration.
- `hcounteren` controls guest access to `cycle`/`time`/`instret`.
- With **`Sstc`** (mandatory in RVA23S64) the guest programs `stimecmp`, and the hypervisor uses **`vstimecmp`** plus `henvcfg.STCE` to deliver timer interrupts without trapping to HS-mode.
- Without Sstc, the hypervisor has to emulate the timer: the guest's SBI timer call (`sbi_set_timer`) traps to HS-mode, and HS-mode reprograms the real timer.

## 6. I/O: the RISC-V IOMMU

The **RISC-V IOMMU specification is ratified**, and it mirrors the same two-stage model for DMA:

| Structure | Indexed by | Purpose |
|---|---|---|
| **DDT** (device directory table) | `DeviceID` | per-device context: first-stage tables, G-stage pointer, enable bits |
| **PDT** (process directory table) | `process_id` (PASID) | per-process first-stage tables inside one device |
| **MSI page table** | GPA of an MSI write | redirect a device MSI to a **guest interrupt file** of the target vCPU |

- The **first stage** translates IOVA → GPA using tables the guest OS owns; the **second stage** translates GPA → SPA using tables the hypervisor owns — exactly the CPU's VS/G split.
- Command, fault and page-request queues carry invalidation, faults and `ATS`/`PRI` page requests; the hypervisor drains them and can kill a misbehaving device.
- For passthrough, VFIO programs the DDT for the assigned device with the guest's stage-1 tables and the VM's G-stage; without an IOMMU, passthrough is unsafe.

## 7. Nested virtualization

A hypervisor cannot simply run another hypervisor in VS-mode: the H extension does not stack. The L0 hypervisor must **trap and emulate H-extension functionality** — CSR accesses, `HFENCE`, `HLV`/`HSV` — for the L1 hypervisor. The SBI **nested acceleration extension (NACC)** reduces that cost with a shared-memory interface where the L1 hypervisor batches H-extension CSR updates and `HFENCE` requests, and L0 emulates them on an explicit sync call.

## 8. KVM RISC-V in practice

KVM on RISC-V uses the **generic KVM ioctl ABI**: one vCPU is one hart, guest state is addressed by `KVM_REG_RISCV_*` register ids through `KVM_GET_ONE_REG`/`KVM_SET_ONE_REG`, and the guest enters on `sret` into VS-mode. The H extension must be present in hardware; the guest sees AIA only if the host exposes it.

```bash
ls -l /dev/kvm
grep -m1 isa /proc/cpuinfo          # the 'h' letter: the H extension is available
dmesg | grep -i -e kvm -e hypervisor
```

SBI is the other half of the contract: OpenSBI runs in M-mode and provides `sbi_hart_start()`, `sbi_remote_sfence_vma()`, `sbi_set_timer()` and the rest, so neither the kernel nor the hypervisor touches machine-mode CSRs directly.

## Pitfalls

- **Forgetting `HFENCE.VVMA` or `HFENCE.GVMA`** — the two stages have separate fences: `HFENCE.VVMA` invalidates VS-stage entries (per VMID), `HFENCE.GVMA` invalidates G-stage entries; changing G-stage mappings without `HFENCE.GVMA` leaves stale translations.
- **Confusing the fault address** — `stval` is a guest VA, `htval` is the GPA shifted right by two; mixing them up breaks emulation.
- **Assuming `hideleg` delegates everything** — only the bits you set cross into VS-mode; a missing `VSEI` bit turns every external interrupt into an HS-mode exit.
- **Emulating AIA poorly** — without IMSIC guest interrupt files, MSI-heavy workloads drown in traps; wire the IOMMU MSI page table to the guest files.
- **Assuming `hgatp` applies to the hypervisor itself** — HS-mode accesses use its own `satp`; `hgatp` is consulted only for VS/VU accesses (and `HLV`/`HSV`), which is why the hypervisor must reload `vsatp`/`hgatp` on every context switch.
- **Making `hgatp` root 4 KiB** — the x4 modes need a **16 KiB-aligned 16 KiB** root table; a 4 KiB root silently faults or corrupts.

## Related

- [[riscv_memory_model]] — `satp`, Sv39, `sfence.vma`, `Svinval` and `Svpbmt` that both stages reuse
- [[riscv_servers]] — IMSIC/APLIC and the IOMMU on a real multi-socket machine
- [[riscv_pipeline]] — traps, `Zicond` and why exits are expensive
- [[arm_virtualization]] — the ARM counterpart: EL2, `VTTBR_EL2`, vGIC and SMMUv3
- [[kernel_modules]] — driver-side view of DMA and IOMMU APIs

## Sources

- The RISC-V Instruction Set Manual, Volume II: Privileged Architecture, chapter "Hypervisor Extension": <https://github.com/riscv/riscv-isa-manual>
- RISC-V Advanced Interrupt Architecture (AIA), IMSIC/APLIC and VS-level interrupt files: <https://github.com/riscv/riscv-aia>
- RISC-V IOMMU Architecture Specification (ratified): <https://github.com/riscv-non-isa/riscv-iommu>
- RISC-V Supervisor Binary Interface (SBI) — HSM, RFENCE, TIME, CPPC, nested acceleration: <https://github.com/riscv-non-isa/riscv-sbi-doc>
- Linux KVM documentation: <https://docs.kernel.org/virt/kvm/index.html>
- Linux RISC-V documentation: <https://docs.kernel.org/arch/riscv/index.html>
