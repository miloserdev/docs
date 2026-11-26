---
aliases:
- ARM pipeline
- AArch64 microarchitecture
- Cortex-A76 pipeline
- Neoverse core pipeline
tags:
  - architecture
  - arm
  - aarch64
  - cpu
  - pipeline
  - cheatsheet
---

# ARM pipelines: what the ISA fixes and what the core decides
> AArch64 defines the instruction stream; the front end, the reorder buffer and the latencies are per-core engineering

## 1. The ISA contract

AArch64 is unusually rigid where it matters for a pipeline:

- Every instruction is **32 bits**, aligned on 4 bytes. There is no Thumb-style mixing of 16- and 32-bit encodings (that is AArch32).
- **31 general-purpose registers** `X0`–`X30`, all 64-bit, plus `SP` and the zero register `XZR`/`WZR`. There is no architectural register 31 holding a value.
- The **PC is not a general-purpose register**: it is read only through `ADR`/`ADRP` and written only by branches, exceptions and returns.
- Load/store architecture: arithmetic works on registers, memory is touched by `LDR`/`STR` and atomics.
- Condition flags `NZCV` live in `PSTATE`; almost no instruction is individually predicated (unlike A32). Selection is done with `CSEL`/`CSINC` and branches; SVE adds real per-lane predication.

Everything else — fetch width, decode width, reorder buffer size, number of execution ports, branch predictor — is **implementation-defined**. Two ARMv9 cores can be as different as a 2-wide in-order microcontroller-style core and a 10-wide out-of-order server core, and both run the same binaries.

## 2. The shape of an out-of-order core

All high-performance ARM cores follow the same block structure, with different widths:

```
        ┌──────────── front end ────────────┐   ┌──────────── back end ────────────┐
 PC ──▶ │ fetch ─▶ predict ─▶ decode ─▶ rename/dispatch ─▶ issue ─▶ execute ─▶ writeback │ ──▶ commit
        └───────────────────────────────────┘   └──────────────────────────────────┘
                 in order                              out of order                  in order
```

| Stage | What happens | Typical stall source |
|---|---|---|
| Fetch | reads 4-byte-aligned instructions, often a whole cache line at a time | I-cache miss, taken branch |
| Predict | BTB/RAS/indirect predictors choose the next fetch address | misprediction (cost ≈ pipeline depth) |
| Decode | expands AArch64 into internal micro-ops | complex instructions (load/store pair, SVE) |
| Rename/dispatch | removes false dependencies, allocates ROB entries and physical registers | ROB or register-file full |
| Issue | picks ready micro-ops for free ports | operand latency, port contention |
| Execute | ALU, branch, load/store, FP/ASIMD, SVE pipes | load-use latency, divider, cache miss |
| Writeback | writes results, wakes dependents | — |
| Commit | retires in program order, frees ROB | older instruction stalled |

The reorder buffer is the core's memory of "in flight" work: it retires strictly in program order, which is why a long-latency miss blocks retirement but not independent execution behind it.

## 3. In-order and out-of-order families

Arm's own documentation classifies each core, and every core has a **Software Optimization Guide (SOG)** with the real numbers — pipeline depth, issue widths, per-instruction latencies and throughputs:

| Core | Class | Where the numbers live |
|---|---|---|
| Cortex-A55 | in-order | Cortex-A55 SOG |
| Cortex-A76 / A77 / A78 | out-of-order | Cortex-A76 SOG (`PJDOC-466751330-7215`) |
| Cortex-X1 / X2 / X3 / X4 | out-of-order, wide | Cortex-X2 SOG (`110647`) and later |
| Neoverse N1 / N2 | out-of-order | Neoverse N2 TRM (`102099`) |
| Neoverse V1 / V2 / V3 | out-of-order, widest | Neoverse V2 SOG (`109898`), TRM (`102375`) |
| Neoverse E1 | in-order | Neoverse E1 TRM |

Rule of thumb: the **N** family trades width for area and efficiency, the **V** family maximizes single-thread performance (larger ROB, more ports), the **E** family is in-order and throughput-oriented. None of these numbers may be assumed from the architecture: a kernel tuned to a V2's load-to-use latency will mis-tune on an A55.

## 4. Branches, BTI and PAC

The front end is dominated by control flow:

- **BTB** (branch target buffer) predicts taken branches, **RAS** predicts returns by shadowing call/return pairs, indirect predictors handle `BR`/`BLR` tables.
- A mispredict flushes everything younger; its cost is roughly the distance from fetch to execute, so deeper OOO cores pay more per misprediction and invest more in prediction.
- **BTI** (Armv8.5) marks legal indirect-branch landing pads (`bti c`, `bti j`, `bti jc`), turning an arbitrary indirect branch into a fault.
- **PAC** (Armv8.3) signs return addresses and function pointers with `PACIA`/`AUTIA`; a corrupted pointer fails authentication instead of redirecting execution. Together with BTI this raises the cost of ROP/JOP without changing the pipeline.

