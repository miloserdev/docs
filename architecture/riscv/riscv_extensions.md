---
aliases:
- RISC-V extensions
- RISC-V M A F D extensions
- RISC-V Z extensions
- RVA23 profile
tags:
  - architecture
  - riscv
  - isa
  - extensions
  - profiles
  - cheatsheet
---

# RISC-V extensions: single letters, Z-names and profiles
> the base integer ISA is deliberately small; everything else is an extension with a version, and a profile is a named bundle that makes a target buildable

## 1. How RISC-V names features

A RISC-V ISA string starts with the base (`RV32I`/`RV64I` or the embedded `E` variants) and appends extensions:

- **single-letter** — `M`, `A`, `F`, `D`, `Q`, `C`, `V`, `H`, `B` (the older bit-manipulation shorthand);
- **Z-prefixed** — standardized non-single-letter extensions: `Zicsr`, `Zifencei`, `Zicntr`, `Zihpm`, `Zicond`, `Zba`/`Zbb`/`Zbs`, `Zcb`, `Zk*` for cryptography;
- **S-prefixed** — supervisor-level extensions;
- **X-prefixed** — custom, non-standard extensions.

Each extension carries a version. A string such as `rv64gc` is shorthand for `RV64IMAFDZicsrZifenceiC` in the usual toolchain convention. `g` is not a hardware extension: it is the general-purpose bundle `IMAFD_Zicsr_Zifencei`.

Profiles go further and name a complete target: **RVA23U64** for application-class unprivileged code and **RVA23S64** for the supervisor level (RVA20/RVA22 are earlier generations). A profile fixes a set of mandatory extensions and behaviours so that an operating system or a binary distribution can assume them. Optional extensions in a profile still need runtime discovery.

## 2. M — integer multiply and divide

`M` adds:

| Instruction | Result |
|---|---|
| `mul` | low XLEN bits of the product |
| `mulh` / `mulhsu` / `mulhu` | high bits, signed×signed / signed×unsigned / unsigned×unsigned |
| `div` / `divu` | signed / unsigned quotient |
| `rem` / `remu` | signed / unsigned remainder |

Division by zero does **not** trap: the quotient is all ones and the remainder equals the dividend. Signed overflow (`INT_MIN / -1`) returns `INT_MIN` with remainder 0. Software that needs a trap must check the divisor and the overflow case itself.

`Zmmul` is the multiply-only subset for small cores; it provides `mul`/`mulh*` without the divide instructions.

```asm
	mul	a0, a0, a1		# low product
	mulh	a2, a0, a1		# high product (signed)
	div	a3, a0, a1
	rem	a4, a0, a1
```

## 3. A — atomics

`A` adds load-reserved/store-conditional (`lr.w`/`sc.w`, `lr.d`/`sc.d`) and atomic memory operations (`amoadd`, `amoswap`, `amoand`, `amoor`, `amoxor`, `amomin/max`, `amominu/maxu`). The `.aq`/`.rl` suffixes control acquire/release ordering. The instruction is one piece; the memory-ordering rules are covered in [[riscv_memory_model]].

```asm
retry:
	lr.w	t0, (a0)
	add	t0, t0, a1
	sc.w	t1, t0, (a0)
	bnez	t1, retry
```

`Zalrsc` and `Zaamo` split the two halves for cores that implement only one mechanism. `Zacas`, `Zabha` and `Zalasr` add compare-and-swap, byte/halfword atomics and acquire/release load/store forms.

## 4. F, D and Q — floating point

The floating-point extensions add a separate register file, `f0`–`f31`, and the `fcsr` control/status register:

- **F** — single precision, depends on `Zicsr`;
- **D** — double precision, depends on F;
- **Q** — quad precision, depends on D.

`fcsr` holds the rounding mode (`frm`) and five sticky exception flags (`fflags`: invalid, divide-by-zero, overflow, underflow, inexact). Rounding modes include round-to-nearest-even, toward zero, down, up and nearest-max-magnitude. Fused multiply-add (`fmadd`, `fmsub`, `fnmadd`, `fnmsub`) computes with a single rounding step.

Narrower values stored in wider registers use **NaN boxing**: the upper bits are all ones, so a single-precision value in a 64-bit register is recognisable as not a double. Passing a wrongly boxed value to a double-precision instruction can raise invalid-operation.

```asm
	fadd.d	fa0, fa1, fa2
	fmul.d	fa3, fa0, fa4
	fclass.d a0, fa3		# classify: zero, subnormal, normal, inf, NaN...
	csrr	a1, fcsr		# rounding mode and sticky flags
```

## 5. Zicsr, Zifencei and counters

- **Zicsr** — `csrrw`, `csrrs`, `csrrc` and immediate forms, for control and status registers.
- **Zifencei** — `fence.i`, ordering instruction fetches against stores already performed by the same hart.
- **Zicntr** — the `cycle`, `time` and `instret` counters (and their `h` variants).
- **Zihpm** — programmable hardware performance counters.

