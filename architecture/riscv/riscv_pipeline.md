---
aliases:
- RISC-V pipeline
- RV64 microarchitecture
- SiFive U74 pipeline
- RVA23 profile
tags:
  - architecture
  - riscv
  - rv64
  - cpu
  - pipeline
  - cheatsheet
---

# RISC-V pipelines: a small ISA, an open microarchitecture market
> RV64I fixes 32 registers, no flags and 32-bit instructions — everything about the pipeline is the vendor's business

## 1. The ISA contract

RISC-V is deliberately minimal at the base, and that shape decides what a pipeline has to do:

- **32 general-purpose registers** `x0`–`x31` (`x0` is hardwired zero; `ra`/`sp`/`a0`… are ABI names), all 64-bit on RV64.
- The **PC is not a register**; it is read only through `auipc` (PC + upper immediate) and written only by jumps, branches, traps and returns.
- Instructions are **32 bits**, aligned on 4 bytes; with the **C** extension they may also be **16-bit parcels**, so fetch must handle variable length (IALIGN=16).
- There are **no condition flags**. Every branch compares two registers (`beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`) or one register against zero (`c.beqz`, `c.bnez`).
- Load/store architecture; arithmetic works register-to-register.

The base is extended by lettered and `Z*` extensions. **`G` = `IMAFD_Zicsr_Zifencei`** is the conventional "general purpose" set; `V` adds vectors. Which of them software may assume is fixed by a **profile**, not by the ISA:

| Profile feature | RVA23U64 (user) | RVA23S64 (supervisor) |
|---|---|---|
| Base | RV64I, little-endian | RV64I + privileged spec v1.13 (`Ss1p13`) |
| Always present | M, A, F, D, C, B, Zicsr, Zicntr, Zihpm | all RVA23U64 mandatory |
| Vector | **V mandatory** (was optional in RVA22) | — |
| Vectors details | Zvfhmin, Zvbb, Zvkt | — |
| Bit tricks / branches | Zicond (conditional zero), Zimop/Zcmop, Zcb | — |
| Hints / prefetch | Zihintpause, Zihintntl, Zicbop | — |
| Cache model | Zic64b (64-byte blocks), Zicbom/boz, Za64rs | Sv39, Svade, Svpbmt, Svinval, Svnapot |
| Hypervisor / timers | — | **Sha** (augmented H), **Sstc**, Sscofpmf |
| Optional | Zfh, Zbc, Zicfilp/Zicfiss, … | Sv48, Sv57, Svadu |

Two consequences: a binary built for RVA23 may use vectors and `czero.eqz` unconditionally, and a kernel may *not* assume Sv48 or hardware A/D updates — those are options that must be probed.

## 2. Nothing about the pipeline is mandated

Unlike the ISA, the microarchitecture is free. The same RVA23 binary runs on a 2-wide in-order core and on a 15-wide out-of-order monster; only the profile is common. Vendor documentation is the only source of real numbers:

| Core | Class | Where the numbers live |
|---|---|---|
| SiFive U74 (FU740 SoC, HiFive Unmatched) | in-order, dual-issue, 8 stages | SiFive U74 Core Complex Manual |
| SiFive Essential U series | in-order, single- or dual-issue, 8 stages | SiFive product page |
| Ventana Veyron V2 | out-of-order, 15-wide, 3.6 GHz, 32 cores/cluster, up to 192 cores | Ventana announcement |

```
        ┌──────────── front end ────────────┐   ┌──────────── back end ────────────┐
 PC ──▶ │ fetch ─▶ predict ─▶ decode ─▶ rename/dispatch ─▶ issue ─▶ execute ─▶ writeback │ ──▶ commit
        └───────────────────────────────────┘   └──────────────────────────────────┘
                 in order                              out of order                  in order
```

The stage list is the same as on any OOO core; what differs is width, depth, the number of ports and the latencies. A loop tuned with the U74 manual's dual-issue rules will not be optimal on a Veyron, and a compiler flag alone will not tell you — read the vendor's optimization guide, or measure.

## 3. Control flow without flags

Because there are no condition codes, the compiler materialises comparisons:

```asm
	blt	a0, a1, .Lless		# branch: a0 < a1 (signed)
	slt	t0, a0, a1		# t0 = (a0 < a1) — a value, not a flag
	czero.eqz a2, a3, t0		# Zicond: a2 = t0 ? 0 : a3 — branchless select
.Lless:
.Lcall:
	auipc	ra, %pcrel_hi(func)	# PC-relative call, "medany" code model
	jalr	ra, %pcrel_lo(.Lcall)(ra)
```

Ranges matter: `jal` reaches **±1 MiB**, conditional branches only **±4 KiB**; the linker inserts trampolines (`%pcrel_hi`/`lo`, medany) when the target is farther. There is no architectural link register — `ra` = `x1` is a *convention*, and the return-address stack in the front end is a predictor, not state.

`Zicond` (`czero.eqz`/`czero.nez`) and the compressed forms `c.beqz`/`c.bnez` are the tools for tight branchless code; `Zihintpause` (`pause`) is the spin-wait hint that tells the core a polling loop is not going anywhere.

## 4. Execution resources