```asm
	bti	c			// legal target for a call
	stp	x29, x30, [sp, #-16]!
	mov	x29, sp
	bl	func
	autiasp				// authenticate the saved LR before ret
	ret
```

## 5. Execution resources: scalar, NEON, SVE, SME

- **Scalar**: several integer ALUs, a branch unit, multiply/divide pipes. Division is the classic long-latency operation; the SOG lists its latency and whether it blocks the pipe.
- **NEON (ASIMD)**: fixed **128-bit** vectors, 32 registers `V0`–`V31`. Width is fixed by the ISA, so the compiler knows exactly what it gets.
- **SVE/SVE2**: scalable vectors from **128 to 2048 bits** in 128-bit steps, 32 `Z` registers and 16 predicate registers `P0`–`P15`. The same binary runs on any vector length because loops are written with `whilelt` and predicated loads; SVE2 adds the missing integer/DSP/bit-manipulation operations.
- **SME**: a separate matrix engine with the `ZA` tile, plus "streaming SVE" mode for the vector unit.

Two short idioms that show the style:

```asm
	cmp	x0, #0
	csel	x1, x2, x3, eq		// x1 = (x0 == 0) ? x2 : x3 — branchless select

	whilelt	p0.s, x0, x1		// SVE: active lanes where x0..x1
	ld1w	z0.s, p0/z, [x2, x0, lsl #2]
```

The branchless `CSEL` avoids a mispredict; the SVE loop body avoids a scalar tail entirely because the predicate handles the remainder.

## 6. Memory access inside the pipeline

A load is not one cycle: address generation, TLB lookup, L1 tag check and data return form a chain, and the result feeding the next instruction adds the **load-to-use** penalty. The core hides it with:

- non-blocking caches and multiple outstanding misses (MSHRs),
- store-to-load forwarding for recently stored data,
- hardware prefetchers for sequential and stride patterns,
- speculative execution past unresolved branches (which is exactly why Spectre-class mitigations exist).

Unaligned accesses are handled in hardware for normal memory (`SCTLR_ELx.A` controls strict alignment checking), but crossing a cache line costs extra. MMIO must always be accessed with the exact width the device expects.

## 7. Measure, do not guess

Every core exposes **PMUv3**: a cycle counter (`PMCCNTR_EL0`), event counters (`PMEVCNTR<n>_EL0`) and event types such as instructions retired, L1D refills, branch mispredictions. Linux maps them through `perf`:

```bash
perf stat -e cycles,instructions,branch-misses,cache-misses -- ./workload
perf annotate --stdio        # per-instruction cost from a perf record
```

The SOG tables tell you what the counters cannot: the latency of `SDIV`, the throughput of a NEON multiply, which pipes can dual-issue.

## 8. Pitfalls

- **Assuming one pipeline depth for "ARM"** — an A55 and a V2 differ by several times in mispredict cost and load-to-use latency.
- **Optimizing for the wrong width** — a loop tuned for 128-bit NEON wastes an SVE machine; an SVE-tuned loop needs a vector-length-agnostic tail.
- **Ignoring the SOG** — instruction latencies and issue restrictions are per core and documented; guessing produces benchmark noise, not tuning.
- **Benchmarking without pinning** — migration between heterogeneous cores (big.LITTLE/DynamIQ) mixes two different machines into one average.
- **Treating `csel` as free everywhere** — it removes a branch but adds a data dependency and consumes an ALU slot; sometimes the branch is cheaper and perfectly predicted.

## Related

- [[arm_memory_model]] — barriers, acquire/release, caches and translation tables
- [[arm_servers]] — Neoverse clusters, CMN-700 mesh and NUMA
- [[arm_virtualization]] — EL2, stage-2 translation, vGIC and SMMU
- [[riscv_pipeline]] — the same problem in an ISA that mandates no microarchitecture at all
- [[abi]] — why struct layout and calling convention survive across these cores

## Sources

- Arm Architecture Reference Manual for A-profile architecture (DDI 0487): <https://developer.arm.com/documentation/ddi0487/latest/>
- Learn the architecture — AArch64 instruction set: <https://developer.arm.com/documentation/102047/latest/>
- Arm Cortex-A76 Software Optimization Guide: <https://support.arm.com/documentation/PJDOC-466751330-7215/1100>
- Arm Neoverse V2 Core Software Optimization Guide (109898): <https://support.arm.com/documentation/109898/0300>
- Arm Neoverse V2 Core Technical Reference Manual (102375): <https://developer.arm.com/documentation/102375/latest/>
- Arm Neoverse N2 Core Technical Reference Manual (102099): <https://developer.arm.com/documentation/102099/latest/>
