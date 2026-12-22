---
aliases:
- ELF hardening
- PT_GNU_PROPERTY
- PT_GNU_STACK
- PT_GNU_RELRO
- GNU property notes
- CET IBT SHSTK
- BTI PAC
tags:
  - linux
  - kernel
  - elf
  - hardening
  - abi
  - security
  - cheatsheet
---

# ELF hardening: program headers and GNU property notes

> Before the first instruction runs, the ELF loader decides stack executability and records the image's ABI features; `PT_GNU_STACK`, `PT_GNU_RELRO`, `PT_GNU_PROPERTY` and `.note.gnu.property` are the machine-readable contract between toolchain, kernel and dynamic loader

## 1. Where hardening lives in an ELF file

An ELF executable or shared object carries several layers of information that affect security and compatibility:

| Mechanism | ELF structure | Who consumes it |
|---|---|---|
| Non-executable stack (NX) | `PT_GNU_STACK` program header | Kernel at `execve` |
| Read-only relocations | `PT_GNU_RELRO` segment + dynamic tags | Dynamic loader / runtime relocation |
| Target feature declarations (IBT, SHSTK, BTI, PAC, GCS, ISA) | `PT_GNU_PROPERTY` + `.note.gnu.property` (`NT_GNU_PROPERTY_TYPE_0`) | Kernel at exec, dynamic loader, link editor, tools |
| PIE / ASLR capability | ELF type `ET_DYN` + `PT_INTERP`/`PT_DYNAMIC` | Kernel/loader |
| Build identity | `.note.gnu.build-id` (`NT_GNU_BUILD_ID`) | Debuggers, package tooling (not a security boundary) |
| ABI tag | `.note.ABI-tag` (`NT_GNU_ABI_TAG`) | Compatibility checks; not hardening |
| Stack protector/FORTIFY/CFI | Compiled code, symbols and runtime calls | Application/libc; not expressed as an ELF hardening segment |

`readelf` or `eu-readelf` makes these visible without running the program. The kernel-side ELF loader behavior for `PT_INTERP`, `PT_GNU_STACK` and `PT_GNU_PROPERTY` is documented in the kernel's *Linux-specific ELF idiosyncrasies* page; see [[elf_loader]] for the full exec flow.

```mermaid
flowchart LR
  exec["execve / ELF load"] --> ph["read program headers"]
  ph --> stack["PT_GNU_STACK<br/>stack executable permission"]
  ph --> prop["PT_GNU_PROPERTY<br/>feature notes"]
  ph --> relro["PT_GNU_RELRO"]
  prop --> kernel["kernel enables supported<br/>arch features if allowed"]
  stack --> maps["map stack with NX/rwx"]
  relro --> loader["dynamic loader / runtime<br/>mprotect read-only after relocations"]
  loader --> run["program runs"]
  kernel --> run
  maps --> run
```

## 2. `PT_GNU_STACK`: stack executability

`PT_GNU_STACK` (`0x6474e551`) is a program header with zero file size whose flags tell the kernel whether the process stack may execute.

- `RW` — stack is non-executable (NX). Modern toolchains emit this by default on architectures with NX support.
- `RWE` — stack is executable; a security regression unless the program genuinely needs executable stack trampolines.
- The kernel uses the **last** `PT_GNU_STACK` header when multiple are present (since Linux 2.6.6); other ones are ignored.
- Absence of a header has historically meant executable stack on some architectures; compile/link with `-z noexecstack` and verify with `readelf -lW`.

```bash
# show stack permission and RELRO/property segments
readelf -lW ./prog | grep -E 'GNU_STACK|GNU_RELRO|GNU_PROPERTY'

# force non-executable stack (linker)
cc -Wl,-z,noexecstack -o prog prog.c

# force executable stack (only when required; avoid in new code)
cc -Wl,-z,execstack -o prog prog.c
```

A local GCC 16.2 build with `-Wl,-z,noexecstack` produced:

```text
GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW 0x10
```

while `-Wl,-z,execstack` produced `RWE`. The permission is visible as the last column of the `GNU_STACK` line in `readelf -l`.

