---
aliases:
- ARMv8 memory model
- AArch64 memory barriers
- ARM cache coherency
- ARM page tables
tags:
  - architecture
  - arm
  - aarch64
  - memory
  - cache
  - synchronization
  - cheatsheet
---

# ARM memory model, caches and translation
> weak ordering made explicit — barriers, acquire/release, coherency domains and the tables that turn VA into PA

## 1. The model in one paragraph

AArch64 is a **weakly ordered**, **other-multi-copy atomic** architecture: two stores to different addresses from one thread may become visible to another thread in either order, and a store becomes visible to all *other* observers at the same moment (the storing thread may see it earlier). Coherence is per address, not per program: two threads that both write `x` and `y` can disagree about the order unless the program inserts ordering.

The canonical message-passing example, wrong version:

```c
/* thread 0 */                    /* thread 1 */
data = 42;                        while (!ready)
ready = 1;                            ;        /* may never exit, or exit with data == 0 */
```

Neither store is ordered against the other, and neither load is ordered against reading `data`. Every architecture needs a release/acquire pair here; ARM just makes the default maximally aggressive.

## 2. The ordering instructions

| Instruction | Orders | Typical use |
|---|---|---|
| `DMB <domain>` | memory accesses before it against accesses after it | publish data, then set a flag (without release semantics) |
| `DSB <domain>` | like DMB, but waits for completion | before `WFI`, after page-table/cache maintenance, before MMIO that depends on prior writes |
| `ISB` | flushes the pipeline and refetches | after writing a system register that changes instruction execution |
| `LDAR` / `STLR` | one-way acquire / release on a single address | locks, flags, reference counts |
| `LDAPR` (Armv8.3) | RCpc acquire (weaker than `LDAR`) | Linux `smp_load_acquire()` on newer cores |

Shareability domains: `non-shareable`, `inner shareable` (`ish`), `outer shareable` (`osh`), `full system` (`sy`). `dmb ish` is the usual inter-core barrier; `dsb sy` is the big hammer used around system-wide side effects.

```asm
	stlr	w1, [x0]		// release store: everything before is visible first
	ldar	w2, [x0]		// acquire load: nothing after moves before it
	dmb	ish			// full barrier between all prior and later accesses
	dsb	sy			// wait for completion, system-wide
	isb				// refetch instructions after a system register write
```

`LDAR`/`STLR` are the reason C11 `memory_order_acquire`/`release` compile to single instructions on AArch64, while `seq_cst` needs heavier sequences. If you write assembly, remember that `DMB` orders *memory*, `DSB` also waits, and `ISB` orders *the instruction stream* — swapping them silently breaks code.

## 3. Atomics

Two mechanisms, two eras:

- **Exclusive monitors** (`LDXR`/`STXR`, and `LDAXR`/`STLXR`): load with a reservation, store that fails if the reservation was lost. Used for compare-and-swap loops and for anything predating Armv8.1.
- **Large System Extensions, LSE** (Armv8.1): single-instruction atomics — `LDADD`, `LDCLR`, `LDSET`, `SWP`, `CAS`. They are atomic in memory, scale better than exclusive loops, and are what `-march=armv8.1-a` code and the kernel's atomics use on modern cores.

```asm
	ldadd	w1, w2, [x0]		// w2 = old *x0; *x0 += w1
	cas	w1, w2, [x0]		// if *x0 == w1 then *x0 = w2 else w1 = *x0

retry:
	ldaxr	w1, [x0]
	add	w1, w1, #1
	stlxr	w2, w1, [x0]
	cbnz	w2, retry		// reservation lost: retry
```

Exclusive loops can starve under contention; `LSE` cannot, but a `CAS` loop can still spin. The kernel selects between the two at build time (`CONFIG_ARM64_LSE_ATOMICS` uses runtime patching, since the instructions fault on older cores).

## 4. Caches and coherency

A typical cluster has per-core L1I/L1D, a private or cluster-shared L2, and a shared L3 inside the **DSU** (DynamIQ Shared Unit) or the mesh. The interconnect is **AMBA CHI** (Coherent Hub Interface) in modern Arm servers: request nodes (cores), home nodes (snoop filter + cache slice), slave nodes (memory controllers).

Key terms from the architecture:

- **PoU** (Point of Unification) — where the I-side and D-side of a core meet, usually the L2. Instruction cache maintenance is to PoU.
- **PoC** (Point of Coherency) — where all agents, including DMA, see the same data, usually the last-level cache or memory.
- **Cache maintenance by VA**: `DC CVAC` (clean to PoC), `DC CIVAC` (clean+invalidate), `IC IVAU` (invalidate I-cache line), `IC IALLU` (whole I-cache). By set/way operations exist but are only safe when the core is quiesced.

DMA rules for a **non-coherent** device:

1. CPU writes buffer → `dc cvac` each line (or `dma_map_single()`, which does it) → start DMA read.
2. DMA writes buffer → wait for completion → invalidate the CPU's lines (`dc ivac`) → read.

For a **coherent** device (most PCIe on servers, via CHI/CCIX/CXL) the interconnect keeps the caches coherent and the maintenance is unnecessary. The device tree/ACPI property `dma-coherent` is what tells the kernel which case it is.

