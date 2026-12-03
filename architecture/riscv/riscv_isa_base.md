---
aliases:
- RISC-V base ISA
- RV32I and RV64I
- RISC-V instruction formats
- RISC-V registers
tags:
  - architecture
  - riscv
  - isa
  - assembly
  - cheatsheet
---

# RISC-V base ISA: registers, formats and the integer core
> a fixed 32-register file, six instruction formats, no condition flags, and a PC-relative control-flow model

## 1. The integer programmer's model

RV32I and RV64I define 32 integer registers, `x0`–`x31`, and a program counter. `x0` is hard-wired to zero: writes are discarded, reads return 0. The ABI assigns conventional names:

| Register | ABI name | Role |
|---|---|---|
| `x0` | `zero` | constant 0 |
| `x1` | `ra` | return address |
| `x2` | `sp` | stack pointer |
| `x3` | `gp` | global pointer |
| `x4` | `tp` | thread pointer |
| `x5`–`x7` | `t0`–`t2` | temporaries |
| `x8` | `s0`/`fp` | saved register / frame pointer |
| `x9` | `s1` | saved register |
| `x10`–`x17` | `a0`–`a7` | arguments / return values |
| `x18`–`x27` | `s2`–`s11` | saved registers |
| `x28`–`x31` | `t3`–`t6` | temporaries |

RV32I uses 32-bit registers (`XLEN = 32`); RV64I uses 64-bit registers. The upper 32 bits of a 64-bit register are not a separate addressing mode: most 32-bit operations sign-extend their result to 64 bits.

## 2. Instruction formats

Every base instruction is 32 bits and belongs to one of six formats. The opcode occupies bits 6:0; the register fields are fixed positions.

| Format | Fields (MSB → LSB) | Typical use |
|---|---|---|
| R | `funct7` · `rs2` · `rs1` · `funct3` · `rd` · opcode | register-register ALU |
| I | `imm[11:0]` · `rs1` · `funct3` · `rd` · opcode | immediates, loads, `jalr` |
| S | `imm[11:5]` · `rs2` · `rs1` · `funct3` · `imm[4:0]` · opcode | stores |
| B | `imm[12|10:5]` · `rs2` · `rs1` · `funct3` · `imm[4:1|11]` · opcode | conditional branches |
| U | `imm[31:12]` · `rd` · opcode | `lui`, `auipc` |
| J | `imm[20|10:1|11|19:12]` · `rd` · opcode | `jal` |

The immediate fields are scrambled in B and J formats so that the sign bit and the high bits stay in fixed positions, which simplifies hardware decode. Software normally writes assembly and lets the assembler encode the fields.

```mermaid
flowchart TD
  fetch["fetch 16 bits"] --> low["low 2 bits"]
  low -->|"not 11"| c16["16-bit compressed instruction"]
  low -->|"11"| i32["32-bit instruction"]
  i32 --> ext["bits 4:2 != 111 means a longer encoding"]
```

The two low bits are the length hint: `11` selects the 32-bit space, any other value selects a 16-bit compressed instruction. The C extension and longer encodings are covered in [[riscv_compressed]].

## 3. Integer computation

The base set provides:

- `addi`, `add`, `sub`, `and`, `or`, `xor`;
- shifts: `slli`, `srli`, `srai`, `sll`, `srl`, `sra`;
- comparisons: `slti`, `sltiu`, `slt`, `sltu`;
- upper immediates: `lui`, `auipc`;
- `nop` (encoded as `addi x0, x0, 0`).

Arithmetic wraps modulo 2^XLEN; the base ISA has no overflow trap and no condition flags. A comparison writes 0 or 1 into a register, and a branch consumes two registers directly. Overflow checks are built from the result and the operands, for example `add` followed by a signed comparison against one operand.

```asm
	addi	a0, a0, 1		# a0 = a0 + 1
	add	a2, a0, a1		# a2 = a0 + a1
	slt	t0, a2, a0		# t0 = (a2 < a0) ? 1 : 0 (signed)
	sub	t1, a2, a0		# t1 = a2 - a0
```

`lui` loads a 20-bit immediate into bits 31:12 and zeroes the low bits; `auipc` adds that immediate to the current PC. Together with `addi`, they build 32-bit constants and PC-relative addresses. `li` and `la` are assembler pseudoinstructions that expand to one or more real instructions.

## 4. Control transfer

Branches compare two registers and are PC-relative:

| Instruction | Taken when |
|---|---|
| `beq rs1, rs2, offset` | `rs1 == rs2` |
| `bne` | `rs1 != rs2` |
| `blt` / `bge` | signed less / greater-or-equal |
| `bltu` / `bgeu` | unsigned less / greater-or-equal |

`jal rd, offset` writes the return address (`pc + 4`) into `rd` and jumps; `jalr rd, rs1, offset` jumps to `rs1 + offset`. The ABI pseudoinstructions are:

```asm
	call	func		# auipc + jalr, sets ra
	ret			# jalr x0, 0(ra)
	j	label		# jal x0, label
	beqz	a0, label	# beq a0, zero, label
```

Because there are no flags, a conditional branch cannot reuse a previous comparison's side effect; the comparison and branch are separate instructions. Compilers fuse common patterns into `slt` + `bne` or use the branch directly when the comparison is against zero.

## 5. Loads, stores and alignment

Loads use the I format and sign- or zero-extend the result:

- `lb`, `lh`, `lw`, `ld` — signed byte, halfword, word, doubleword;
- `lbu`, `lhu`, `lwu` — zero-extended (RV64 adds `lwu`);
- `sb`, `sh`, `sw`, `sd` — stores (S format).

The effective address is `rs1 + sign_extended(imm)`. Naturally aligned accesses are the fast path; misaligned accesses may be handled by hardware, emulated by the kernel, or trap, depending on the platform. Atomicity and ordering are separate questions covered in [[riscv_memory_model]].

## 6. Environment, fences and CSRs

- `ecall` raises an environment-call exception; the privilege level and the handler decide what it means.
- `ebreak` raises a breakpoint exception, used by debuggers and simulators.
- `fence` orders memory and I/O accesses; `fence.i` orders instruction fetches against previous stores in the same hart (the Zifencei extension).
- Zicsr adds `csrrw`, `csrrs`, `csrrc` and their immediate forms for control and status registers.

`mret`/`sret` and the privileged CSR space are outside the unprivileged ISA; see the privileged specification.

## 7. A verified example: sum an `int32_t` array

```asm
# long sum_i32(const int32_t *a, size_t n)
# a0 = pointer, a1 = count, returns sum in a0
sum_i32:
	li	t0, 0
	beqz	a1, .Ldone

.Lloop:
	lw	t1, 0(a0)
	add	t0, t0, t1
	addi	a0, a0, 4
	addi	a1, a1, -1
	bnez	a1, .Lloop

.Ldone:
	mv	a0, t0
	ret
```

Assembled with Clang 23 for `riscv64 -march=rv64i`; `li`, `beqz`, `bnez`, `mv` and `ret` are pseudoinstructions expanded by the assembler. The loop relies on `lw` sign-extending the 32-bit element into the 64-bit accumulator.

## 8. Pitfalls

- Assuming a fixed instruction size; with C, instructions are 16 or 32 bits, and the PC advances by 2 or 4.
- Using `x0` as a destination and expecting the write to persist; it is discarded.
- Reusing a comparison result as a flag; RISC-V has no flags, so compare and branch explicitly.
- Forgetting that `lw` sign-extends; use `lwu` for an unsigned 32-bit load on RV64.
- Assuming misaligned loads/stores are fast or atomic; they are platform-dependent.
- Expanding `li`/`la` by hand and getting the `lui` + `addi` sign-extension wrong; let the assembler do it.
- Treating `fence` and `fence.i` as interchangeable; they order different things.

## Sources

- *The RISC-V Instruction Set Manual, Volume I: Unprivileged Architecture*, Version 20260120, §2.1–2.8 (RV32I: registers, formats, immediates, computation, control transfer, loads/stores, fences, environment calls, pp. 23–37), §4.1–4.4 (RV64I, pp. 41–44), §5 (Zifencei, p. 45), §6 (Zicsr, p. 47).
- RISC-V psABI, integer register convention (`zero`, `ra`, `sp`, `gp`, `tp`, `t*`, `s*`, `a*`).
- Verified with Clang 23.1, `--target=riscv64 -march=rv64i`; the `sum_i32` example was assembled to an object file.

## Related

- [[riscv_extensions]] — M/A/F/D/Q, Z* extensions and profiles built on this base
- [[riscv_compressed]] — the 16-bit instruction space selected by the low bits
- [[riscv_pipeline]] — how implementations execute this ISA, and why control flow has no flags
- [[riscv_memory_model]] — fences, atomics and address translation
- [[riscv_vector]] — the vector extension and its own instruction formats
