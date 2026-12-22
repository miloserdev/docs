---
aliases:
- ELF loader
- execve
- binfmt_elf
- binfmt_misc
- auxiliary vector
- exec ABI
tags:
  - linux
  - kernel
  - elf
  - exec
  - abi
  - binfmt
  - cheatsheet
---

# ELF loader and execve(): building a process image

> execve() keeps the process but replaces its address space and registers: the kernel picks a binfmt handler, maps the ELF image and its interpreter, builds argv/envp/auxv on the new stack and jumps to the entry point

## 1. What execve() does — and does not do

`execve(path, argv, envp)` replaces the calling process's program image; it does **not** create a new process. The PID, process credentials (except possible setuid/setgid changes), process group/session, open file descriptors without close-on-exec and many other attributes stay. Other threads in the process are destroyed; memory mappings are replaced; caught signals reset to default; `FD_CLOEXEC` descriptors close; the new stack carries `argv`, `envp` and the **auxiliary vector**. On success `execve` never returns; on failure it returns `-1` and sets `errno`.

`execveat()` is the dirfd-relative variant; both enter the same `fs/exec.c` pipeline and try a list of registered binary format handlers.

Common errors at this boundary:

- `ENOEXEC` — no handler recognized the file or the ELF is invalid/wrong architecture;
- `ENOENT` — missing executable or missing `PT_INTERP` loader;
- `ELIBBAD` — interpreter is not a valid ELF image;
- `EACCES` — `noexec` mount, missing execute permission, or bad script interpreter;
- `E2BIG` — argument/environment block exceeds the limit (since 2.6.23 derived from `RLIMIT_STACK`, with a floor of 32 pages and a per-string cap);
- `ETXTBSY` — executable is open for writing.

Scripts (`#!`) and `binfmt_misc` entries are *handlers* in the same mechanism, not separate special cases in user code.

## 2. The binfmt handler chain

The kernel asks registered binary format handlers to load the file. A handler returns `-ENOEXEC` if it does not recognize the format, letting the next handler try; the first that succeeds takes over. Built-in handlers include:

| Handler | File | Recognizes |
|---|---|---|
| ELF | `fs/binfmt_elf.c` | ELF executables and shared objects used as executables |
| Script | `fs/binfmt_script.c` | `#!` interpreter scripts |
| misc | `fs/binfmt_misc.c` | user-registered magic/extension handlers |
| Others | architecture/emulation code | a.out, flat binaries, Java/Mono modules, etc., depending on config |

The handler order and registration can vary with kernel config. `binfmt_misc` explicitly matches **newer entries first** (later registrations take precedence), which matters when two entries overlap.

```mermaid
flowchart TD
  call["execve(path, argv, envp)"] --> open["open executable, read header"]
  open --> walk["try registered binfmt handlers"]
  walk -->|"ELF magic"| elf["binfmt_elf:<br/>validate header, map PT_LOAD"]
  walk -->|"#! line"| script["binfmt_script:<br/>rewrite to interpreter"]
  walk -->|"binfmt_misc match"| misc["binfmt_misc:<br/>interpreter and flags"]
  script --> walk
  misc --> walk
  elf --> interp{"PT_INTERP?"}
  interp -->|yes| loader["map dynamic loader<br/>AT_BASE / AT_ENTRY / AT_PHDR"]
  interp -->|no| stack["build stack: argv, envp, auxv"]
  loader --> stack
  stack --> entry["set registers, jump to entry point"]
  walk -->|"no match"| fail["return -ENOEXEC"]
```

## 3. ELF loading in detail

`binfmt_elf` validates the ELF header (magic, class 32/64, data endianness, version, machine, type `ET_EXEC` or `ET_DYN`), then reads program headers:

- **`PT_LOAD`** segments are mapped at their virtual addresses; `ET_EXEC` uses fixed addresses, `ET_DYN` (PIE/shared library) gets a randomized load base (ASLR) unless disabled by personality/sysctl. File-backed pages map the file; `.bss` beyond the file size is zero-filled.
- **`PT_INTERP`** names the dynamic loader (for example `/lib64/ld-linux-x86-64.so.2`). The kernel uses the **first** `PT_INTERP` header; other `PT_INTERP` headers are ignored since Linux 2.4.11. With an interpreter, the kernel maps both the main executable and the loader, sets up auxv for both, and starts execution at the **interpreter's** entry point, not the main program's. The interpreter then resolves shared libraries and jumps to the main program.
- **`PT_GNU_STACK`** controls whether the userspace stack is executable; the **last** such header is used (since Linux 2.6.6). Other ones are ignored.
- **`PT_GNU_PROPERTY`** carries architecture feature notes (for example CET/IBT properties in the GNU property note). Since Linux 5.8 the interpreter's last `PT_GNU_PROPERTY` is used; if it has none, the executable's last one is used.
- **`PT_DYNAMIC`** is used by the dynamic loader, not by the kernel; the kernel does not resolve `DT_NEEDED` libraries.

For an interpreter-based executable the kernel places these values in the auxiliary vector:

| Auxv entry | Meaning |
|---|---|
| `AT_PHDR` | Address of the main executable's program headers |
| `AT_PHENT`, `AT_PHNUM` | Size and count of program headers |
| `AT_ENTRY` | Entry point of the main executable |
| `AT_BASE` | Load address of the interpreter (dynamic loader) |
| `AT_SYSINFO_EHDR` | Base address of the vDSO ELF image, if present |
| `AT_RANDOM` | Address of 16 random bytes for stack canary/pointer obfuscation |
| `AT_EXECFN` | Filename used to execute the program |
| `AT_PAGESZ`, `AT_CLKTCK` | Page size and clock tick frequency |
| `AT_UID`, `AT_EUID`, `AT_GID`, `AT_EGID` | Real/effective IDs |
| `AT_HWCAP`, `AT_HWCAP2`, `AT_PLATFORM`, `AT_BASE_PLATFORM` | Architecture/CPU capability hints |
| `AT_SECURE` | Nonzero for secure execution (setuid/setgid/capabilities); dynamic loaders use it to sanitize `LD_*` behavior |
| `AT_RSEQ_FEATURE_SIZE`, `AT_RSEQ_ALIGN` | Restartable-sequences ABI hints |

`/usr/include/linux/auxvec.h` defines the numeric constants; `getauxval(3)` reads them from userspace.

```mermaid
flowchart LR
  file["ELF file"] --> phdr["program headers"]
  phdr --> load["PT_LOAD segments<br/>mmap / BSS zero-fill"]
  phdr --> interp["PT_INTERP<br/>dynamic loader"]
  phdr --> stack["PT_GNU_STACK<br/>stack permissions"]
  phdr --> prop["PT_GNU_PROPERTY<br/>CET/feature notes"]
  load --> auxv["auxv: AT_PHDR, AT_ENTRY,<br/>AT_BASE, AT_RANDOM, AT_SYSINFO_EHDR ..."]
  interp --> auxv
  auxv --> entry["interpreter entry<br/>or static executable entry"]
```

### Credentials, `AT_SECURE` and ptrace

- setuid/setgid bits change effective IDs unless `no_new_privs` is set, the mount is `nosuid`, or the process is being ptraced; capabilities are handled similarly.
- File capabilities can grant privileges without setuid; `AT_SECURE` is set when a privilege transition or secure-exec condition applies.
- Scripts (`#!`) have setuid/setgid bits ignored by Linux.
- On a successful `execve` of a ptraced process, the tracer receives `SIGTRAP` after the exec.
- On failure after the point of no return (typically resource exhaustion), the kernel may kill the process rather than returning to the old image; man-pages notes `SIGSEGV`/`SIGKILL` behavior depending on kernel version.

## 4. `#!` scripts

A script starts with:

```text
#!interpreter [optional-arg]
```

The kernel invokes:

```text
interpreter [optional-arg] path arg...
```

where `arg...` are the original `argv[1...]`; the original `argv[0]` is lost. On Linux the entire string after the interpreter path is passed as **one** optional argument, and it may contain spaces (other Unix systems differ). Since Linux 5.1 the line limit is 255 characters (was 127 before). The interpreter may itself be a script, recursively up to four levels (since Linux 2.6.28); exceeding the recursion limit returns `ELOOP` on modern kernels. `optional-arg` should be a single word for portability.

## 5. `binfmt_misc` custom binary formats

`binfmt_misc` lets userspace register a magic-number or extension mapping to an interpreter. Mount and register:

```bash
mount -t binfmt_misc binfmt_misc /proc/sys/fs/binfmt_misc

echo ':DOSWin:M::MZ::/usr/local/bin/wine:' > /proc/sys/fs/binfmt_misc/register
cat /proc/sys/fs/binfmt_misc/DOSWin
echo 0 > /proc/sys/fs/binfmt_misc/DOSWin    # disable this entry
echo -1 > /proc/sys/fs/binfmt_misc/status   # remove all entries
```

Registration string:

```text
:name:type:offset:magic:mask:interpreter:flags
```

- `type` is `M` for magic bytes, `E` for filename extension, or `B` for a BPF-backed handler (`CONFIG_BINFMT_MISC_BPF`); extension matching is case-sensitive.
- `offset` is in bytes; `magic` may contain `\xNN` escapes (NUL bytes stop parsing); the match must lie within the first 128 bytes (`offset + length < 128`).
- `mask` is optional, defaults to all `0xff`.
- the whole registration string is at most 1920 characters; the interpreter path is at most 127 (except BPF handlers may bind interpreter names/paths separately).
- later registered entries are matched first.

Flags (parsed as capital letters):

| Flag | Effect |
|---|---|
| `P` | Preserve original `argv[0]`; interpreter receives binary path separately |
| `O` | Open the binary and pass its fd via `AT_EXECFD` (for non-readable binaries) |
| `C` | Compute credentials from the binary, not the interpreter; implies `O`; dangerous with setuid binaries |
| `F` | Fix/open the interpreter at registration; survives mount namespace/chroot changes |
| `T` | Transparent interpreter: `AT_EXECFD` plus `AT_FLAGS_TRANSPARENT_INTERP`, argv untouched; requires interpreter cooperation |
| `L` | Loader substitution: load the native ELF binary itself and substitute the registered interpreter for `PT_INTERP`; rejects `T`/`P`/`O`/`C` |
| `D` | Create the entry disabled; enable later by writing `1` to its file (used by BPF-bound interpreters) |

`F`, `C`, `T` and `L` change the trust model: register only trusted interpreters, because `C` can make an interpreter execute with the binary's privileges (including root for a root-owned setuid binary). `binfmt_misc` also limits pre-opened interpreters with `/proc/sys/user/max_binfmt_misc_interpreters`.

## 6. Inspecting ELF images and auxv

```bash
# ELF header, type, machine, entry point
readelf -h ./prog

# program headers: PT_LOAD, PT_INTERP, PT_GNU_STACK, PT_GNU_PROPERTY
readelf -l ./prog | grep -E 'LOAD|INTERP|GNU_STACK|GNU_PROPERTY'

# dynamic dependencies (the kernel does not resolve these; ld.so does)
readelf -d ./prog | grep NEEDED
ldd ./prog

# print the auxiliary vector as glibc's loader sees it
LD_SHOW_AUXV=1 /bin/true | head -25

# process mappings: vDSO/vvar and loaded images
cat /proc/self/maps | grep -E 'vdso|vvar|vsyscall'
```

A small `getauxval(3)` probe:

```c
#include <stdio.h>
#include <sys/auxv.h>

int main(void)
{
    printf("AT_SYSINFO_EHDR=%#lx AT_PAGESZ=%#lx AT_SECURE=%#lx\n",
           getauxval(AT_SYSINFO_EHDR), getauxval(AT_PAGESZ),
           getauxval(AT_SECURE));
    return 0;
}
```

