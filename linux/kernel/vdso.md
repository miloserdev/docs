---
aliases:
- vDSO
- vvar
- vsyscall
- virtual dynamic shared object
- vDSO ABI
tags:
  - linux
  - kernel
  - vdso
  - abi
  - syscalls
  - timekeeping
  - cheatsheet
---

# vDSO, vvar and vsyscall: kernel code mapped into userspace

> The vDSO is a small ELF image the kernel maps into every process so libc can answer hot syscalls such as clock_gettime() with ordinary userspace code and read-only kernel data

## 1. Why vDSO exists

Some syscalls are called constantly (time queries, `gettimeofday()`, `getcpu()`, `time()`, architecture signal-return helpers). Entering the kernel costs a privilege transition and context-switch overhead. For read-only data such as the current time, the kernel can instead:

1. map a small ELF shared object — the **vDSO** (virtual dynamic shared object) — into the process's address space;
2. map a read-only data page — **vvar** — containing the timekeeping values;
3. let libc call functions in the vDSO, which read vvar and compute the result without a syscall.

The vDSO is mapped by the architecture's exec/setup path, randomized like other mappings, and announced to userspace in the auxiliary vector as `AT_SYSINFO_EHDR`. Applications normally use libc wrappers (`clock_gettime()`, `gettimeofday()`, etc.); the C library locates the vDSO, checks symbol versions, falls back to the real syscall when a clock/function is unsupported, and caches the decision.

The vDSO chosen depends on the **userspace ABI**, not the kernel ABI: a 32-bit process gets the 32-bit vDSO even on a 64-bit kernel, and `vdso(7)` lists per-architecture symbol names and versions.

## 2. Memory layout: `[vdso]`, `[vvar]`, `[vsyscall]`

On a typical x86-64 process, `/proc/self/maps` shows:

```text
7f...000-7f...000 r--p 00000000 00:00 0   [vvar]
7f...000-7f...000 r--p 00000000 00:00 0   [vvar_vclock]
7f...000-7f...000 r-xp 00000000 00:00 0   [vdso]
ffffffffff600000-ffffffffff601000 --xp 00000000 00:00 0 [vsyscall]
```

| Mapping | Role |
|---|---|
| `[vdso]` | Executable ELF image with versioned symbols (`linux-vdso.so.1` on x86-64/aarch64/riscv; `linux-gate.so.1` on i386, etc.) |
| `[vvar]` | Read-only data page(s) with timekeeping state read by the vDSO |
| `[vvar_vclock]` | Additional vvar mapping present on some kernels/architectures (for example for time-namespace/clock data) |
| `[vsyscall]` | x86-64 legacy fixed-address page; deprecated compatibility mechanism, not the modern vDSO |

The exact address is randomized per exec; never hardcode it. Read-only mappings are part of the process's address space even though the code is supplied by the kernel.

## 3. Symbols and versions

The vDSO is a real ELF shared object with GNU symbol versioning. `vdso(7)` gives the architecture tables; x86-64 exports:

| Symbol | Version |
|---|---|
| `__vdso_clock_gettime` | `LINUX_2.6` |
| `__vdso_getcpu` | `LINUX_2.6` |
| `__vdso_gettimeofday` | `LINUX_2.6` |
| `__vdso_time` | `LINUX_2.6` |

aarch64 uses `__kernel_rt_sigreturn`, `__kernel_gettimeofday`, `__kernel_clock_gettime`, `__kernel_clock_getres` with version `LINUX_2.6.39`; RISC-V exports `__vdso_gettimeofday`, `__vdso_clock_gettime`, `__vdso_clock_getres`, `__vdso_getcpu`, `__vdso_rt_sigreturn`, `__vdso_flush_icache` with version `LINUX_4.15`. i386 and some other architectures also provide `__vdso_time` or legacy `__kernel_*` entries.

Rules:

- Always look up the symbol **with its version** (`LINUX_2.6`, `LINUX_2.6.39`, ...); the same name with a different version can have a different signature/ABI.
- Prefixes (`__vdso_`, `__kernel_`) and exact names are architecture-specific; do not hardcode the address, mapping name or symbol list.
- x86-64 also exports unprefixed aliases for compatibility; `vdso(7)` says to use the `__vdso_` names.
- New functionality is added as new symbols or new symbol versions; the C library probes at runtime and falls back to a syscall if the symbol/version or clock is unavailable.
- The vDSO image carries an ELF header and dynamic symbol table; the base comes from `AT_SYSINFO_EHDR` (read with `getauxval(3)` or seen in `LD_SHOW_AUXV=1`).

## 4. How a vDSO call actually works

```mermaid
flowchart LR
  app["application calls<br/>clock_gettime()"] --> libc["libc wrapper"]
  libc --> vdso["vDSO code in [vdso]<br/>userspace execution"]
  vdso --> vvar["read [vvar] data"]
  vvar --> seq{"seqlock read<br/>consistent?"}
  seq -->|yes| done["compute result in userspace<br/>return"]
  seq -->|"no / clock unsupported"| syscallfallback["fallback syscall<br/>clock_gettime"]
  syscallfallback --> kernel["kernel timekeeping"]
```

For time functions the kernel maintains the vvar data while timers/clock updates happen. The vDSO reads a sequence counter before and after copying the data; if the counter changes (a concurrent update), it retries and may fall back to the syscall. This is why vDSO results remain correct without taking a lock in userspace.

The kernel's `arch_setup_additional_pages()`-style exec hook maps the vDSO/vvar pages; `AT_SYSINFO_EHDR` communicates the image base to the dynamic loader. The ELF loader side of this is covered in [[elf_loader]].

## 5. Tracing, seccomp and security