## 3. `PT_GNU_RELRO`: read-only after relocation

`PT_GNU_RELRO` (`0x6474e552`) marks the portion of the loadable image that contains relocation-dependent data (for example parts of the GOT, `.data.rel.ro`, init arrays). In a RELRO-enabled binary:

- the kernel maps the region initially writable through the covering `PT_LOAD` segment;
- after relocations are processed, the dynamic loader calls `mprotect()` on the RELRO range to make it read-only (glibc's `_dl_protect_relro()` path);
- a program that later tries to write the protected range gets `SIGSEGV`.

Linking options and their effect:

| Option | Effect |
|---|---|
| `-z relro` | Emit `PT_GNU_RELRO`; protect the region after relocation |
| `-z norelro` | Disable `PT_GNU_RELRO` |
| `-z now` | Bind all symbols eagerly at load time; makes full RELRO possible (GOT/PLT read-only) |
| `-z lazy` | Lazy binding; GOT entries may remain writable until resolved, so RELRO is partial |

The common hardening combination is `-Wl,-z,relro,-z,now` (often the default on hardened distributions). Check it with `readelf -lW` for `GNU_RELRO` and `readelf -dW` for `BIND_NOW`/`FLAGS`/`FLAGS_1`:

```bash
readelf -lW ./prog | grep GNU_RELRO
readelf -dW ./prog | grep -E 'BIND_NOW|FLAGS|FLAGS_1'
```

RELRO is not a sandbox: it protects specific relocation-related data, not the heap, stack, writable `.data` or arbitrary pointers.

## 4. `PT_GNU_PROPERTY` and `.note.gnu.property`

`PT_GNU_PROPERTY` (`0x6474e553`) points to a GNU property note section, typically `.note.gnu.property`, whose notes have owner `GNU` and type `NT_GNU_PROPERTY_TYPE_0` (5). The note encodes typed, aligned property records (type, length, data). The kernel and dynamic loader read these properties to learn what the object requires or supports and to enable architecture features.

### Which header is authoritative

The kernel's ELF documentation states:

- the **first** `PT_INTERP` header is used to locate the interpreter (other `PT_INTERP` headers are ignored since Linux 2.4.11);
- the **last** `PT_GNU_STACK` header defines userspace stack executability (since Linux 2.6.6);
- the **interpreter's last** `PT_GNU_PROPERTY` header is used (since Linux 5.8); if the interpreter has none, the **executable's last** `PT_GNU_PROPERTY` is used; other `PT_GNU_PROPERTY` headers are ignored.

The interpreter priority matters: the dynamic loader must also carry compatible properties, otherwise the program's notes alone may not enable a feature.

### Common GNU property bits

From `/usr/include/elf.h` on the authoring system:

| Property | Constant | Bits |
|---|---|---|
| x86 feature AND | `GNU_PROPERTY_X86_FEATURE_1_AND` (`0xc0000002`) | `GNU_PROPERTY_X86_FEATURE_1_IBT` (1<<0), `GNU_PROPERTY_X86_FEATURE_1_SHSTK` (1<<1) |
| x86 ISA needed | `GNU_PROPERTY_X86_ISA_1_NEEDED` (`0xc0008002`) | `BASELINE` (1<<0), `V2` (1<<1), `V3` (1<<2), `V4` (1<<3) |
| x86 ISA used | `GNU_PROPERTY_X86_ISA_1_USED` (`0xc0010002`) | same ISA level bits |
| AArch64 feature AND | `GNU_PROPERTY_AARCH64_FEATURE_1_AND` (`0xc0000000`) | `GNU_PROPERTY_AARCH64_FEATURE_1_BTI` (1<<0), `PAC` (1<<1), `GCS` (1<<2) |
| Generic | `GNU_PROPERTY_STACK_SIZE` (1), `GNU_PROPERTY_NO_COPY_ON_PROTECTED` (2), `GNU_PROPERTY_1_NEEDED` | object size/copy-relocation/needed properties |

### x86-64: IBT and SHSTK

- **IBT** (Indirect Branch Tracking) requires indirect branch targets to begin with an ENDBR instruction; the compiler emits them with `-fcf-protection=branch`/`full` and declares `GNU_PROPERTY_X86_FEATURE_1_IBT` in the property note.
- **SHSTK** (Shadow Stack) protects return addresses with a hardware shadow stack; the compiler emits the property bit with `-fcf-protection=return`/`full`, and the kernel/CPU/loader must support and enable user shadow stack.
- `-fcf-protection=full` enables both branches and returns; `-fcf-protection=none` disables CET code generation.

A local GCC 16.2 compile with `-fcf-protection=full` produced:

```text
$ readelf -n /tmp/hard2
Displaying notes found in: .note.gnu.property
  Owner                Data size  Description
  GNU                  0x00000040 NT_GNU_PROPERTY_TYPE_0
      Properties: x86 feature: IBT, SHSTK
        x86 ISA needed: x86-64-baseline
        x86 feature used: x86
        x86 ISA used: x86-64-baseline
```

A build without `-fcf-protection` had the same `GNU_PROPERTY` segment but no `x86 feature: IBT, SHSTK` bits. The property records a declaration of compatibility; it does not force the kernel, CPU or loader to enable CET if any layer lacks support.

### AArch64: BTI, PAC, GCS

- **BTI** (Branch Target Identification) is indicated by `GNU_PROPERTY_AARCH64_FEATURE_1_BTI` (bit 0); toolchains commonly emit it with `-mbranch-protection=standard` or `-mbranch-protection=bti`.
- **PAC** (Pointer Authentication) is indicated by bit 1 (`GNU_PROPERTY_AARCH64_FEATURE_1_PAC`) when using PAC return/pointer signing.
- **GCS** (Guarded Control Stack) is indicated by bit 2 (`GNU_PROPERTY_AARCH64_FEATURE_1_GCS`) in newer toolchains/kernels.
- The linker merges GNU property notes from relocatable objects; an object compiled without the property can clear an `AND` feature for the final binary.

### Build ID and ABI tag

- `.note.gnu.build-id` with `NT_GNU_BUILD_ID` stores a unique build identifier; it links a binary to debuginfo packages/core dumps and is not a security control. `readelf -n` shows it.
- `.note.ABI-tag` with `NT_GNU_ABI_TAG` records the target OS/ABI version (for example Linux ABI 4.4.0 in the local test). It is used by loaders/runtime for compatibility decisions and is not a hardening property.

## 5. Hardening audit workflow

```bash
# 1. ELF type: PIE/shared (ET_DYN) vs fixed executable (ET_EXEC)
readelf -hW ./prog | grep -E 'Type:|Machine:|Entry'

# 2. stack NX, RELRO, GNU property presence, interpreter
readelf -lW ./prog | grep -E 'INTERP|GNU_STACK|GNU_RELRO|GNU_PROPERTY'

# 3. property notes, build-id, ABI tag
readelf -nW ./prog

# 4. eager binding / dynamic flags
readelf -dW ./prog | grep -E 'BIND_NOW|FLAGS|FLAGS_1|SONAME|NEEDED'

# 5. dynamic symbols and required versions
readelf --dyn-syms -W ./prog | head
readelf -V ./prog

# 6. optional: endbr64 presence in disassembly on x86-64
objdump -d ./prog | grep -c endbr64
```

A hardened build usually has:

- `GNU_STACK` flags `RW` (no execute);
- `GNU_RELRO` present and `BIND_NOW` set for full RELRO;
- `GNU_PROPERTY` notes matching the target features (IBT/SHSTK on x86-64, BTI/PAC on AArch64) and applied consistently to the interpreter and all linked objects;
- `ET_DYN` for PIE executables;
- no unexpected executable stack or missing property note in hand-written assembly objects.

For a CI check, assert the expected segments/notes on the final binary and on the linked shared libraries; also check `readelf -n` on the dynamic interpreter (`/lib64/ld-linux-x86-64.so.2` or the target loader), because the kernel uses the interpreter's `PT_GNU_PROPERTY` when present.

## 6. Pitfalls

- **Assuming `PT_GNU_PROPERTY` enforces hardening:** the note declares features/capabilities. Enforcement depends on CPU support, kernel configuration, dynamic loader support and the program actually using the instructions. A binary can advertise IBT/SHSTK/BTI while running on a system that does not enable it.
- **Ignoring the interpreter's properties:** the kernel prefers the interpreter's last `PT_GNU_PROPERTY`; a loader built without the feature bits can mask the executable's note.
- **Executable stack from a dependency:** a single object built without `-z noexecstack` (including hand-written assembly or old libraries) can request `RWE` stack for the final binary; check the final ELF, not only one source file.
- **Partial RELRO:** without `-z now`, lazy binding can leave GOT entries writable; `PT_GNU_RELRO` presence alone does not mean full RELRO.
- **Multiple program headers:** only the first `PT_INTERP`, last `PT_GNU_STACK` and (for interpreter/executable) last `PT_GNU_PROPERTY` are used; duplicate/patchy headers can surprise tooling.
- **Mixing CET-aware and unaware objects:** an object without property notes can drop `AND` feature bits during link; inspect the final binary and the loader.
- **Architecture mismatch:** x86 property records (`0xc0000002` etc.) are meaningless on AArch64 and vice versa; always check ELF machine/class first.
- **Treating RELRO as full memory protection:** `.data`, heap, stack and JIT pages remain writable by design; RELRO only covers the relocation area.
- **Confusing build-id with security:** build-id is an identifier for debug/symbol matching, not a signature or integrity proof; use module signing/IMA/secure boot for trust.
- **Stripping or rewriting ELF sections blindly:** removing/altering notes or segments can change hardening and compatibility behavior; test the final artifact rather than only the pre-link objects.
- **Stack protector and FORTIFY expectations:** `-fstack-protector-strong`/`-D_FORTIFY_SOURCE` are compile/runtime mitigations not visible as `PT_GNU_*` segments; audit them through symbols/disassembly/hardening tools, not only `readelf -l`.

## Sources

- Linux kernel documentation, *Linux-specific ELF idiosyncrasies* (`PT_INTERP`, `PT_GNU_STACK`, `PT_GNU_PROPERTY`): <https://docs.kernel.org/userspace-api/ELF.html>
- `elf(5)` — ELF format and program headers: <https://man7.org/linux/man-pages/man5/elf.5.html>
- Local `/usr/include/elf.h` — `PT_GNU_*`, `GNU_PROPERTY_*`, `NT_GNU_PROPERTY_TYPE_0` constants.
- Local verification with GCC 16.2.1 and GNU ld/binutils 2.47: `readelf -lW`, `readelf -nW`, `readelf -dW` on binaries built with `-fcf-protection=full`, `-Wl,-z,relro,-z,now`, `-Wl,-z,noexecstack` and with `-fcf-protection=none`, `-Wl,-z,execstack`; `eu-readelf` available; docs consulted on 2026-12-22.
- Kernel source paths: `fs/binfmt_elf.c`, `arch/x86/include/asm/elf.h`, `arch/arm64/include/asm/elf.h` (architecture-specific ELF property handling).

## Related

- [[elf_loader]] — `execve`, `PT_INTERP`, `PT_GNU_STACK`/`PT_GNU_PROPERTY`, auxv and binfmt handling
- [[trusted_boot]] — firmware Secure Boot, kernel lockdown, keyrings, module signing and IMA/EVM trust chain
- [[abi]] — ELF ABI, program headers, symbol versions and calling conventions
- [[uapi]] — userspace-kernel ABI rules and the boundary between source and binary contracts
- [[vdso]] — kernel-provided ELF image mapped into userspace at exec
- [[arm_memory_model]] — Arm memory model, permissions and executable-memory concepts behind BTI/PXN/UXN
- [[arm_pipeline]] — Arm64 branch protection (BTI/PAC) and core features
- [[riscv_memory_model]] — RISC-V memory protections and ISA/ABI context
- [[debugging_kernel]] — build-id, debug info and kernel-side debugging tools
