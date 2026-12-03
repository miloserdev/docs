---
aliases:
- RVWMO
- RISC-V memory barriers
- RISC-V fence
- RISC-V page tables
- svpbmt
tags:
  - architecture
  - riscv
  - memory
  - cache
  - synchronization
  - cheatsheet
---

# RISC-V memory model, fences and address translation
> RVWMO with explicit predecessor/successor sets — weaker than ARM in the base, stricter in what you must spell out

## 1. The model in one paragraph

RISC-V uses **RVWMO** (RISC-V Weak Memory Ordering): within a hart, instructions appear to execute in program order, but other harts may observe memory operations in a different order. The model is defined over a **global memory order** of all stores plus per-hart program order and a set of preserve-program-order rules; `fence` is the tool that adds an order between two sets of operations.

The canonical message-passing example, wrong version:

```c
/* hart 0 */                      /* hart 1 */
data = 42;                        while (!ready)
ready = 1;                            ;        /* may spin forever or read data == 0 */
```

Neither the two stores nor the two loads are ordered by the base ISA. Unlike AArch64, RISC-V has **no acquire/release variants of ordinary loads and stores** in the base — you either use `fence`, or the `.aq`/`.rl` bits on atomics, or the newer `Zalasr` instructions.

## 2. The ordering instructions

`fence` takes two sets: the **predecessor** set (operations before it) and the **successor** set (operations after it). Each set is a combination of `i` (device input), `o` (device output), `r` (memory reads) and `w` (memory writes); `fence` with no operands means `fence iorw, iorw`:

| Instruction | Orders | Typical use |
|---|---|---|
| `fence rw, rw` | all memory reads/writes before vs. after | full memory barrier (what `atomic_thread_fence(seq_cst)` needs) |
| `fence rw, w` | earlier accesses before later stores | **release**: publish data, then store a flag |
| `fence r, rw` | later accesses after earlier loads | **acquire**: load a flag, then read data |
| `fence.tso` | loads before all later ops, stores before later stores; store→load stays relaxed | cheaper TSO-style barrier (`Ztso` optional, but `fence.tso` is always legal) |
| `fence iorw, iorw` | everything, including device I/O | before/after MMIO sequences |
| `lr`/`sc`/`amo` with `.aq`/`.rl` | acquire/release on **one** address | locks, flags, refcounts |
| `ld.aq` / `sd.rl` (`Zalasr`) | single-instruction acquire load / release store | C++ atomics without a separate fence |

```asm
	fence	rw, w			# release: earlier stores complete before this point
	sw	a1, 0(a0)		# publish the flag

	lw	a1, 0(a0)		# observe the flag
	fence	r, rw			# acquire: later loads cannot move before the flag load
```

The `i`/`o` bits exist because **device I/O is ordered separately from memory**: an MMIO write followed by a normal store needs `fence o, w` semantics, not `fence rw, rw`. `senvcfg.FIOM` (Fence of I/O implies Memory) optionally makes an I/O fence also order main memory, which matters when a device is emulated by normal RAM.

## 3. Atomics

`A` is now defined as **`Zaamo` + `Zalrsc`**:

- **`Zaamo`** — atomic memory operations in the AMO format: `amoswap`, `amoadd`, `amoxor`, `amoand`, `amoor`, `amomin`/`amomax` (signed) and `amominu`/`amomaxu` (unsigned), in `.w` and `.d` widths. They are read-modify-write at the memory system; no retry loop is visible to software.
- **`Zalrsc`** — `lr` (load-reserved) and `sc` (store-conditional), the pair used for compare-and-swap loops and for LL/SC-style algorithms. `sc` fails if the reservation was lost — and RVA23 requires **`Za64rs`: reservation sets are naturally aligned, contiguous, and at most 64 bytes**, so an unrelated write in the same 64-byte block can cause a spurious failure.

```asm
	amoadd.w.aqrl	a2, a1, (a0)	# a2 = old *a0; *a0 += a1, acquire+release
retry:
	lr.d.aq		a1, (a0)
	addi		a1, a1, 1
	sc.d.rl		a2, a1, (a0)
	bnez		a2, retry		# reservation lost: retry
```