- **Integer**: ALU pipes plus the **M** extension's multiply/divide. Division has defined semantics with no trap: divide-by-zero returns an all-ones quotient and the dividend as remainder, and the only signed overflow (`INT_MIN / -1`) returns `INT_MIN`.
- **Floating point**: `F` (single) and `D` (double), with a separate FP register file (`f0`–`f31`); `Zfhmin` adds half-precision moves/converts.
- **Vectors**: `V` has 32 vector registers `v0`–`v31` and a **vector-length-agnostic** model: `vsetvli` sets `vl` and `vtype`, and a single binary runs on any VLEN (the ISA requires at least 128 bits). RVA23 makes `V` mandatory and adds `Zvbb` (basic bit manipulation) and `Zvkt` (data-independent timing).
- **Pointer masking**: `Supm`, mandatory in RVA23U64 with `PMLEN=7` support, lets software use the upper address bits as a tag without changing the ABI.

```asm
	vsetvli	t0, a0, e32, m1		# vl = min(a0, VLMAX) for 32-bit elements
	vle32.v	v0, (a1)		# load vl elements
	vadd.vv	v2, v0, v0
	vse32.v	v2, (a2)
```

## 5. Memory access inside the pipeline

A load's cost is address generation → TLB → L1 tag → data return, and the result feeding the next instruction adds the **load-to-use** penalty. The core hides it with non-blocking caches, MSHRs, store-to-load forwarding and prefetchers — all implementation-defined. Two ISA-level details shape code:

- **Misaligned accesses** to main memory must work on RVA23 (`Zicclsm`), but crossing a cache line still costs an extra access.
- **Prefetch hints** `prefetch.r`/`prefetch.w`/`prefetch.i` (`Zicbop`) are hints only; `Zihintntl` marks non-temporal accesses.

Atomics are covered in [[riscv_memory_model]]: `A` is `Zaamo` + `Zalrsc`, and RVA23 mandates **64-byte reservation sets** (`Za64rs`), so a `lr`/`sc` pair can fail spuriously if anything in the same 64-byte block is written.

## 6. Measure, do not guess

The base counters (`Zicntr`) are readable from user space when enabled by `mcounteren`/`scounteren` — `rdcycle`, `rdtime`, `rdinstret` — and `Zihpm`/`Sscofpmf` add programmable events with overflow interrupts and privilege filtering. Linux exposes them through `perf` as usual.

Two RISC-V-specific tools matter more than on x86:

```bash
grep -m1 isa /proc/cpuinfo          # the extensions common to ALL harts
grep -m1 'hart isa' /proc/cpuinfo  # what THIS hart supports (heterogeneous SoCs!)
grep -E 'mmu|uarch' /proc/cpuinfo  # Sv39/Sv48/Sv57 chosen at boot, DT compatible
```

and the **`riscv_hwprobe` syscall** (Linux 6.4+), which is the only correct way for userspace to ask about extensions instead of parsing strings:

```c
#include <asm/hwprobe.h>
#include <asm/unistd.h>
#include <sys/syscall.h>
#include <unistd.h>

static int has_vector(void)
{
	struct riscv_hwprobe q = { .key = RISCV_HWPROBE_KEY_IMA_EXT_0 };

	if (syscall(__NR_riscv_hwprobe, &q, 1, 0, NULL, 0) != 0)
		return 0;
	return !!(q.value & RISCV_HWPROBE_IMA_V);
}
```

## Pitfalls

- **Porting x86/ARM assembly that expects flags** — there are none; comparisons produce values (`slt`, `sltu`) or must be fused into branches.
- **Assuming a long jump reaches** — `jal` is ±1 MiB and a conditional branch ±4 KiB; without `medany`/trampolines a large binary fails to link.
- **Assuming V is optional** — RVA23 requires it, but RVA20-era boards exist; probe before using vector code at runtime.
- **Assuming 48-bit or 57-bit VA** — Sv39 is the mandatory baseline; Sv48/Sv57/Svadu are options in RVA23S64.
- **Assuming one ISA for the whole SoC** — `/proc/cpuinfo` `isa` is the intersection across harts; use `hart isa`, `riscv_hwprobe`, or pin code to the harts that have the extension.
- **Benchmarking across heterogeneous harts** — migration between a big OOO core and a little in-order core mixes two machines into one average; pin with `taskset`.

## Related

- [[riscv_isa_base]] — registers, formats and the scalar instruction set
- [[riscv_extensions]] — M/A/F/D/Q, Z* and the profiles
- [[riscv_compressed]] — 16-bit instructions and code-size extensions
- [[riscv_vector]] — vector-length-agnostic execution resources
- [[riscv_memory_model]] — RVWMO, fences, `satp`, PMP and cache-block operations
- [[riscv_virtualization]] — the H extension, `hgatp`, AIA and the IOMMU
- [[riscv_servers]] — RVA23 servers, IMSIC/APLIC, NUMA and SBI
- [[arm_pipeline]] — the same problem in an ISA that *does* mandate flags and fixed-width instructions
- [[abi]] — why the calling convention survives when the pipeline changes

## Sources

- The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture, and the RVA23U64/RVA23S64 profiles: <https://github.com/riscv/riscv-isa-manual>
- SiFive Essential U series (8-stage, single/dual-issue): <https://www.sifive.com/cores/essential-u-series>
- SiFive U74 Core Complex Manual (FU740): <https://www.scs.stanford.edu/~zyedidia/docs/sifive/sifive-u74.pdf>
- Ventana Veyron V2 announcement (15-wide OOO, 32 cores/cluster): <https://www.prnewswire.com/news-releases/ventana-introduces-veyron-v2--worlds-highest-performance-data-center-class-risc-v-processor-and-platform-301980591.html>
- Linux RISC-V hwprobe documentation: <https://docs.kernel.org/arch/riscv/hwprobe.html>
