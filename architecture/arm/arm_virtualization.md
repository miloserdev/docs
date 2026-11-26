---
aliases:
- ARM virtualization
- AArch64 EL2
- KVM arm64
- stage-2 translation
- vGIC
tags:
  - architecture
  - arm
  - aarch64
  - virtualization
  - kvm
  - hypervisor
  - cheatsheet
---

# ARM virtualization: EL2, stage-2 tables and the virtual GIC
> the hardware was built for hypervisors — a fourth exception level, a second translation stage and an interrupt controller that can inject

## 1. Exception levels

AArch64 has four exception levels, and virtualization is the reason EL2 exists:

| Level | Typical owner | Role |
|---|---|---|
| EL0 | applications, guest user space | unprivileged |
| EL1 | OS kernel, guest kernel | privileged kernel |
| EL2 | hypervisor (KVM, Xen, pKVM) | owns stage-2 translation, physical interrupts, timers |
| EL3 | secure monitor (TF-A, firmware) | world switch, PSCI services in a secure partition |

A guest kernel believes it runs at EL1; the hypervisor runs at EL2 and **traps** anything the guest is not allowed to do directly. The main control knobs live in `HCR_EL2`:

| Bit | Effect |
|---|---|
| `IMO` / `FMO` / `AMO` | route physical IRQ / FIQ / SError to EL2 instead of EL1 (the hypervisor then injects them) |
| `TGE` | trap general exceptions — used when the host kernel itself runs at EL2 |
| `E2H` | enable VHE (see §7) |
| `RW` | the guest runs in AArch64, not AArch32 |
| `HCD` | traps `DC`/`IC` cache maintenance and `TLBI` from the guest |
| `TSC` / `TID*` | trap SMC and system-register accesses |
| `NV` / `NV2` | nested virtualization support (see §8) |

## 2. Two stages of translation

Arm has two independent translation stages, and both are ordinary table walks:

```
guest VA ──stage 1──▶ IPA ──stage 2──▶ PA
           TTBR0/1_EL1      VTTBR_EL2
           TCR_EL1          VTCR_EL2
           (owned by guest) (owned by hypervisor)
```

- **Stage 1** is what the guest kernel manages: `TTBR0_EL1`/`TTBR1_EL1` plus `TCR_EL1`. The guest can change it at will — it only ever produces **intermediate physical addresses (IPA)**.
- **Stage 2** is invisible to the guest: `VTTBR_EL2` points at the stage-2 tables (with the VMID in the low bits) and `VTCR_EL2` sets `T0SZ`, `SL0` (walk start level), granule `TG0`, `PS`, and the shareability/cacheability attributes for the walk itself.
- Combined TLB entries are tagged by **VMID** (stage 2) and **ASID** (stage 1), so switching VMs does not require a flush.

A stage-2 fault is reported to EL2 (`ESR_EL2`), not EL1 — that is the entire mechanism behind memory ballooning, dirty logging, MMIO emulation and device assignment.

## 3. Trapping and emulating device access

Stage 2 maps the guest's device IPAs as **faulting**, so every access lands in the hypervisor. `ESR_EL2.ISS` for a data abort carries a full syndrome when the access was simple enough:

| Field | Meaning |
|---|---|
| `ISV` | syndrome valid — the hardware decoded the access |
| `SAS` | access size (byte, halfword, word, doubleword) |
| `SRT` | which guest register holds the data |
| `SF` | 32- or 64-bit register |
| `WnR` | write or read |
| `S1PTW` | fault came from a stage-1 walk (guest page table in emulated memory) |

With `ISV=1` the hypervisor can complete the access in software: read `SAS` bytes, write the result into guest register `SRT`, advance the guest PC by 4. This is how MMIO to an emulated UART or virtio-pci device works without any code in the guest. If `ISV=0` (e.g. a load-pair, or an instruction fetch), the hypervisor must decode the instruction itself.

## 4. The virtual GIC

The GIC architecture is virtualizable by design. GICv3 adds a set of **ICH_*_EL2** system registers — the hypervisor's private view of the interrupt controller:

| Register | Role |
|---|---|
| `ICH_HCR_EL2` | enable, maintenance-interrupt enables, `EOICount` |
| `ICH_VMCR_EL2` | the guest's view of `ICC_*` state (priority mask, group enables, `EOImode`) |
| `ICH_LR<n>_EL2` | 16 **list registers**: pending virtual interrupts, each with vINTID, target vCPU, priority, state |
| `ICH_AP0R/AP1R_EL2` | active priorities for group 0/1 |
| `ICH_MISR_EL2` / `ICH_EISR_EL2` | why a maintenance interrupt fired / which LR is empty |