`AT_SYSINFO_EHDR` points at the vDSO; `AT_RANDOM` is random bytes placed on the stack, not a stable address; `AT_PHDR`/`AT_ENTRY` differ between static executables and interpreter-loaded ones.

## 7. Pitfalls

- **Assuming `execve` creates a process:** it replaces the current image, keeps the PID, and destroys other threads; use `fork`/`clone` first if a new process is needed.
- **Multiple `PT_INTERP` headers:** the kernel uses the first and ignores extras since 2.4.11; tools or linkers that add another segment do not get a second interpreter.
- **Static vs dynamic entry:** for a dynamic executable the kernel starts the **dynamic loader**, not `main()`; `AT_ENTRY` tells the loader where the main program starts.
- **Executable stack:** absence of `PT_GNU_STACK` or an executable request can leave the stack executable on many architectures; link with `-z noexecstack` where supported and audit `readelf -l`.
- **Hardcoding `#!` assumptions:** optional argument handling differs across Unix systems; recursive scripts are limited to four levels; setuid scripts are ignored by Linux.
- **`binfmt_misc` ordering:** later entries match first; a broad entry registered later can shadow an earlier specific one.
- **Trusting `binfmt_misc` flags:** `C` can give an interpreter the binary's privileges; `F`, `T`, `L` keep interpreter paths/descriptors alive across namespaces or replace the loader; use only trusted absolute interpreters.
- **`AT_RANDOM`/ASLR assumptions:** addresses change per exec; do not treat auxv or vDSO addresses as fixed.
- **`LD_*` in secure exec:** `AT_SECURE` makes the dynamic loader ignore dangerous environment variables; do not rely on environment injection into setuid/capability binaries.
- **`ENOEXEC` fallback expectations:** if no binfmt matches, exec fails; shell but not the kernel retries scripts on `ENOEXEC` in some contexts — do not build kernel ABI assumptions on shell fallback.
- **vDSO is part of the initial address space:** `AT_SYSINFO_EHDR`/`[vdso]` are mapped by the ELF loader path; see [[vdso]].

## Sources

- `execve(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/execve.2.html>
- Linux kernel documentation, *Linux-specific ELF idiosyncrasies* (`PT_INTERP`, `PT_GNU_STACK`, `PT_GNU_PROPERTY`): <https://docs.kernel.org/userspace-api/ELF.html>
- Linux kernel documentation, *Kernel Support for miscellaneous Binary Formats (binfmt_misc)*: <https://docs.kernel.org/admin-guide/binfmt-misc.html>
- `elf(5)` — ELF format: <https://man7.org/linux/man-pages/man5/elf.5.html>
- Local headers and runtime: `/usr/include/linux/auxvec.h`, `LD_SHOW_AUXV=1 /bin/true`, `/proc/self/maps` on Linux 7.2.9.
- Kernel source paths: `fs/exec.c`, `fs/binfmt_elf.c`, `fs/binfmt_script.c`, `fs/binfmt_misc.c`.

## Related

- [[vdso]] — the vDSO/vvar image mapped at exec time and its symbol-versioned ABI
- [[elf_hardening]] — `PT_GNU_STACK`/`PT_GNU_RELRO`/`PT_GNU_PROPERTY` and GNU property notes
- [[abi]] — calling convention, syscall ABI, ELF and symbol versions
- [[uapi]] — userspace kernel interfaces and header/ABI evolution rules
- [[syscalls]] — syscall entry/exit used by `execve`/`execveat`
- [[processes_scheduling]] — task replacement, credentials and thread destruction during exec
- [[processes_signals]] — signals, ptrace stops and process lifetime around exec
- [[vfs]] — path resolution, file permissions and executable mapping
- [[fd_and_poll]] — fd table, `O_CLOEXEC` and descriptor lifetime across exec