`Zihintntl` (non-temporal locality hints) and `Zihintpause` (the `pause` hint for spin loops) are performance hints: correct code must not depend on them being implemented.

## 6. Zicond and bit manipulation

`Zicond` adds conditional zeroing without a branch:

```asm
	czero.eqz a0, a1, a2	# a0 = (a2 == 0) ? 0 : a1
	czero.nez a0, a1, a2	# a0 = (a2 != 0) ? 0 : a1
```

The `Zba`/`Zbb`/`Zbs` families add address-generation, basic bit operations and single-bit operations (rotate, count leading/trailing zeros, bit set/clear/invert, byte reverse). They are common in RVA profiles but still optional in the raw ISA.

Cryptography is standardized separately under `Zk*` (`Zkn` for NIST algorithms, `Zks` for ShangMi, `Zkr` for an entropy source, and so on). Do not infer crypto support from the presence of `M` or `B`.

## 7. Profiles and build targets

A practical target is a profile plus a few optional extensions, not a hand-written list. The toolchain flags map directly:

```text
-march=rv64gc          # RV64IMAFD_Zicsr_Zifencei_C
-march=rv64gcv         # the same plus V
-march=rv64gc_zicond   # G+C plus conditional zero
-mabi=lp64d            # 64-bit pointers/long, double in FP registers
-mabi=lp64             # soft-float ABI
```

The ABI choice is separate from the ISA: `lp64d` passes floating-point arguments in `fa0`–`fa7`, while `lp64` uses integer registers and a software floating-point library. Mixing objects built for different ABIs is a link-time error.

Runtime discovery matters because a binary may run on a core with fewer optional extensions. `misa` exposes the single-letter extensions; multi-letter extensions are discovered through the device tree (`riscv,isa-extensions`) or `riscv_hwprobe`. Linux uses the latter; see [[riscv_pipeline]].

```mermaid
flowchart LR
  base["RV64I base"] --> g["G = IMAFD + Zicsr + Zifencei"]
  base --> c["C"]
  base --> v["V"]
  g --> zicond["Zicond"]
  g --> bitmanip["Zba / Zbb / Zbs"]
  g --> crypto["Zk*"]
  profile["RVA23U64 profile"] -. requires .-> g
  profile -. requires .-> c
  profile -. optional .-> v
```

## 8. A verified example: M, F/D and Zicond

```asm
# Assemble with -march=rv64gc; add _zicond for the last instruction pair.
	li	a0, 21
	li	a1, 2
	mul	a2, a0, a1		# 42
	div	a3, a2, a1		# 21
	rem	a4, a2, a1		# 0

	fcvt.d.w fa0, a2		# 42.0
	fcvt.d.w fa1, a1		# 2.0
	fdiv.d	fa2, fa0, fa1		# 21.0
	fclass.d a5, fa2		# positive normal

# Zicond:
	czero.eqz a6, a2, a4	# a4 == 0, so a6 = 0
```

Assembled with Clang 23.1 for `riscv64` (`-march=rv64gc` and `-march=rv64gc_zicond`). `fcvt.d.w` converts a signed integer to a double; `fclass.d` returns a bit mask describing the value.

## 9. Pitfalls

- Assuming `-march=rv64gc` includes `V`; it does not.
- Assuming a profile guarantees every optional extension; only the required set is guaranteed.
- Treating `div` by zero as a trap; it returns the defined quotient/remainder instead.
- Mixing `lp64` and `lp64d` objects; the ABI is part of the interface.
- Forgetting that F/D values are NaN-boxed and passing an unboxed value to a double operation.
- Relying on `Zihint*` hints for correctness; they may be no-ops.
- Using `misa` to discover multi-letter extensions; it only reports single-letter bits.

## Sources

- *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, Version 20260120: §5 (Zifencei, p. 45), §6 (Zicsr, p. 47), §7 (Zicntr/Zihpm, p. 51), §8–§11 (hints and Zicond, pp. 55–64), §12 (M, p. 65), §13 (A, p. 67), §14–§17 (Zawrs/Zacas/Zabha/Zalasr, pp. 74–84), §18 (RVWMO, p. 85), §21–§26 (F/D/Q and narrower FP, pp. 112–145), §30 (bit manipulation, p. 221), §31 (V, p. 279), §32 (cryptography, p. 382).
- RISC-V Profiles (RVA20/RVA22/RVA23): <https://github.com/riscv/riscv-profiles>
- RISC-V psABI, `lp64`/`lp64d` calling conventions and register usage.
- Verified with Clang 23.1, `--target=riscv64 -march=rv64gc` and `-march=rv64gc_zicond`; the example was assembled to an object file.

## Related

- [[riscv_isa_base]] — registers, formats and the integer instruction set these extensions build on
- [[riscv_compressed]] — the C extension and the Zc* code-size family
- [[riscv_vector]] — the V extension and vector-length-agnostic code
- [[riscv_memory_model]] — fences, atomics and the ordering rules behind A
- [[riscv_pipeline]] — how profiles and optional extensions are discovered at runtime
