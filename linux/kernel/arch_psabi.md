---
aliases:
- process ABI
- psABI
- x86-64 SysV ABI
- AAPCS64
- RISC-V psABI
- calling conventions
- variadic ABI
- CFI unwind
tags:
  - linux
  - kernel
  - abi
  - architecture
  - x86-64
  - arm64
  - riscv
  - calling-convention
  - c
  - cheatsheet
---

# Process ABIs: x86-64 SysV, AArch64 AAPCS64 and RISC-V psABI

> A process ABI fixes registers, stack alignment, aggregate/return rules, variadics, TLS and unwind metadata for code that is already compiled — and it is a different contract from the kernel syscall ABI and from the ELF file format.

> **Scope and verification:** official psABI specifications consulted 2026-12-22: System V AMD64 ABI (x86-64 psABI), Arm AAPCS64 (2026Q3 revision) and RISC-V calling conventions (riscv-elf-psabi-doc). Register/stack/return and variadic behavior was cross-checked by compiling small C functions with Clang 23.1.4 for `x86_64-linux-gnu`, `aarch64-linux-gnu` and `riscv64-linux-gnu` (`-O1 -S`, no sysroot needed). The host kernel was Linux 7.2.9 x86-64.

## 1. What the process ABI covers

The psABI is the contract between separately compiled functions and between a process image and libc/loader:

| Area | Fixed by the psABI | Example |
|---|---|---|
| Register roles | arguments, returns, callee-saved, temporaries | x86-64 `rdi..r9`, `rax/rdx`; AArch64 `x0..x7`; RISC-V `a0..a7` |
| Data model | `long`, pointer, `wchar_t`, alignment | LP64 on Linux x86-64/AArch64/RISC-V64; ILP32 variants exist |
| Aggregate passing/return | register vs memory classification | x86-64 `INTEGER`/`SSE`/`MEMORY`; RISC-V size thresholds |
| Stack rules | direction, alignment, argument placement, red zone | x86-64 128-byte red zone; AArch64/RISC-V 16-byte SP alignment |
| Variadics | how arguments and `va_list` work | x86-64 `%al` vector count; RISC-V variadics use integer regs |
| TLS/thread pointer | thread pointer register and TLS access models | x86-64 `%fs`; AArch64 `tpidr_el0`; RISC-V `tp` (`x4`) |
| Startup/unwind | initial stack/auxv, frame records, CFI | `.eh_frame`, frame pointer conventions |
| Dynamic linking | PLT/GOT, symbol resolution, relocations | ELF ABI; see [[abi]] |

The psABI does *not* define the kernel syscall register convention; that is a separate ABI documented in [[syscalls]] (for example x86-64 syscall arg 4 is `r10`, not `rcx`).

## 2. Register and stack comparison

| Aspect | x86-64 SysV | AArch64 AAPCS64 | RISC-V psABI (LP64D) |
|---|---|---|---|
| Integer args | `rdi, rsi, rdx, rcx, r8, r9` | `x0`–`x7` | `a0`–`a7` (`x10`–`x17`) |
| FP/SIMD args | `xmm0`–`xmm7` | `v0`–`v7` | `fa0`–`fa7` (`f10`–`f17`) |
| Integer return | `rax`, then `rdx` | `x0`, then `x1` | `a0`, then `a1` |
| FP/SIMD return | `xmm0`, then `xmm1` | same regs as equivalent parameter (`v0`...) | `fa0`, then `fa1` |
| Large aggregate return | caller buffer pointer in `rdi`; returned in `rax` | caller buffer pointer in `x8`; no requirement to preserve it | caller buffer pointer in `a0`; no requirement `a0` holds it on return |
| Extra args | on stack (7th+ integer arg) | on stack at `[sp]` on entry | on stack at `0(sp)` on entry |
| Stack alignment | `rsp + 8` multiple of 16 at entry (16-byte aligned before `call`) | `SP mod 16 == 0` at public interface | `sp` 16-byte aligned at procedure entry |
| Red zone | 128 bytes below `rsp`, not clobbered by signal/interrupt handlers | no red zone defined by AAPCS64 | no red zone; do not rely on memory below `sp` |
| Callee-saved | `rbx, rbp, r12`–`r15`, `rsp`; `rbp` optional frame pointer | `x19`–`x28`, `x29`/FP, `x30`/LR, `SP`; low 64 bits of `v8`–`v15` | `s0`–`s11`, `sp`; `s0` may be frame pointer; `ra` is caller-saved |
| Caller-saved/temp | `rax, rcx, rdx, rsi, rdi, r8`–`r11`, `xmm*`, `r10` static chain | `x0`–`x7`, `x9`–`x17` (incl. IP0/IP1), `x18` platform-specific, `v0`–`v7`, `v16`–`v31` | `ra`, `t0`–`t6`, `a0`–`a7`, `ft0`–`ft11`, `fa0`–`fa7`; `gp`/`tp` unallocatable |
| Special | `%al` = number of vector registers for variadic calls (0–8); `%r10` static chain | `x8` indirect result location; `x16`/`x17` IP0/IP1 for linker veneers; `x18` platform register | `gp`/`tp` fixed; optional `fp` in `s0`; vector regs `v0`–`v31` not used for args/returns in standard vector convention |