## 5. Address translation

AArch64 splits user and kernel address spaces by table register:

- `TTBR0_EL1` — low half, user space; `TTBR1_EL1` — high half, kernel.
- `TCR_EL1` — `T0SZ`/`T1SZ` (VA bits per half), `TG0`/`TG1` (granule: 4, 16 or 64 KiB), `IPS` (physical address size), `AS` (ASID width), `EPD0`/`EPD1` (disable a half).
- Walks start at levels 0–3 depending on granule and VA size; a **block** descriptor maps a large range directly — with 4 KiB pages, 2 MiB at level 2 and 1 GiB at level 1. 16 KiB and 64 KiB granules scale the same structure with their own block sizes.
- Baseline VA is 48 bits; **FEAT_LVA** (Armv8.2) extends to 52 bits and requires the 64 KiB granule. **FEAT_LPA** extends PA to 52 bits.
- Descriptor bits you meet in every driver: `AF` (access flag), `AP` (EL0/EL1 permissions), `UXN/PXN` (execute-never), `SH` (shareability), `AttrIndx` (MAIR_EL1 index selecting Device-nGnRnE, Normal-WB, etc.).

Stage 2 (`VTTBR_EL2` + `VTCR_EL2`) translates the guest's intermediate physical addresses; it is covered in [[arm_virtualization]].

```asm
	mrs	x0, ttbr0_el1
	msr	ttbr1_el1, x1
	tlbi	vmalle1is		// invalidate all EL1 TLB entries, inner shareable
	dsb	ish
	isb
```

## 6. TLB maintenance and ASIDs

TLB entries are tagged by **ASID**, so a context switch does not have to flush anything: the kernel allocates a new ASID and keeps the entries. When the ASID space wraps, it performs a rollover: `TLBI ASIDE1IS`/`TLBI VMALLE1IS` and a new generation.

Rules that matter:

- after modifying a PTE, invalidate before the old translation can be used again: `tlbi vaae1is, x0` (by VA+ASID), `tlbi aside1is` (whole ASID), `tlbi vmalle1is` (everything at EL1);
- the `dsb ish` + `isb` pair after `tlbi` is not optional — without it the core may still walk with stale entries;
- broadcast forms (`...is`) are required when other cores may have cached the translation; Linux uses them unless it knows the mapping is private.

## 7. Memory tagging (MTE) and access control

- **MTE** (Armv8.5) adds a 4-bit **allocation tag** per 16-byte granule, held out-of-band. `IRG`/`ADDG` produce tagged pointers, `STG`/`LDG` set and read tags, and every load/store checks pointer tag against memory tag. A mismatch is a synchronous or asynchronous fault (mode selected per thread). It catches linear overflows and use-after-free at 16-byte granularity.
- **PAN** (Privileged Access Never) makes EL1 unable to read/write user memory unless `STTR`/`LDTR` or `uaccess` helpers are used — the Arm equivalent of SMAP.
- **UAO** (User Access Override) temporarily lets the kernel use ordinary loads/stores on user addresses, for `copy_to_user`-style routines.
- **PXN/UXN/WXN** make pages non-executable from EL1/EL0 or writable-and-executable depending on `SCTLR_ELx.WXN`.

## 8. Pitfalls

- **Using `dmb ish` where `dmb ishst` was meant** — ordering stores only is cheaper; full barriers on every flag update cost real cycles.
- **Forgetting `dsb` before `wfi` or before reading a device register that depends on previous writes** — `dmb` orders but does not wait for completion.
- **Cache maintenance with interrupts enabled on a live buffer** — a line refill between clean and DMA start reintroduces the dirty line; the DMA API exists to get this right.
- **Assuming 4 KiB pages** — arm64 supports 16 and 64 KiB bases; drivers that assume 4 KiB offsets break on 64 KiB kernels.
- **TLB flush without broadcast** — the local core sees the new PTE, another core keeps the old one until something evicts it.
- **`volatile` instead of barriers** — it prevents compiler reordering, not CPU reordering.

## Related

- [[memory_attributes]] — Normal/Device types, MAIR, cacheability and shareability
- [[permissions_and_af]] — AP, UXN/PXN, PAN and the Access Flag
- [[arm_pipeline]] — where load-to-use latency and speculation come from
- [[arm_virtualization]] — stage-2 tables, SMMU and the EL2 side of translation
- [[arm_servers]] — CHI mesh, NUMA and cache topology at scale
- [[kernel_synchronization]] — how Linux encodes these rules in spinlocks and atomics
- [[riscv_memory_model]] — RVWMO, a different weak model with explicit fence sets

## Sources

- Arm Architecture Reference Manual for A-profile architecture (DDI 0487), chapters B2 (memory model) and D8 (translation): <https://developer.arm.com/documentation/ddi0487/latest/>
- Armv8-A memory model guide (100941): <https://developer.arm.com/documentation/100941/latest/>
- Learn the architecture — Memory systems, ordering and barriers: <https://developer.arm.com/documentation/100941/latest/>
- Arm Cortex-A76 Software Optimization Guide — cache and barrier costs: <https://support.arm.com/documentation/PJDOC-466751330-7215/1100>
