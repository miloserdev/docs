---
aliases:
- Arm AP bits
- UXN and PXN
- PSTATE.PAN
- Access Flag and DBM
tags:
  - architecture
  - arm
  - aarch64
  - memory
  - permissions
  - cheatsheet
---

# Arm permissions: AP, execute-never, PAN and the Access Flag
> the descriptor decides who may read, write and execute; PAN protects the kernel from its own user pointers, and AF/DBM let the OS track use and dirtiness

## 1. The permission model

Permissions live in the translation-table descriptor, alongside the memory attributes from [[memory_attributes]]. For a stage 1 translation the key fields are:

- **AP[2:1]** — read/write permission for EL0 and EL1/EL2/EL3;
- **UXN** — user (EL0) execute-never;
- **PXN** — privileged execute-never (called XN at EL3, and at EL2 when `HCR_EL2.E2H == 0`);
- **AF** — Access Flag, whether the region has been accessed;
- **DBM** (Armv8.1) — Dirty Bit Modifier for hardware-managed dirty state.

A permission failure becomes a **permission fault**. Which exception level handles it depends on whether the failing check belongs to stage 1 (OS) or stage 2 (hypervisor).

## 2. AP[2:1]: read and write

| AP[2:1] | Unprivileged (EL0) | Privileged (EL1/EL2/EL3) |
|---|---|---|
| `00` | no access | read/write |
| `01` | read/write | read/write |
| `10` | no access | read-only |
| `11` | read-only | read-only |

AP[2] is the read-only bit; AP[1] grants EL0 access. The table is deliberately counter-intuitive at first glance: `01` is the fully permissive encoding, `11` is read-only at both levels.

A write to a read-only mapping faults. A privileged access to a region with `AP[1] == 0` is still allowed at EL1 unless another control (such as stage 2 or PAN) blocks it.

## 3. Execute-never

UXN and PXN are separate because user code must be executable at EL0 but must not become executable at EL1 by accident:

| Field | Blocks execution at |
|---|---|
| UXN | EL0 |
| PXN | EL1/EL2/EL3 (XN at the levels where PXN is not used) |

Setting the bit makes the location non-executable. Writable pages are a common attack surface, so arm64 kernels enable `SCTLR_ELx.WXN`, which makes all writable addresses non-executable. A location with EL0 write permission is never executable at EL1.

Device memory should always be marked execute-never: Device stops speculative data accesses, but only XN stops speculative instruction fetches.

```mermaid
flowchart TD
  va["virtual address"] --> s1["stage 1: AP, UXN/PXN, PAN"]
  s1 --> s2["stage 2: S2AP and execute-never"]
  s2 --> ok["access allowed"]
  s1 --> f1["stage 1 permission fault -> EL1"]
  s2 --> f2["stage 2 permission fault -> EL2"]
```

If both stages would fault, the stage 1 fault is reported first.

## 4. PAN: privileged access never

Without a control, EL1 can read and write user memory directly. That is convenient for the kernel and dangerous when an attacker supplies a pointer: a bug in a syscall becomes an arbitrary kernel read/write.

`PSTATE.PAN` (Armv8.1) closes that hole. When PAN is set, loads and stores from EL1 (and from EL2 when `HCR_EL2.E2H == 1`) to unprivileged regions raise a permission fault.

The kernel still needs to copy user buffers, so AArch64 provides explicitly unprivileged accesses:

- `LDTR` — unprivileged load with translation;
- `STTR` — unprivileged store with translation.

These are checked against the EL0 permission model even when executed at EL1/EL2, and PAN does not block them. A `copy_from_user`-style helper either uses `LDTR`/`STTR` or temporarily clears PAN around a carefully bounded region.

```asm
/* AArch64 sketch: PAN on, unprivileged access, PAN off */
	msr	pan, #1
	ldtr	w0, [x1]		// checked as EL0, not blocked by PAN
	sttr	w0, [x1]
	msr	pan, #0
	isb
```

Keep the PAN-off window as small as possible and never place a faulting or blocking operation inside it. The kernel's `uaccess` helpers exist to get this sequence right.

## 5. Hierarchical permission controls

Higher-level table descriptors can override lower-level entries:

- **APTable** — restricts access for everything below the table;
- **UXNTable** — makes all user mappings below the table execute-never;
- **PXNTable** — makes all privileged mappings below the table execute-never.

A set bit in the higher-level descriptor overrides the lower-level permission; a clear bit leaves the lower-level entry unchanged. Armv8.1 added controls in `TCR_ELx` that disable these fields, freeing the bits for other uses.

## 6. The Access Flag

`AF` records whether a region has been accessed:

- `AF = 0` — not accessed;
- `AF = 1` — accessed.

An OS can create tables with `AF = 0` and use the flag to find pages that have not been touched, making them candidates for reclaim. There are two ways AF gets set:

- **Software update** — the access raises a synchronous Access Flag fault; the handler sets `AF` and returns.
- **Hardware update** — the processor sets `AF` automatically; this was added in Armv8.1 and must be enabled by the OS.

A bare-metal image that never reclaims memory can pre-set `AF = 1` in every entry and avoid the fault path entirely.

## 7. Dirty state and DBM

Armv8.1 adds hardware management of dirty state. The OS creates an entry as read-only with the **DBM** (Dirty Bit Modifier) bit set. On the first write, the hardware changes the access permission to read-write.

When DBM is set, the AP bits change meaning: AP[2] (and S2AP[1] at stage 2) record dirty state instead of read-only permission, and therefore do not cause access faults. The OS reads the bit later to decide whether the page must be written back before reclaim.

Without DBM, the same effect is achieved in software: mark the page read-only, take a permission fault on the first write, and have the handler mark it writable. Copy-on-write uses that software path because it needs to intervene on the first write.

## 8. Stage 1 + stage 2 permissions

Stage 2 has its own access-permission bits (S2AP) and execute-never controls. The effective permission is the **most restrictive combination** of both stages:

- either stage read-only → read-only;
- either stage no-access → fault;
- either stage execute-never → not executable.

The stage that detects the fault determines the handler: stage 1 faults go to the OS at EL1, stage 2 faults go to the hypervisor at EL2. When both would fault, stage 1 takes precedence.

## 9. Auditing a mapping

1. Which EL0/EL1 read-write combination does AP encode?
2. Are UXN and PXN set for data pages, stacks and Device memory?
3. Is PAN set while the kernel handles user pointers, with `LDTR`/`STTR` or a bounded `uaccess` window for the copies?
4. Is AF initialised as the OS expects, and is hardware AF update enabled if used?
5. If dirty tracking is used, is DBM set and the AP bits interpreted accordingly?
6. Do stage 1 and stage 2 combine to the intended permission, and which stage owns the fault?

## 10. Pitfalls

- Reading the AP table backwards and marking a page `00` when full EL0 access was intended.
- Relying on UXN alone to stop kernel execution; PXN is a separate bit.
- Marking Device memory executable because it is "just memory".
- Clearing PAN around a whole syscall instead of the copy window.
- Using ordinary `LDR`/`STR` for user pointers while PAN is set.
- Forgetting that a page with AF cleared will fault until the handler sets it.
- Treating AP[2] as read-only when DBM is enabled; it then records dirty state.
- Assuming stage 2 permissions can widen stage 1 permissions; they only combine restrictively.

## Sources

- Arm, *Armv8-A memory model guide* (ARM062-948681440-3279, 2019), §3.1 (hierarchical attributes), §10 (AP, PAN, LDTR/STTR, UXN/PXN), §11 (Access Flag and dirty state), §14 (stage 1 + stage 2, fault precedence).
- Arm Architecture Reference Manual for A-profile architecture (DDI 0487), chapter D8 (translation) and the system-register descriptions for `MAIR_EL1`, `TCR_EL1`, `SCTLR_EL1`: <https://developer.arm.com/documentation/ddi0487/latest/>
- The AP table above follows the guide's §10 table; the stage 2 S2AP encoding is the analogous two-bit field in the stage 2 descriptor.

## Related

- [[memory_attributes]] — Normal/Device types, MAIR, cacheability and shareability
- [[arm_memory_model]] — ordering, barriers and the translation pipeline
- [[arm_virtualization]] — stage 2, EL2 and the hypervisor's view of the same checks
- [[kernel_synchronization]] — why user-copy and fault paths must not be reordered casually