Notes:

- x86-64 `rbp`, `rbx`, `r12`–`r15` must be restored by the callee; `rsp` is both callee-saved and the stack pointer. x87/MMX control words and `MXCSR` control bits have partial callee-save rules; floating-point status/flags are not preserved as a whole.
- AArch64 `x18` is platform-specific: some platforms reserve it for inter-procedural state; portable code should avoid it. `v8`–`v15` only guarantee the low 64 bits across a call; the upper bits are caller responsibility.
- RISC-V `ra` is not preserved by a call (the caller saves it if needed); `s0`–`s11` are preserved, and `s0` is the recommended frame pointer when one is used. `tp`/`gp` must not be modified by ordinary procedures.
- AArch64 HFA/HVA (homogeneous floating-point/short-vector aggregates) contain at most four uniquely addressable members of the same fundamental type and are passed in SIMD/FP registers, one per member, when enough registers are available; they never travel in general-purpose registers when passed as aggregates. See the AAPCS64 rules for the exact limits and current SVE/SME extensions.

## 3. Aggregates and return values

### x86-64 SysV

Aggregates and scalars are classified into eightbytes (`INTEGER`, `SSE`, `SSEUP`, `X87`, `X87UP`, `COMPLEX_X87`, `NO_CLASS`, `MEMORY`). An aggregate larger than two eightbytes (over 16 bytes) or containing unaligned fields is `MEMORY`; mixed integer/SSE eightbytes can still be passed in registers if each eightbyte has a register class. A `MEMORY` return uses the caller-allocated buffer pointer as a hidden first `INTEGER` argument in `rdi`; the callee returns that address in `rax`.

### AArch64 AAPCS64

Arguments are assigned in order with independent counters for general-purpose (`NGRN`) and SIMD/FP (`NSRN`) registers and a stack address (`NSAA`). Integral/pointer values up to 8 bytes use `x[NGRN]`; a 16-byte integral uses `x[NGRN]`+`x[NGRN+1]` (aligned to even register when required); composites larger than 16 bytes are copied to memory and replaced by a pointer; composites that fit in available registers are copied into consecutive registers; HFA/HVA use `v` registers; floating-point and short-vector arguments use `v` registers rather than general-purpose registers (unless part of a small non-HFA/HVA composite). For a result that would be passed in registers, return uses the same register sequence; otherwise the caller supplies a buffer and passes its address in `x8`. `x8` is caller-saved and the callee may clobber it.

### RISC-V psABI

In the base integer convention, scalars up to `XLEN` bits use one `a` register; `2×XLEN` scalars use a pair; aggregates up to `XLEN` bits use one register, up to `2×XLEN` bits use a pair, and larger aggregates are passed by reference (replaced by an address). For hardware floating-point (`lp64d`/`ilp32d`), floating-point scalars use `fa0`–`fa7` while integer/composite rules stay in `a` registers; `fa0`/`fa1` return FP scalars. Values larger than `2×XLEN` return via caller-allocated memory with an implicit first pointer argument; the standard does not require that pointer to be returned in `a0`. Named floating-point arguments can use FP registers, but variadic arguments follow the integer calling convention.