- **strace:** calls satisfied by the vDSO do not enter the kernel, so `strace` does not show them. `strace` shows the fallback syscall when the vDSO path is unavailable or unsupported.
- **seccomp:** seccomp filters run at syscall entry. A vDSO call made entirely in userspace never triggers a seccomp check; only a fallback syscall does. This is an important difference when evaluating "block clock_gettime" policies.
- **ptrace:** a tracer sees syscall entry/exit only for real syscalls, not for vDSO fast paths; debuggers may see vDSO symbols via the process's ELF mappings.
- **Address randomization:** the vDSO is mapped at a randomized address to make return-oriented attacks harder; symbols must be resolved from `AT_SYSINFO_EHDR`, not from a fixed address.
- **No kernel privilege:** vDSO code executes with the process's own privileges; it only reads mapped kernel-provided data and performs arithmetic. It cannot perform privileged operations without falling back to a syscall.
- **`vsyscall` legacy:** x86-64's fixed `[vsyscall]` page predates the ELF vDSO; old binaries may call it, kernels can emulate it, and new code must not depend on it. `AT_SYSINFO` is a legacy auxiliary tag for the old vsyscall entry; `AT_SYSINFO_EHDR` is the current one.
- **Time namespaces:** when time namespaces are in use, the kernel ensures the vvar data seen by a process reflects its namespace; the vDSO ABI itself does not expose raw kernel addresses.

## 6. Inspecting on a real system

```bash
# mapping presence and permissions
cat /proc/self/maps | grep -E 'vdso|vvar|vsyscall'

# auxiliary vector: AT_SYSINFO_EHDR is the vDSO base
LD_SHOW_AUXV=1 /bin/true | grep -E 'AT_SYSINFO_EHDR|AT_SYSINFO|AT_HWCAP|AT_PAGESZ'

# small getauxval probe
cat > /tmp/au.c <<'EOF'
#include <stdio.h>
#include <sys/auxv.h>
int main(void) {
    printf("vDSO=%#lx hwcap=%#lx page=%#lx\n",
           getauxval(AT_SYSINFO_EHDR), getauxval(AT_HWCAP),
           getauxval(AT_PAGESZ));
    return 0;
}
EOF
cc -Wall -Wextra -o /tmp/au /tmp/au.c && /tmp/au
```

On the authoring system `LD_SHOW_AUXV=1 /bin/true` reported an `AT_SYSINFO_EHDR` pointer and `/proc/self/maps` showed `[vvar]`, `[vvar_vclock]`, `[vdso]`, and `[vsyscall]`; the exact set varies by architecture/kernel configuration.

To inspect vDSO symbols for a running process, read its ELF image with gdb/eu-readelf via the mapping or a core dump; calling vDSO functions directly is discouraged unless you are writing a C library or tracing tool. Use the libc API in normal code.

## 7. Pitfalls

- **Calling vDSO symbols directly:** they are internal kernel/libc ABI; use `clock_gettime()`, `gettimeofday()`, `getcpu()`, etc. Direct calls bypass libc's fallback and ABI handling.
- **Hardcoding addresses or symbol names:** ASLR changes the base per exec; names and versions differ across architectures (`__vdso_` vs `__kernel_`, `LINUX_2.6` vs `LINUX_2.6.39` vs `LINUX_4.15`).
- **Ignoring symbol versions:** resolving by name without the GNU version can bind to an incompatible variant; always include the expected version.
- **Expecting strace/seccomp to see time calls:** vDSO calls are userspace code; only syscall fallbacks appear to tracing/seccomp.
- **Assuming vDSO always supports every clock or function:** unsupported clocks or missing symbols fall back to syscalls; libc handles this, hand-written code must too.
- **Confusing `vsyscall` with vDSO:** the legacy fixed x86-64 page is not the current mechanism; do not use `AT_SYSINFO` as the primary pointer.
- **Writing to vvar mappings:** they are read-only by design; attempts to modify them fail (or violate process expectations); code must treat them as immutable kernel data.
- **Assuming vDSO is portable:** it is architecture-specific and user-ABI-specific; a 32-bit process gets a different vDSO from a 64-bit process on the same kernel.
- **Using vDSO addresses across exec/fork:** the mapping and base are process-specific; re-read `AT_SYSINFO_EHDR` after exec.

## Sources

- `vdso(7)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man7/vdso.7.html>
- `execve(2)` — auxiliary vector construction and exec behavior: <https://man7.org/linux/man-pages/man2/execve.2.html>
- Linux kernel docs, *Linux-specific ELF idiosyncrasies*: <https://docs.kernel.org/userspace-api/ELF.html>
- Kernel source and ABI notes referenced by `vdso(7)`: `Documentation/ABI/stable/vdso`, `Documentation/vDSO/*`, `arch/x86/entry/vdso/` (and equivalents under `arch/`).
- Local verification: `/proc/self/maps`, `LD_SHOW_AUXV=1 /bin/true`, `/usr/include/linux/auxvec.h` on Linux 7.2.9; `vdso(7)` fetched on 2026-12-22.

## Related

- [[elf_loader]] — exec mapping, `AT_SYSINFO_EHDR`, auxiliary vector and ELF interpreters
- [[abi]] — calling conventions, symbol versions and the ELF ABI
- [[uapi]] — syscall/userspace interface rules and symbol-versioned evolution
- [[syscalls]] — syscall entry and the fallback path when vDSO cannot answer
- [[kernel_timers]] — timekeeping, hrtimers and timer data behind clock reads
- [[processes_scheduling]] — per-process address space and mappings created at exec
- [[fd_and_poll]] — process file descriptors and memory-mapped objects
- [[futex_abi]] — robust-futex unlock fast path and futex syscall ABI
- [[signal_abi]] — `__kernel_rt_sigreturn` signal restorer on some architectures
