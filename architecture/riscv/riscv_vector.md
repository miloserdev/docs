---
aliases:
- RISC-V vector extension
- RVV
- vsetvli
- vector-length agnostic code
tags:
  - architecture
  - riscv
  - vector
  - simd
  - isa
  - cheatsheet
---

# RISC-V V extension: vector-length-agnostic data parallelism
> the ISA fixes the instruction encoding, not VLEN; portable code asks the hart for a vector length on every iteration and never assumes 128 bits

## 1. Implementation parameters

A hart with the V extension defines:

- **ELEN** — the maximum element width any vector operation can consume or produce; at least 8 and a power of two;
- **VLEN** — the number of bits in one vector register; at least ELEN, a power of two, and at most 2^16.

There is no architecturally fixed "128-bit SIMD". A hart may have VLEN = 128, 256, 512 or something else. Code that hard-codes a width is not vector-length agnostic and may be incorrect on another implementation.

The V extension adds 32 vector registers, `v0`–`v31`, and seven unprivileged CSRs: `vstart`, `vxsat`, `vxrm`, `vcsr`, `vtype`, `vl` and `vlenb`.

## 2. vtype, SEW and LMUL

`vtype` describes how the vector registers are interpreted:

- **SEW** — selected element width (8, 16, 32 or 64 bits for the standard V extension);
- **LMUL** — register group multiplier: `1/8`, `1/4`, `1/2`, `1`, `2`, `4` or `8`;
- **vta** — tail-agnostic policy;
- **vma** — mask-agnostic policy;
- **vill** — set when the requested configuration is unsupported.

A group of LMUL registers acts as one vector. The maximum number of elements is:

```text
VLMAX = LMUL * VLEN / SEW
```

The derived value is the upper bound on `vl`, not a promise that the current loop iteration uses it.

## 3. Setting a configuration

The configuration instructions are:

```text
vsetvli  rd, rs1, vtypei    # AVL from rs1, immediate vtype
vsetivli rd, uimm, vtypei   # AVL is an immediate
vsetvl   rd, rs1, rs2       # vtype from rs2, used to restore context
```

`rd` receives the new `vl`: the number of elements that will be processed, at most `min(AVL, VLMAX)`. The vtype immediate is written with assembler names:

```asm
	vsetvli	t0, a2, e8, m8, ta, ma		# SEW=8,  LMUL=8
	vsetvli	t0, a2, e32, mf2, ta, ma	# SEW=32, LMUL=1/2
	vsetivli t0, 16, e64, m1, tu, mu	# fixed AVL=16
```

If the requested SEW/LMUL combination is unsupported, `vill` is set and `vl` becomes zero; the operation is not a trap by default.

## 4. Tail and mask policies

For an iteration with `vl` elements in a `VLMAX`-sized group:

- elements with index `< vl` are the active body;
- elements with index in `[vl, VLMAX)` are the **tail**;
- if a mask is used, inactive elements are those with mask bit 0.

`vta` and `vma` choose what happens to the tail and masked-off elements:

- **agnostic** (`ta`/`ma`) — the implementation may overwrite them with all-ones;
- **undisturbed** (`tu`/`mu`) — their previous values are preserved.

Do not read the tail or masked-off elements unless the policy guarantees they are preserved. `v0` is the mask register; using it as a data register and as a mask in the same instruction overlaps.

## 5. Strip mining

Vector-length-agnostic code processes the array in a loop, asking for a new `vl` each iteration:

```mermaid
flowchart TD
  init["ptr = base, n = length"] --> check{"n == 0?"}
  check -->|yes| done["return"]
  check -->|no| set["vsetvli vl, n, SEW/LMUL"]
  set --> load["load vl elements"]
  load --> compute["vector operation"]
  compute --> store["store vl elements"]
  store --> adv["ptr += vl * sizeof(elem); n -= vl"]
  adv --> check
```

The loop works for any VLEN. The first iterations may process VLMAX elements; the final iteration processes the remainder and sets the tail policy.

## 6. Memory operations

Vector loads and stores come in three addressing modes:

- **unit-stride** — consecutive elements (`vle32.v`, `vse32.v`);
- **strided** — a constant byte stride (`vlse32.v`, `vsse32.v`);
- **indexed** — per-element byte offsets from an index vector (`vlxei32.v`, `vsxei32.v`);
- **segment** forms interleave multiple fields from one structure (`vlseg2e32.v`).

The spec defines memory-alignment constraints for vector accesses; use naturally aligned buffers and check the platform if you build a custom on-the-fly layout. Ordering between vector memory operations and other harts follows the RISC-V memory model; see [[riscv_memory_model]].

## 7. Arithmetic, masks and reductions

Most arithmetic instructions take two vector sources (`.vv`), a vector and a scalar register (`.vx`), or a vector and an immediate (`.vi`):

```asm
	vadd.vv		v3, v1, v2		# element-wise add
	vadd.vx		v3, v1, a0		# add a scalar to every element
	vmul.vv		v4, v3, v2
	vmseq.vv	v5, v4, v2		# mask of equal elements
	vredsum.vs	v6, v4, v0		# reduce into element 0 of v6
	vrgather.vv	v7, v4, v1		# permutation by indices
```

Mask instructions produce or consume a mask in `v0`; reductions collapse a vector to a scalar element; permutation and slide instructions reshape data inside registers. Widening and narrowing operations use element groups so that mixed-width values stay aligned.

## 8. Context and migration

The vector state is lazily enabled through `mstatus.VS`; an OS saves and restores vector registers only when a thread actually uses them. A thread context with active vector state cannot migrate between harts with different VLEN or ELEN, because the register contents would not have the same layout. `vlenb` exposes VLEN/8 in bytes for context sizing.

## 9. A verified example: vector memcpy

```asm
# void vcopy(void *dst, const void *src, size_t n)
# a0 = dst, a1 = src, a2 = n
vcopy:
	beqz	a2, .Ldone
.Lloop:
	vsetvli	t0, a2, e8, m8, ta, ma
	vle8.v	v0, (a1)
	vse8.v	v0, (a0)
	add	a0, a0, t0
	add	a1, a1, t0
	sub	a2, a2, t0
	bnez	a2, .Lloop
.Ldone:
	ret
```

Assembled with Clang 23.1 for `riscv64 -march=rv64gcv`. `vsetvli` returns the number of bytes processed in `t0`; the loop advances both pointers by `vl` and terminates when the remaining count reaches zero. `v0` is used as a data register here, which is legal because the loads/stores are unmasked.

## 10. Pitfalls

- Assuming VLEN is 128 bits, or that `vl` equals the array length.
- Forgetting to use the `vl` returned by `vsetvli` for pointer and counter updates.
- Reading the tail or masked-off elements under an agnostic policy.
- Using `v0` as both a mask and a data operand in the same instruction.
- Requesting an illegal SEW/LMUL combination and ignoring `vill`/`vl == 0`.
- Assuming vector memory operations are naturally aligned without checking the spec/platform.
- Relying on vector ordering without fences; vector memory instructions still follow RVWMO.
- Migrating a live vector context between harts with different VLEN/ELEN.

## Sources

- *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, Version 20260120, chapter 31 ("V" Standard Extension for Vector Operations, Version 1.0, pp. 279–381): §31.2 (ELEN/VLEN), §31.3 (registers and CSRs), §31.4 (element mapping), §31.6 (vsetvli/vsetivli/vsetvl and vtype), §31.7–31.9 (loads/stores, alignment, consistency), §31.10–31.16 (arithmetic, reductions, masks, permutations), §31.17–31.19 (exceptions and element groups).
- RISC-V Profiles (RVA23 and the vector-length requirements of a profile): <https://github.com/riscv/riscv-profiles>
- Verified with Clang 23.1, `--target=riscv64 -march=rv64gcv`; the `vcopy` example was assembled to an object file.

## Related

- [[riscv_isa_base]] — the scalar base and instruction formats that V extends
- [[riscv_extensions]] — how V fits into profiles and runtime discovery
- [[riscv_compressed]] — another variable-length encoding in the same instruction stream
- [[riscv_pipeline]] — vector execution resources and `riscv_hwprobe`
- [[riscv_memory_model]] — ordering rules that also apply to vector memory operations