`Zacas` adds true compare-and-swap (`amocas`) and `Zabha` adds byte/halfword AMOs; both are RVA23 *development options*, not mandatory. The base `amo*` instructions are what portable code may use.

## 4. Caches, cache-block operations and DMA

RISC-V does not mandate a cache hierarchy; it mandates the **PMA** (platform physical memory attributes) that tell software what a region is: cacheable, coherent, supports AMOs, supports instruction fetch. On top of that, the **CMO** extensions give architectural cache-block operations:

| Instruction | Meaning |
|---|---|
| `cbo.clean` | write back the block, keep it |
| `cbo.flush` | write back and invalidate |
| `cbo.inval` | invalidate without writeback |
| `cbo.zero` (`Zicboz`) | zero the whole block (cheaper than a store loop) |
| `prefetch.i` / `prefetch.r` / `prefetch.w` (`Zicbop`) | hint only |

`Zic64b` (mandatory in RVA23) fixes the cache block at **64 bytes**, so `cbo.*` and DMA maintenance are expressible in portable code. The CMO instructions operate on the block containing the effective address, after translation.

For a **non-coherent** DMA device:

1. CPU writes the buffer → `cbo.clean` each block (or the DMA API does it) → start the device.
2. Device writes the buffer → wait for completion → `cbo.inval` each block → read.

RVA23 also mandates `Zicbom`/`Zicboz`, so a kernel can rely on these instructions instead of probing. A **coherent** device (behind an IOMMU/fabric that snoops) needs no maintenance; the platform declares it, and the DMA API decides.

Instruction coherence is separate: after storing new instructions, `fence.i` (`Zifencei`, mandatory in RVA23S64) is the only standard way to make them visible to the fetch pipeline — RVA23 explicitly notes there is no other standard mechanism yet.

## 5. Memory types and protection

Two mechanisms sit below the page tables:

- **PMA** — platform physical memory attributes: cacheability, coherence, idempotency, AMO support. They are fixed by the SoC memory map, not by software.
- **PMP** — physical memory protection: per-hart, optional, checked on every access from S/U/VS mode, with **4-byte granularity** in the standard encoding and TOR/NAPOT matching. Locked entries (`pmpcfg.L`) and `mseccfg` bits survive until reset; firmware uses them to fence off memory from the OS.

Page-based memory types (`Svpbmt`) let a PTE override the PMA for its page: `PBMT=0` uses the PMA, `1` is **non-cacheable, idempotent, weakly ordered** main memory, `2` is **non-cacheable, non-idempotent, strongly ordered I/O**, `3` is reserved. That is how a driver maps a device BAR through a normal page table, and how CXL/uncached memory is described.

`Svade` (mandatory in RVA23S64) means the **A/D bits are updated by trapping**: a page with `A=0` faults on access, `D=0` faults on write, and the kernel sets them. `Svadu` (optional) lets hardware update them. A kernel built for RVA23 must handle both.

## 6. Address translation

`satp` selects the scheme and holds the root page table:

| `satp.MODE` | Scheme | VA bits | Levels |
|---|---|---|---|
| 0 | Bare (no translation) | — | — |
| 8 | Sv39 | 39 | 3 |
| 9 | Sv48 | 48 | 4 |
| 10 | Sv57 | 57 | 5 |

Sv39 in detail: a 64-bit VA must have bits 63–39 equal to bit 38; the 27-bit VPN is translated through **three levels of 512 eight-byte PTEs** into a 44-bit PPN, with the low 12 bits passed through. Leaf PTEs at any level map **4 KiB pages, 2 MiB megapages or 1 GiB gigapages**, aligned to their size. `satp` also carries a 16-bit **ASID**, so a context switch can keep TLB entries.

PTE bits software touches constantly:

| Bit | Meaning |
|---|---|
| `V` | valid |
| `R`/`W`/`X` | permissions (a PTE with `W` but not `R` is reserved) |
| `U` | accessible from U-mode (`sstatus.SUM` allows S-mode to touch U pages) |
| `G` | global mapping (not flushed by ASID) |
| `A`/`D` | accessed / dirty — see `Svade`/`Svadu` |
| `N` | `Svnapot`: the PTE is part of a **64 KiB contiguous** NAPOT region (the only defined encoding) |
| `PBMT` | bits 62–61, page-based memory type |