Verified with Clang (`-O1 -S`) for a function with 7 `long` arguments and two struct returns:

| Target | 7 integer args | `struct { long a, b; }` return | `struct { long a, b, c; }` return |
|---|---|---|---|
| x86-64 | `rdi..r9` + 7th at `8(%rsp)` | `rax:rdx` | hidden pointer in `rdi`; stores through `%rdi`, returns pointer in `rax` |
| AArch64 | `x0..x6` | `x0:x1` | hidden pointer in `x8`; `stp`/`str` through `x8` |
| RISC-V | `a0..a6` | `a0:a1` | hidden pointer in `a0`; `sd` through `a0` |

## 4. Variadics

Variadic calls have extra rules because the callee does not know the argument types from a prototype:

- **x86-64:** the caller sets `%al` to an upper bound on the number of vector registers used for arguments (0–8). The callee's prologue spills the register save area according to the ABI; `va_list` walks the register save area and stack. Example: Clang compiling `vsum(n, 1.5, 2.5)` emitted `movsd` into `xmm0`/`xmm1` and `movb $2, %al` before calling `vsum`.
- **AArch64:** variadic arguments use the same parameter-passing rules as named arguments; there is no x86-style `%al` count. The callee spills the argument registers into a register save area as defined by the AAPCS64 `va_list` layout. C default argument promotions still apply (for example `float` becomes `double`).
- **RISC-V:** variadic arguments follow the *integer* calling convention even in the hardware FP ABI; floating-point variadic arguments are passed in integer registers (on hard-float targets), not `fa` registers. Verified with Clang: `vsum(n, 1.5, 2.5)` put `n` in `a0` and the two double bit patterns in `a1`/`a2`. Variadic values also use memory-layout ordering in aligned register pairs; on big-endian this differs from named-scalar significance ordering.

Consequences for bindings and handwritten calls: always declare variadic functions with the correct prototype (no unprototyped `()` declarations for C), apply default promotions, and never call a variadic function through a function pointer with the wrong signature. `va_list` is not portable across architectures or compilers; use `va_start`/`va_arg`/`va_end`, and pass `va_list` only by the rules of the target libc (some architectures use an array type, others a pointer).

## 5. Stack, frames and unwinding

- **Stack growth:** all three ABIs grow the stack downward. At a public call boundary the stack must satisfy the alignment above; callers may allocate padding to satisfy it.
- **Stack frame:** AArch64 and RISC-V conventionally link frames with a saved frame pointer/link register pair; x86-64 optionally uses `rbp` as frame pointer, and omitting it is common. AArch64 `x29`/`x30` and RISC-V `s0`/`ra` frame records make stack walking simple when `-fno-omit-frame-pointer` is used.
- **Unwind metadata:** DWARF CFI in `.eh_frame` (with `.debug_frame` when not stripped) is what exceptions, `pthread_cancel`, debuggers and crash tools use for asynchronous unwinding. On RISC-V/AArch64 the frame record convention is a fast path, but CFI is the complete description; `readelf --debug-dump=frames` shows the CFI program. Signals and kernel entry frames are described by the kernel's own frame layouts, not the userspace `.eh_frame`.
- **x86-64 red zone:** the 128 bytes below `rsp` are reserved and signal/interrupt handlers must not clobber them; leaf functions can use this area without adjusting `rsp`. Do not port that assumption to AArch64 or RISC-V, where no red zone is defined.
- **Hardening interaction:** IBT/SHSTK on x86-64, BTI/PAC/GCS on AArch64 and RISC-V ISA extensions affect function entry/return expectations; see [[elf_hardening]]. Unwinding through hand-written assembly needs matching CFI annotations (`.cfi_startproc`/`.cfi_endproc`, `.cfi_def_cfa_offset`, etc.) or debuggers and exception unwinders will misread the stack.

## 6. Thread pointer and TLS ABI

The thread pointer is part of the psABI and is set up by the kernel/libc when a thread is created:

| Target | Thread pointer | Kernel/userspace setup |
|---|---|---|
| x86-64 | `%fs` base | kernel per-thread FS base; userspace/libc uses `arch_prctl(ARCH_SET_FS, ...)` at startup; `CLONE_SETTLS` sets it for new threads |
| AArch64 | `tpidr_el0` | kernel sets TPIDR_EL0 for new threads (`CLONE_SETTLS`); libc owns TLS/TCB layout |
| RISC-V | `tp` (`x4`) | thread pointer register, unallocatable; kernel sets it for new threads |

TLS access models are compiler/linker contracts: local-exec, initial-exec, general-dynamic and local-dynamic generate different code sequences (`%fs:offset`, GOT/TLS descriptors, `__tls_get_addr`), and static TLS offsets belong to the libc/loader layout, not to a portable ABI guarantee. Use the language's `_Thread_local`/`__thread` and the target toolchain; do not hand-code negative/positive TCB offsets or assume `tp` layout across libc/musl/glibc. See [[clone_tls_rseq]] for `CLONE_SETTLS` and per-architecture thread-pointer behavior, and [[elf_loader]]/[[vdso]] for startup state and auxv.

## 7. Syscall boundary is not the function ABI

Syscalls use the architecture's trap instruction and a separate register convention:

| Target | Trap | Syscall number | Arguments | Return |
|---|---|---|---|---|
| x86-64 | `syscall` | `rax` | `rdi, rsi, rdx, r10, r8, r9` | `rax`; `syscall` clobbers `rcx`/`r11` |
| AArch64 | `svc #0` | `x8` | `x0`–`x5` | `x0` |
| RISC-V | `ecall` | `a7` | `a0`–`a5` | `a0` |

The kernel returns `-errno` (negative values in `[-4095, -1]`) in the return register; libc translates that into `-1` plus `errno`. Syscall arguments are not passed on the stack, no red zone/frame layout is shared with C calls, and the syscall instruction may clobber registers differently (`rcx`/`r11` on x86-64). Signal delivery builds a kernel-defined signal frame and restores registers on `rt_sigreturn`; see [[syscalls]], [[signal_abi]] and [[clone_tls_rseq]].

## 8. Practical verification

A minimal C file is enough to inspect an ABI with a cross-target compiler:

```c
struct small { long a; long b; };
struct big   { long a; long b; long c; };

long sum6(long a, long b, long c, long d, long e, long f, long g);
long sum6(long a, long b, long c, long d, long e, long f, long g)
{
    return a + b + c + d + e + f + g;
}

struct small ret_small(long x);
struct small ret_small(long x) { struct small s = { x, x + 1 }; return s; }

struct big ret_big(long x);
struct big ret_big(long x) { struct big s = { x, x + 1, x + 2 }; return s; }

double add2(double a, double b, double c);
double add2(double a, double b, double c) { return a + b + c; }
```

```bash
for t in x86_64-linux-gnu aarch64-linux-gnu riscv64-linux-gnu; do
  clang --target="$t" -O1 -S -o "abi-$t.s" abi.c
done
sed -n '/^sum6:/,/^\.Lfunc_end0/p' abi-x86_64-linux-gnu.s
sed -n '/^ret_big:/,/^\.Lfunc_end/p' abi-aarch64-linux-gnu.s
head -40 abi-riscv64-linux-gnu.s
```

The compiled output confirms the table above: x86-64 spills the seventh integer argument to `8(%rsp)` (the first stack slot after the return address), AArch64 uses `x0`–`x6` for seven integer arguments, and RISC-V uses `a0`–`a6`; large returns use a hidden pointer (`rdi`, `x8`, `a0` respectively); `double` arguments use `xmm0`–`xmm2`, `d0`–`d2`, `fa0`–`fa2`.

## 9. Pitfalls