The flow for an emulated device interrupt:

1. The physical IRQ is taken at EL2 (routed by `HCR_EL2.IMO`), the host driver (VFIO, virtio) handles it.
2. KVM writes an `ICH_LR_EL2` entry describing the virtual INTID, priority and target vCPU, then sets `HCR_EL2.VI` (virtual IRQ) if the vCPU is running.
3. When all LRs are full, hardware raises the **maintenance interrupt**; the hypervisor refills LRs and records the state in memory (the "LR to memory" model — `ICH_VTR_EL2` tells how many LRs, minimum 4, typically 16).

**GICv4** goes further: **VLPIs** (virtual LPIs) are injected *directly by the hardware* using the ITS and a VPE table, with a doorbell — no maintenance interrupt, no trap for level-triggered message interrupts. This is what makes passthrough networking with many queues practical.

The **ITS** translates a device's `(DeviceID, EventID)` MSI write into an LPI; for a VM, the ITS tables are owned by the hypervisor and the guest gets a virtual ITS (`KVM_DEV_TYPE_ARM_VGIC_ITS`), so MSI-X programming inside the guest never touches real hardware.

## 5. Time and counters

Time is virtualized with offsets, not traps:

- `CNTVOFF_EL2` is added to the physical counter to produce the **virtual counter** `CNTVCT_EL0`; each vCPU gets its own offset.
- `CNTHCTL_EL2` controls whether the guest may read the physical counter (`EL1PCTEN`) and use the physical timer (`EL1PCEN`); with the bits clear, guest accesses trap and the hypervisor fixes them up.
- The virtual timer (`CNTV_CVAL_EL0`, `CNTV_TVAL_EL0`) generates its interrupt into the guest through the vGIC like any other interrupt.
- KVM reads `CNTVCT_EL0` and uses `KVM_REG_ARM_TIMER_CNT` (via `KVM_SET_ONE_REG`) to set the guest's view at vCPU creation — this is how guest time survives pause/resume and live migration.

## 6. I/O: SMMUv3 and passthrough

A device doing DMA uses addresses the *guest* programmed — an IPA again. The **SMMUv3** performs the same two stages in hardware for DMA:

- The **stream table** is indexed by `StreamID` (from the PCIe Requester ID or the SoC's own encoding); each **STE** points to a context descriptor (stage-1 `TTBR`/`TCR`) and/or a stage-2 table (`S2TTB`).
- For a passthrough device the guest owns stage 1 and the hypervisor owns stage 2, exactly like the CPU. **SubstreamID** (PCIe PASID) adds per-process granularity inside one device.
- Translation faults are reported as events to an **event queue** that the hypervisor drains; this is how a malicious or buggy VM is stopped from DMA-ing over host memory.

Practical consequences:

- **VFIO** + VFIO-IOMMU is the path for passthrough on arm64; the SMMU enforces isolation, so `vfio-pci` does not need to trust the guest driver.
- **SR-IOV** virtual functions each have their own StreamID, so each VF can be put in its own VM.
- Without an SMMU, passthrough is unsafe — the hypervisor can only offer emulated or virtio devices.

## 7. VHE and world-switch cost

Classic KVM/arm64 ran the host kernel at EL1 and switched to EL2 for every guest entry/exit. **VHE** (Virtualization Host Extensions, Armv8.1) removes that: with `HCR_EL2.E2H=1` the host kernel runs *at EL2* using a combined "EL2&0" translation regime, so a guest entry is just `eret` to EL1, and many host sysreg accesses are not trapped.

The trade-off: host code now executes with EL2 privileges, and the few things reserved for a hypervisor must be carefully separated (`TGE` traps general exceptions from EL0/EL1 so that host EL1 semantics still hold). KVM detects VHE via the `HWCAP_CPUID`/ID registers and uses it when available.

## 8. Nested virtualization and confidential guests

- **FEAT_NV** (Armv8.4) lets a guest hypervisor run at EL1: accesses to EL2 registers and its own stage-2 control are trapped and emulated by the host hypervisor. **FEAT_NV2** makes this cheap by storing the virtualized EL2 state in memory pointed to by `VNCR_EL2`, so the hardware reads/writes it directly instead of trapping each field.
- **pKVM** (protected KVM, used by Android) runs the hypervisor in a separate, minimal EL2 component that owns stage-2 and SMMU state; the host kernel loses the ability to read guest memory, so a compromised host cannot attack the guest.
- **Arm CCA / RME** introduces a fourth world: **Realm**. The **RMM** runs at R-EL2 and owns the **Granule Protection Table**, which enforces at hardware granularity that memory pages belong to exactly one world (Root, Realm, Secure, Non-secure). This is the arm64 answer to confidential VMs — the hypervisor itself is outside the guest's trust boundary.

## 9. KVM/arm64 in practice

```bash
ls -l /dev/kvm                         # present = the kernel has KVM and EL2 is available
dmesg | grep -i -e kvm -e hyp          # "KVM: ... HYP mode" banners, VHE/NV support
cat /sys/module/kvm/parameters/* 2>/dev/null
```

The userspace ABI is deliberately small: every vCPU register is a `KVM_REG_ARM64_*` 64-bit id read/written with `KVM_GET_ONE_REG`/`KVM_SET_ONE_REG`; the vGIC and ITS are `KVM_DEV_TYPE_ARM_VGIC_V3`/`KVM_DEV_TYPE_ARM_VGIC_ITS` devices with attribute groups; PSCI is called by the guest through `HVC` or `SMC` (the conduit is declared in the DTB/ACPI, and `KVM_ARM_VCPU_INIT` selects the feature set).

```c
/* the smallest meaningful KVM probe */
int kvm = open("/dev/kvm", O_RDWR | O_CLOEXEC);
int api = ioctl(kvm, KVM_GET_API_VERSION, 0);   /* 12 on every current kernel */
int vm  = ioctl(kvm, KVM_CREATE_VM, 0);         /* VMID assigned by the kernel */
```

An arm64 VM cannot boot without a description of the platform: QEMU/`virt` provides a DTB, and the guest's first PSCI call (`PSCI_VERSION`) tells it whether the conduit is `hvc` or `smc`. There is no PC-style emulation of a fixed chipset — the contract is DTB + PSCI + GICv3/vGIC + SMMU.

## Pitfalls

- **Forgetting the `dsb`/`isb` around stage-2 and TLB maintenance** — the same rules as stage 1 apply, and a missing `tlbi vmalls12e1is` after unmapping a page is a use-after-free the guest can trigger.
- **Emulating MMIO without checking `ISV`** — when it is 0 the access was not decoded; guessing `SAS`/`SRT` corrupts guest state instead of emulating it.
- **Assuming LRs are free** — 16 list registers is a hard limit; a guest with many level-triggered devices needs the maintenance-interrupt refill path (or GICv4 VLPIs).
- **Passthrough without an SMMU** — a guest driver bug becomes a host memory corruption; check that the device is behind an SMMU and that `vfio-iommu` bound it.
- **Using the physical counter inside a guest** — it ignores `CNTVOFF_EL2` and breaks after migration; use `CNTVCT_EL0`.
- **Mixing up the two `VTCR`/`VTTBR` pairs** — `VTTBR_EL2`/`VTCR_EL2` are for the guest's stage 2; the guest's stage 1 is `TTBR0_EL1`/`TCR_EL1`, owned by the guest.

## Related

- [[arm_memory_model]] — translation tables, TLB maintenance and the barrier rules stage 2 reuses
- [[arm_servers]] — SMMU, ITS and the I/O path on real Neoverse systems
- [[arm_pipeline]] — traps, exceptions and why a world switch is expensive
- [[riscv_virtualization]] — the RISC-V H extension: `hgatp`, `HFENCE`, AIA and IOMMU
- [[kernel_modules]] — driver-side view of DMA and IOMMU APIs

## Sources

- Arm Architecture Reference Manual for A-profile architecture (DDI 0487), chapters D1 (exception model) and D8 (translation): <https://developer.arm.com/documentation/ddi0487/latest/>
- Learn the architecture — AArch64 virtualization (102142): <https://developer.arm.com/documentation/102142/latest/>
- Arm Generic Interrupt Controller architecture specification, GICv3/v4 (IHI 0069): <https://developer.arm.com/documentation/ihi0069/latest/>
- Arm System Memory Management Unit v3 architecture specification (IHI 0070): <https://developer.arm.com/documentation/ihi0070/latest/>
- Learn the architecture — Realm Management Extension guide (DEN0126): <https://support.arm.com/documentation/den0126/latest/>
- Linux KVM/arm64 documentation: <https://docs.kernel.org/virt/kvm/arm/index.html>