`Svinval` (mandatory) adds finer-grained invalidation so a large unmap does not require one `sfence.vma` per page.

## 7. TLB maintenance

```asm
	sfence.vma zero, zero		# order all previous stores, then flush all entries (all ASIDs)
	sfence.vma a0, a1		# one virtual address (a0), one ASID (a1)
	fence.i				# instruction stream: after writing code
```

Rules that matter:

- `sfence.vma` **orders previous stores before the invalidation** and invalidates TLB entries; it is local to the hart.
- Changing PTEs requires `sfence.vma` before the new mapping can be relied on; writing `satp` does *not* imply ordering with the page-table walk.
- `satp.MODE` and `satp.ASID` changes take effect immediately, but when an ASID is **recycled** for a different page table the architected order is: point `satp` at the new table, then `sfence.vma` with `rs1=x0, rs2=<asid>`.
- Other harts are not affected: send an IPI (or use SBI `sbi_remote_sfence_vma()`) and have each hart execute its own `sfence.vma`.
- `Svinval` replaces a batch of `sfence.vma` with `sfence.w.inval` → many `sinval.vma` → `sfence.inval.ir`.

## Pitfalls

- **Using `volatile` as a barrier** — it constrains the compiler, not the hart; the hardware still reorders.
- **Assuming `fence` defaults to memory only** — bare `fence` is `fence iorw, iorw`; MMIO ordering needs the `i`/`o` sets, and normal memory needs `r`/`w`.
- **Forgetting that `sfence.vma` is local** — a remote hart keeps a stale translation until it executes its own fence.
- **`sfence.vma` without `fence` for the PTE stores** — the page-table store must be ordered before the invalidation; that is part of what `sfence.vma` does, but data published *around* it still needs its own fences.
- **Updating a PTE with narrow stores** — implementations may read a PTE at any time, so a partially written PTE can be consumed; write it atomically.
- **Forgetting `fence.i` after generating code** — the data side is coherent by fences, the instruction side is not.
- **Assuming hardware A/D updates** — RVA23S64 mandates `Svade`; `Svadu` is optional.
- **Treating `cbo.zero` as a store loop** — it zeroes a full 64-byte block and can cross PMP boundaries; it is not a generic memset replacement.
- **Assuming unaligned accesses trap** — RVA23 requires `Zicclsm` (misaligned loads/stores to main memory work), but device memory may still fault.

## Related

- [[riscv_isa_base]] — the base load/store and fence encodings
- [[riscv_extensions]] — the A extension and its Z* atomics variants
- [[riscv_vector]] — vector memory operations under the same ordering model
- [[riscv_pipeline]] — where load-to-use latency, `Zicond` and reservation sets live
- [[riscv_virtualization]] — two-stage translation, `HFENCE` and the G-stage
- [[riscv_servers]] — PMA/PMP, cache-block ops and NUMA at scale
- [[arm_memory_model]] — the same problem with acquire/release instructions in the ISA
- [[kernel_synchronization]] — how Linux encodes these rules in spinlocks and atomics

## Sources

- The RISC-V Instruction Set Manual, Volume I — RVWMO, `A` (`Zaamo`/`Zalrsc`), `Zicbom`/`Zicboz`/`Zicbop`, `Svpbmt`, `Svnapot`: <https://github.com/riscv/riscv-isa-manual>
- The RISC-V Instruction Set Manual, Volume II — `satp`, Sv39/Sv48/Sv57, PMP, `sfence.vma`, `Svinval`, `Svade`/`Svadu`: <https://github.com/riscv/riscv-isa-manual>
- RVA23S64 profile (mandatory `Sv39`, `Svade`, `Svpbmt`, `Svinval`, `Svnapot`): <https://github.com/riscv/riscv-isa-manual>
- Linux RISC-V memory-management documentation: <https://docs.kernel.org/arch/riscv/index.html>