- **Mixing up syscall and function ABIs:** x86-64 syscall argument 4 is `r10`, not `rcx`; `syscall` clobbers `rcx`/`r11`. Do not reuse C calling-convention assumptions for raw syscall stubs.
- **Assuming a red zone everywhere:** x86-64's 128-byte red zone is architecture-specific; AArch64/RISC-V code must not write below `sp` expecting it to survive signals/calls.
- **Stack alignment:** callbacks into C from assembly or JITs must align the stack at the call boundary (16 bytes on all three); misalignment breaks SSE/`movaps`, varargs, or sanitizer checks.
- **Aggregate ABI changes:** adding a field to a struct passed/returned by value can move it from registers to memory (`>16 bytes` on x86-64, `>2×XLEN` on RISC-V, `>16 bytes` on AArch64), silently breaking separately compiled callers. Treat exported C structs passed by value as ABI.
- **Variadic float promotion:** passing `float` to a variadic function without the default promotion to `double`, or using a wrong prototype, corrupts x86-64's `%al`/vector register interpretation and RISC-V's integer-register variadic layout.
- **RISC-V hard-float vs soft-float/ABI variants:** `lp64d`/`ilp32d` and `lp64`/`ilp32` are different ABIs; a library compiled for a different float ABI cannot be linked/called safely. On RV32, `XLEN=32` changes pair/aggregate thresholds.
- **AArch64 HFA/HVA and SVE/SME:** HFA/HVA classification and scalable-vector state are part of the ABI; passing a struct that looks like floats but is not an HFA, or ignoring SVE/SME register state, breaks calls. Only the low 64 bits of `v8`–`v15` are callee-saved.
- **x86-64 `xmm`/x87 state:** `%al` is an upper bound for variadic vector register count; `MXCSR` control vs status bits and x87 control word have partial preservation rules. Hand-written asm that ignores them can change rounding/exception behavior for callers.
- **TLS assumptions:** thread pointer setup/layout belongs to libc and kernel; using raw `%fs`/`tpidr_el0`/`tp` offsets across libc implementations or link modes breaks TLS. Use `_Thread_local` and compiler TLS access.
- **Missing CFI:** hand-written assembly without `.cfi_*` directives produces broken backtraces and can break C++ exceptions, `pthread_cancel` and profiling. Do not strip `.eh_frame` from binaries that need unwinding.
- **Assuming C++/language ABI equals C ABI:** name mangling, non-trivial object passing, exceptions, RTTI and calling conventions for C++ types have extra rules; expose stable boundaries with `extern "C"` and plain C types.

## Sources

- System V Application Binary Interface, AMD64 Architecture Processor Supplement (x86-64 psABI): <https://gitlab.com/x86-psABIs/x86-64-ABI>
- Arm, *Procedure Call Standard for the Arm 64-bit Architecture (AArch64)* (AAPCS64): <https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst>
- RISC-V International, *RISC-V Calling Conventions* (psABI): <https://github.com/riscv-non-isa/riscv-elf-psabi-doc/blob/main/riscv-cc.adoc>
- `syscall(2)` — architecture syscall calling conventions: <https://man7.org/linux/man-pages/man2/syscall.2.html>
- Linux kernel documentation, *Linux-specific ELF idiosyncrasies*: <https://docs.kernel.org/userspace-api/ELF.html>
- Local verification: Clang 23.1.4 cross-target `-O1 -S` for `x86_64-linux-gnu`, `aarch64-linux-gnu`, `riscv64-linux-gnu`; host Linux 7.2.9 x86-64.
- Kernel-related ABI background: `include/uapi/asm-generic/`, `arch/x86/include/uapi/asm/`, `arch/arm64/include/uapi/asm/`, `arch/riscv/include/uapi/asm/`; see [[abi]] and [[uapi]].

## Related

- [[abi]] — ABI vs API, ELF, struct layout and symbol versioning
- [[syscalls]] — kernel syscall boundary and architecture syscall conventions
- [[clone_tls_rseq]] — thread creation, TLS bases and `CLONE_SETTLS`
- [[signal_abi]] — register/context state saved and restored by signal delivery
- [[elf_hardening]] — IBT/SHSTK, BTI/PAC/GCS and GNU property notes
- [[elf_loader]] — process startup stack, auxiliary vector and ELF loading
- [[vdso]] — kernel-mapped user code and symbol versions at runtime
- [[arm_memory_model]] — AArch64 memory model, permissions and feature context
- [[riscv_isa_base]] — RISC-V base ISA, registers and privilege model
- [[types_and_operators]] — C integer widths, promotions and representation
