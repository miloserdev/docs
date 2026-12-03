---
aliases:
- Arm memory types
- MAIR_ELx
- Device memory Arm
- Normal memory attributes
tags:
  - architecture
  - arm
  - aarch64
  - memory
  - cache
  - cheatsheet
---

# Arm memory attributes: Normal, Device and MAIR
> every translated address has a type and a set of cache/share attributes; the descriptor chooses an index, MAIR_ELx supplies the eight bits

## 1. Three separate questions

For every address, AArch64 answers three independent questions:

1. **Memory type** — Normal or Device, and for Device which sub-type.
2. **Cacheability and shareability** — can the location be cached, and which agents must see a coherent copy?
3. **Permissions** — read/write/execute at EL0 and EL1, covered in [[permissions_and_af]].

The memory type describes the *allowed* behaviour, not a promise that the processor will use every freedom. A Normal region permits merging, speculation and re-ordering; a Device region forbids speculative data accesses and requires the program's access count to be honoured.

## 2. Normal memory

Normal covers anything that behaves like memory: RAM, Flash, ROM and code. Reads have no side effects, so the processor may:

- **merge** multiple accesses to the same or adjacent locations;
- **speculate** reads ahead of the program;
- **re-order** accesses to different locations (accesses to the same bytes must still be ordered).

Code must be placed in Normal memory. The cacheability and shareability attributes then decide whether the data can sit in a cache and which coherency domain must observe it.

## 3. Device memory

Device describes peripherals and memory-mapped I/O. A read can advance a FIFO or clear a status bit, so the number of accesses matters. Device memory:

- is **never cacheable**;
- forbids **speculative data accesses** — only architecturally executed accesses reach the device;
- must be marked **non-executable** as well, because Device alone blocks speculative data, not speculative instruction fetches.

There are four sub-types, from most permissive to most restrictive:

| Sub-type | Gathering | Re-ordering | Early write ack |
|---|---|---|---|
| `Device_GRE` | allowed | allowed | allowed |
| `Device_nGRE` | not allowed | allowed | allowed |
| `Device_nGnRE` | not allowed | not allowed | allowed |
| `Device_nGnRnE` | not allowed | not allowed | not allowed |

A more restrictive behaviour is always allowed, so an implementation may treat `Device_GRE` as `Device_nGnRnE`; the reverse is not allowed. Armv6/Armv7 `Strongly Ordered` maps to `Device_nGnRnE` in Armv8.

Normal Non-cacheable is **not** the same as Device: Normal Non-cacheable still permits speculative data accesses, Device does not.

## 4. MAIR_ELx: the attribute table

A translation-table descriptor has a small `AttrIndx` field (three bits in the common 4 KiB/16 KiB/64 KiB formats) that selects one of eight 8-bit entries in `MAIR_EL1` (and `MAIR_EL2` at EL2). The eight bits encode the memory type, cacheability and, for Normal memory, the shareability domain.

```mermaid
flowchart LR
  desc["translation descriptor"] --> idx["AttrIndx (3 bits)"]
  idx --> mair["MAIR_ELx entry (8 bits)"]
  mair --> type["Normal / Device subtype"]
  mair --> cache["cacheability + shareability"]
  type --> combine["stage 1 + stage 2: most restrictive"]
  cache --> combine
```

Common example encodings (the exact set is software-defined):

| MAIR entry | Meaning |
|---|---|
| `0b00000000` | Device `nGnRnE` |
| `0b01000100` | Normal, Non-cacheable |
| `0b11111111` | Normal, Inner/Outer Write-Back Cacheable |

The descriptor only carries the index; changing an entry in `MAIR_EL1` changes the attributes of every region that uses that index. Treat MAIR as a small ABI: document which index means what, and keep the page-table builder and the MAIR setup in sync.

```asm
/* AArch64 sketch: compose three entries and install them.
 * The value depends on the indices chosen by the page-table format. */
	mov	x0, #0x44
	orr	x0, x0, #0xff00
	orr	x0, x0, #0x00ff0000
	msr	mair_el1, x0
	isb
```

## 5. Shareability and cacheability

For Normal memory, the attributes also say:

- **Shareability** — `Non-shareable`, `Inner Shareable`, `Outer Shareable`, or `Inner and Outer Shareable`. A shared location must be visible to the agents in that domain; caches outside the domain may need maintenance.
- **Cacheability** — Write-Back (WB), Write-Through (WT), Write-Back Write-Allocate (WBWA), or Non-cacheable. Write-back caches hold dirty lines until eviction; write-through sends the write onward immediately.

The hardware may implement fewer distinctions than the architecture allows. The important software rule is to use the same attributes for the same physical memory through every mapping; mismatched aliases are unpredictable.

## 6. Attributes when the MMU is off

With the MMU disabled at EL1 (or at the relevant exception level), the architecture supplies defaults:

- all **data** accesses are treated as `Device_nGnRnE`;
- instruction fetches are treated as cacheable Normal memory;
- addresses are readable, writable and executable.

That is why code that runs before the MMU is enabled must avoid ordinary cached accesses to devices and must not rely on Normal-memory semantics.

## 7. Stage 1 and stage 2

With virtualization, the guest's virtual address goes through stage 1 (OS-controlled) and stage 2 (hypervisor-controlled) translation. Both stages carry attributes; the default combination is **most restrictive**:

- Normal + Device → Device;
- Device_GRE + Device_nGnRnE → Device_nGnRnE;
- cacheable + non-cacheable → non-cacheable.

`HCR_EL2.FWB` (Armv8.4) lets stage 2 override the stage 1 type and cacheability instead of combining them. Permissions combine separately; see [[permissions_and_af]].

## 8. A descriptor checklist

When building or auditing a page table:

1. Is the region Normal or Device? Code and ordinary data must be Normal; MMIO must be Device.
2. Is Device marked execute-never? Device alone does not stop speculative instruction fetch.
3. Is the MAIR index documented and consistent across mappings?
4. Are shareability and cacheability correct for DMA and other agents?
5. Do stage 1 and stage 2 combine to the intended most-restrictive type?
6. Are permission bits and the Access Flag set as the OS expects?

## 9. Pitfalls

- Using Normal memory for a device register; the compiler and CPU may merge, cache or speculate.
- Using Device memory for code or ordinary data; performance collapses and speculative execution is restricted.
- Assuming `Device_GRE` means the processor will gather; it only permits it.
- Forgetting that Device must also be execute-never.
- Changing a MAIR entry while translations using it are live without the required TLB/maintenance sequence.
- Mapping the same physical page with different attributes through two virtual addresses.
- Assuming the MMU-off defaults match a Normal mapping; they do not.

## Sources

- Arm, *Armv8-A memory model guide* (ARM062-948681440-3279, 2019), §3.2 (MMU disabled), §5 (memory types), §6 (Normal), §7 (Device and sub-types), §8 (MAIR), §9 (cacheability and shareability), §14 (stage 1 + stage 2).
- Arm Architecture Reference Manual for A-profile architecture (DDI 0487), chapter D8 (translation) and chapter B2 (memory model): <https://developer.arm.com/documentation/ddi0487/latest/>
- The MAIR example encodings follow the guide's §8 figure; the exact index assignment is software-defined.

## Related

- [[arm_memory_model]] — ordering, barriers, caches and translation in one place
- [[permissions_and_af]] — AP, UXN/PXN, PAN, Access Flag and dirty state
- [[arm_virtualization]] — stage 2, the hypervisor side of the same attributes
- [[riscv_memory_model]] — a different architecture's memory types and protection model
