---
aliases:
- RISC-V compressed instructions
- RVC
- Zc extensions
- 16-bit RISC-V
tags:
  - architecture
  - riscv
  - isa
  - compressed
  - code-size
  - cheatsheet
---

# RISC-V compressed instructions: 16-bit encodings and Zc*
> the low two bits say whether an instruction is 16 or 32 bits; the C extension fills the 16-bit space with short forms of the common operations

## 1. The 16-bit space

RISC-V instructions are variable-length. The low two bits of the first parcel are the length hint:

- `11` — a standard 32-bit instruction (or a longer encoding selected by bits 4:2);
- any other value — a **16-bit compressed** instruction.

The C extension defines the 16-bit encodings. A core with C executes a mixed stream of 16- and 32-bit instructions; the PC advances by 2 or 4 bytes, so instruction addresses are only guaranteed to be 2-byte aligned.

```mermaid
flowchart TD
  fetch["fetch first parcel"] --> low["bits 1:0"]
  low -->|"not 11"| c16["16-bit RVC instruction"]
  low -->|"11"| i32["32-bit instruction"]
  c16 --> classes["loads/stores, jumps, ALU, stack ops"]
```

C is a code-size optimization, not a different execution model: the compressed form usually maps to the same operation as a 32-bit instruction, with fewer registers and a smaller immediate range.

## 2. Register and immediate limits

Compressed encodings save bits by restricting operands:

- the popular register subset is `x8`–`x15` (`s0`–`a5`), plus a few implicit registers such as `sp`, `ra` and `x0`;
- immediates are short and scaled (for example, word loads/stores scale by 4);
- some operations use an implicit destination or source (`c.jalr` uses `ra`).

That is why the assembler chooses a compressed form only when the operands fit. Writing `addi a0, a0, 1` may become `c.addi`; writing `addi s2, s2, 1000` cannot.

## 3. What C provides

The C extension covers the common cases:

| Group | Examples |
|---|---|
| Stack-pointer loads/stores | `c.lwsp`, `c.swsp`, `c.ldsp`, `c.sdsp` |
| Register loads/stores | `c.lw`, `c.sw`, `c.ld`, `c.sd` |
| Jumps | `c.j`, `c.jr`, `c.jalr` (`c.jal` on RV32) |
| Branches | `c.beqz`, `c.bnez` |
| Constants and arithmetic | `c.li`, `c.lui`, `c.addi`, `c.addi16sp`, `c.addi4spn`, `c.addiw` (RV64), `c.slli`, `c.srli`, `c.srai`, `c.andi` |
| Register-register | `c.mv`, `c.add`, `c.sub`, `c.xor`, `c.or`, `c.and` |
| Control | `c.nop`, `c.ebreak` |

Addressing modes are narrower than the 32-bit forms: stack-relative loads/stores have a limited offset range, and compressed branches cover a shorter distance than `beq`/`bne`.

## 4. Zc*: decomposing C and adding code-size features

The Zc* family makes the compressed space modular:

- **Zca** — the base compressed instruction set (a common subset of C);
- **Zcf** — compressed single-precision floating-point loads/stores, RV32 only;
- **Zcd** — compressed double-precision loads/stores;
- **Zcb** — additional byte/halfword and simple operations;
- **Zcmp** — push/pop multiple registers for prologues and epilogues;
- **Zcmt** — table jump for switch-like dispatch;
- **Zce** — a microcontroller-oriented subset.

A core may implement C as a whole or advertise the Zc* pieces it supports. Profiles decide which of these are mandatory for a given target.

## 5. Toolchain behavior

With `-march=rv64gc` (or any `*c*` string), the assembler and compiler emit compressed instructions automatically when the operands fit. Useful controls:

```text
-march=rv64gc        # C enabled
-march=rv64g         # C disabled
.option norvc        # disable compressed encodings in an assembly file
.option rvc          # enable them again
```

Linker relaxation can also shrink sequences after layout, for example turning a `call` into a shorter range sequence or relaxing `auipc`+`addi` pairs. Code-size measurements should use the final linked image, not the object file.

## 6. A verified example: explicit compressed instructions

```asm
# Assemble with -march=rv64gc (C enabled).
	.option rvc
	.globl	count10
count10:
	c.li	a0, 0
	c.li	a1, 10
1:
	c.addi	a0, 1
	c.addi	a1, -1
	c.bnez	a1, 1b
	c.jr	ra
```

Assembled with Clang 23.1 for `riscv64 -march=rv64gc`. The object file contains 2-byte instructions; disassemble with `llvm-objdump -d` to see the encodings. The local numeric label `1b` refers backwards to `1:`.

## 7. Mixing C with 32-bit code

- The PC is not necessarily a multiple of four; do not assume `pc & 3 == 0`.
- Function addresses are only guaranteed 2-byte aligned; do not round them down to 4 bytes or use low address bits as tags.
- Compressed instructions can only encode a subset of registers; the assembler may need a 32-bit instruction after register allocation.
- A binary built with C cannot run on a core without C. Check the ISA string or `misa` at runtime for portable deployment.
- Some tools and debug formats assume 4-byte alignment; use the 2-byte alignment required by the ABI.

## 8. Pitfalls

- Assuming every instruction is 4 bytes when computing return addresses or decoding a stream.
- Forcing 4-byte alignment on functions that could use 2-byte alignment, wasting the benefit.
- Expecting a compressed branch to reach as far as a 32-bit branch.
- Using a register outside the compressed subset and wondering why the assembler picked a longer form.
- Counting object-file bytes instead of linked-image bytes when measuring code size.
- Treating `c.nop` and `addi x0, x0, 0` as different architectural operations; both are no-ops.

## Sources

- *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, Version 20260120, §28 ("C" Extension for Compressed Instructions, Version 2.0, pp. 152–166) and §29 ("Zc*" Extension for Code Size Reduction, Version 1.0.0, pp. 167–220).
- RISC-V psABI, code alignment and function-pointer conventions.
- Verified with Clang 23.1, `--target=riscv64 -march=rv64gc`; the explicit `c.*` example was assembled and inspected with `llvm-objdump`.

## Related

- [[riscv_isa_base]] — the 32-bit formats and the length encoding that C extends
- [[riscv_extensions]] — extension naming, profiles and the `g` bundle
- [[riscv_pipeline]] — fetch and decode of a variable-length instruction stream
- [[riscv_memory_model]] — ordering and atomics, unaffected by instruction width
