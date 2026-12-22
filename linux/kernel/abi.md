---
aliases:
- Linux ABI
- ABI vs API
- calling convention syscall ABI
- struct layout and symbol versioning
tags:
  - linux
  - abi
  - syscall
  - elf
  - linker
  - x86-64
  - kernel
  - cheatsheet
---

# ABI in Linux: the contract under the source
> calling conventions, syscalls, struct layout and symbol versions — what survives recompilation and what does not

## 1. API vs ABI

An **API** is a source-level contract: function names, types, macros. You can change it and recompile everyone.

An **ABI** is a binary-level contract between code that is *already compiled*: which register holds which argument, how a struct is laid out in memory, what a syscall number means, which symbols a shared library exports under which version. Change it and every existing binary breaks — silently, at run time.

For Linux that contract has several independent layers:

| Layer | Defined by | Breaks when |
|---|---|---|
| C calling convention | System V ABI for x86-64 | you change the platform, not the library |
| Syscall interface | kernel, frozen per architecture | a syscall changes meaning or numbers |
| UAPI structs | `include/uapi/` headers | a field is moved, resized or reordered |
| Dynamic linking | ELF, SONAME, symbol versions | a symbol disappears or changes signature |
| Kernel modules | vermagic, symbol CRCs | the kernel version or config changes |
| ioctl commands | `_IO*` encoding | numbers collide or a struct changes size |

The kernel's position on its internal interfaces is stated bluntly in `stable-api-nonsense`: there is no stable in-kernel ABI, which is why modules must be rebuilt per kernel. The *userspace* ABI, in contrast, is close to sacred: existing binaries keep running.

In kernel and distribution usage, **KAPI** means the in-kernel source API, **KABI** (or kABI) means the binary symbol/type contract a loadable module depends on, and **UAPI** means the kernel-to-userspace contract and its exported headers. Upstream has no stable KAPI or KABI; distributions add narrow kABI guarantees on top. See [[kabi]] for that mechanism and [[uapi]] for the userspace side.

## 2. The C calling convention

On x86-64 Linux, arguments go in registers, in this order: `rdi, rsi, rdx, rcx, r8, r9`, floating point in `xmm0`–`xmm7`, further arguments on the stack. The return value comes back in `rax` (and `rdx` for 128-bit values). `rbx, rbp, r12–r15` are callee-saved; everything else is scratch.

A six-argument function compiles to pure register shuffling:

```c
/* cc.c */
#include <stdio.h>
#include <stddef.h>
#include <stdint.h>

struct demo {
	uint8_t  a;
	uint32_t b;
	uint8_t  c;
	uint64_t d;
};

struct packed_demo {
	uint8_t  a;
	uint32_t b;
} __attribute__((packed));

long add6(long a, long b, long c, long d, long e, long f)
{
	return a + b + c + d + e + f;
}

int main(void)
{
	printf("sizeof(demo)=%zu a=%zu b=%zu c=%zu d=%zu\n",
	       sizeof(struct demo), offsetof(struct demo, a),
	       offsetof(struct demo, b), offsetof(struct demo, c),
	       offsetof(struct demo, d));
	printf("sizeof(packed_demo)=%zu b=%zu\n",
	       sizeof(struct packed_demo), offsetof(struct packed_demo, b));
	printf("add6=%ld\n", add6(1, 2, 3, 4, 5, 6));
	return 0;
}
```

```bash
gcc -O1 -o cc cc.c
objdump -d --no-show-raw-insn cc | sed -n '/<add6>:/,/^$/p'
```

```
0000000000001139 <add6>:
    1139:       add    %rsi,%rdi
    113c:       add    %rdx,%rdi
    113f:       add    %rcx,%rdi
    1142:       add    %r8,%rdi
    1145:       lea    (%rdi,%r9,1),%rax
    1149:       ret
```

Six arguments, six registers, no stack traffic. Consequences you can rely on:

- a struct passed **by value** up to 16 bytes travels in registers, larger ones in memory — so a growing struct changes the calling convention of every function that passes it by value;
- `float`/`double` travel in `xmm` registers, a separate class from integers;
- variadic functions put the number of vector registers in `al` — a detail that bites hand-written assembly calling `printf`;
- the stack must be 16-byte aligned at a `call`, which is why compilers keep the frame padded.

## 3. The syscall ABI

A syscall is not a function call. The number goes in `rax`, arguments in `rdi, rsi, rdx, r10, r8, r9` (note `r10` instead of `rcx` — `syscall` uses `rcx` for the return address), the result comes back in `rax`, and `rcx`/`r11` are destroyed by the instruction itself. Errors are not a separate channel: the kernel returns `-errno` in `rax`, and the convention is that values in `[-4095, -1]` are errors.

Doing it by hand makes the contract visible:

```c
/* syscall_abi.c - call the kernel without libc wrappers */
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <sys/syscall.h>
#include <unistd.h>

static long raw_syscall3 (long nr, long a1, long a2, long a3)
{
	long ret;

	__asm__ volatile ( "syscall"
		: "=a" (ret)
		: "a" (nr), "D" (a1), "S" (a2), "d" (a3)
		: "rcx", "r11", "memory" );

	if (ret < 0 && ret > -4096) {     /* -4095..-1 is an errno */
		errno = (int) -ret;
		return -1;
	}
	return ret;
}

int main (void)
{
	long n;
	int err;

	n = raw_syscall3 ( __NR_write, 1, (long) "hello from raw syscall\n", 23 );
	printf ( "write returned %ld\n", n );

	errno = 0;
	n = raw_syscall3 ( -1, 0, 0, 0 );
	err = errno;
	printf ( "syscall(-1) returned %ld, errno %d (%s)\n",
		 n, err, strerror (err) );
	return 0;
}
```

```
hello from raw syscall
write returned 23
syscall(-1) returned -1, errno 38 (Function not implemented)
```

The wrapper converts the negative return into the libc convention (`-1` plus `errno`) — that translation is the entire job of the libc syscall stubs. Numbers are per architecture and frozen: `__NR_write` is 1 and `__NR_getpid` is 39 on x86-64 (`arch/x86/entry/syscalls/syscall_64.tbl`); the same numbers mean nothing on arm64, where the generic table (`include/uapi/asm-generic/unistd.h`) is used.

Never issue raw syscalls in portable code: libc wrappers exist because of `SYSCALL_CANCEL` semantics, `pthread` cancellation, `time64` variants and ABI details. Seccomp filters operate on the actual system call at kernel entry, so a raw `syscall` instruction still crosses the same seccomp boundary; bypassing libc only skips libc's cancellation and error-translation behavior.

## 4. Data layout: padding is part of the ABI

The same program prints the layout:

```
sizeof(demo)=24 a=0 b=4 c=8 d=16
sizeof(packed_demo)=5 b=1
```

`struct demo` has one byte of `a`, three bytes of padding, four of `b`, one of `c`, **seven** bytes of padding, then `d` — 24 bytes total because the alignment of the struct is the alignment of its widest member. The compiler inserts padding to satisfy member alignment; it never reorders members. That is why field order is an ABI decision:

- inserting a field in the middle moves every later field and changes the size — old binaries now read garbage;
- `__attribute__((packed))` removes padding (`packed_demo` is 5 bytes, `b` starts at offset 1, misaligned) — the layout matches the wire format, but every access to `b` becomes a byte-wise load on architectures that fault or trap on unaligned access, and taking a pointer to a packed member is undefined;
- bitfield order and packing are implementation-defined; two compilers (or the same compiler with a different `-mabi`) can disagree;
- `long` is 8 bytes on x86-64 and 4 on 32-bit x86 — a struct with a `long` field has different layouts in a 32-bit and a 64-bit process;
- flexible array members (`struct { __u32 n; __u8 data[]; }`) do not count toward `sizeof`.

This is why kernel UAPI headers use `__u32`/`__u64` instead of `int`/`long`, add explicit `__u32 __pad` fields where alignment holes would otherwise appear, and use `__aligned_u64` when a 64-bit value must be 8-aligned in both 32-bit and 64-bit processes.

## 5. 32-bit processes on a 64-bit kernel

Two mechanisms, often confused:

- **Same-width compat** (x86: `int 0x80` from a 32-bit process): a different syscall table (`entry_32`), different numbers for the same calls, and pointer arguments that are 32-bit.
- **`x32`** (x86-64 with 32-bit pointers): a separate table selected by the `__X32_SYSCALL_BIT` bit in the syscall number.

The kernel handles most calls without special code; a `compat_sys_*` wrapper is needed only when the argument is a pointer to a pointer, a pointer to a struct containing a pointer, or a pointer to an integer whose size varies (`time_t`, `off_t`, `long`) — or when an argument is explicitly 64-bit and therefore arrives split in two registers. `COMPAT_SYSCALL_DEFINEn()` plus a `struct compat_*` mirror of each affected struct is the pattern; `compat_ptr()` converts a 32-bit pointer.

For a driver, the practical rule: `_IOC` encodes the size of the payload into the ioctl number, so a 32-bit client sending `struct foo` with different padding produces a *different command number* and gets `ENOTTY` instead of silent corruption. That is a feature. If the payload contains pointers or `long`, add a compat ioctl (`compat_ptr_ioctl` in `file_operations` handles the trivial cases).

## 6. Link-time ABI: ELF, SONAME, symbol versions

A dynamic binary does not record "I need libc". It records the **SONAME** of each library and the **versioned symbol** of every import:

```
$ readelf -d /usr/lib/libz.so.1 | grep SONAME
 0x000000000000000e (SONAME)             Library soname: [libz.so.1]

$ objdump -T /usr/lib/libc.so.6 | grep ' pthread_create$'
00000000000982a0 g    DF .text  0000000000001125 (GLIBC_2.2.5) pthread_create
00000000000982a0 g    DF .text  0000000000001125  GLIBC_2.34  pthread_create
```

- The **SONAME** is the contract: the loader looks for exactly `libz.so.1`. Changing the ABI means bumping the suffix (`libz.so.2`), so old binaries keep their old library.
- **Symbol versions** let one library export two implementations of the same name. `pthread_create` exists twice: the pre-2.34 version under the compatibility tag `GLIBC_2.2.5` and the current one under `GLIBC_2.34`. Old binaries reference the old tag and keep working. A single `@` means non-default (compat) version; `@@` is the default one new links bind to.
- **Weak vs strong**, `RTLD_LOCAL/GLOBAL`, `dlopen()`: symbols resolved at run time have no compile-time check at all — a signature mismatch is undefined behavior, not a link error.
- C++ name mangling is *not* an ABI by itself: the Itanium C++ ABI (used by gcc and clang on Linux) adds vtables, RTTI layout, exception handling and the mangled names on top of the C convention. `extern "C"` in a header is what removes all of it.

Verify what a binary actually needs:

| Question | Command |
|---|---|
| which libraries, which SONAMEs | `readelf -d ./prog` |
| which symbol versions it imports | `readelf -V ./prog` |
| which symbols a library exports | `objdump -T lib.so` / `nm -D --defined-only lib.so` |
| architecture and ABI tag | `readelf -h ./prog`, `file ./prog` |
| undefined symbols that must resolve | `nm -D --undefined-only ./prog` |

## 7. Kernel modules have no ABI

A module is compiled against one kernel tree and loaded into one kernel. Two checks enforce that, both visible in the `.ko`:

```
$ modinfo mymod.ko
vermagic:       6.12.0 SMP preempt mod_unload
```

**Vermagic** encodes the kernel release plus config traits that change code generation or struct layout (`SMP`, `preempt`, `mod_unload`, `retpoline`, word size). A module with a different string is refused with `Invalid module format`, even if the version number matches.

**Symbol CRCs** (optional, `CONFIG_MODVERSIONS`) go further: a CRC of each exported symbol's type signature is derived during the kernel build (by `genksyms`, or by `gendwarfksyms` from DWARF on newer kernels), recorded in `Module.symvers`, and the module carries the CRCs of the symbols it imports. At load time a mismatch is rejected — this catches the case where a struct changed but vermagic did not. Neither mechanism is magic: without `MODVERSIONS`, an out-of-tree module built against stale headers can load and corrupt memory. [[kabi]] covers symbol namespaces, `Module.symvers`, `CONFIG_BASIC_MODVERSIONS`/`CONFIG_EXTENDED_MODVERSIONS` and vendor kABI policies in detail.

This is the practical face of `stable-api-nonsense`: the internal kernel API is not stable, modules are rebuilt with the kernel, and `EXPORT_SYMBOL_GPL` symbols are available only to modules that declare a GPL-compatible license.

## 8. Evolving an ABI without breaking it

The kernel's userspace ABI rule: never change an existing interface; only add. The techniques are worth copying in any long-lived interface:

- **Size argument everywhere** — `bpf(int cmd, union bpf_attr *attr, unsigned int size)`: the kernel knows how much of the struct the caller has, zero-checks the tail it does not understand, and returns `-E2BIG` when the caller is newer. Adding a field at the end is safe forever.
- **Append-only structs, explicit padding** — new fields go at the end; existing holes are filled with `__u32 __pad` so they can never be reused.
- **TLV instead of structs** — netlink attributes carry `(type, length, payload)`, so a new attribute is invisible to old parsers and vice versa. Compare with ioctl, where the struct layout *is* the protocol.
- **Reserved fields must be zero** — the kernel validates them and returns `-EINVAL` otherwise, which keeps the option of defining them later.
- **Command numbers never get reused** — a removed ioctl or netlink command stays reserved so an old binary gets a clean error instead of a different operation.
- **Feature probing, not version checks** — try the new call and fall back on `ENOTSUP`/`EINVAL`; version numbers lie across distributions.

## Pitfalls

- **Editing a UAPI struct in place** — moving or resizing a field breaks every already-built binary; add at the end and bump the size field.
- **`#pragma pack` to "match the wire"** — misaligned members produce byte-wise accesses and trap on strict-alignment architectures; parse from a byte buffer instead.
- **Passing a struct by value across an ABI boundary** — the layout *and* the calling convention must match; two `bool` fields can change the size class.
- **Relying on `long` in a shared interface** — 8 bytes on LP64, 4 on ILP32; use fixed-width types.
- **Calling a syscall directly and assuming libc semantics** — no cancellation points, no `errno`, no time64 translation.
- **Building a module against `/lib/modules/$(uname -r)/build` and copying it to another kernel** — vermagic mismatch; rebuild.
- **Assuming symbol versioning protects a plugin** — `dlopen`/`dlsym` resolves by name at run time and checks nothing about the signature.
- **Reading `sizeof` from a header compiled with different flags** — `-fpack-struct`, `-m32`, or a different libc change the answer; the ABI is the flags, not the source.

## Related

- [[kernel_modules]] — module build, vermagic in practice, `MODULE_LICENSE` and GPL-only symbols
- [[arch_psabi]] — x86-64/AArch64/RISC-V process calling conventions, aggregates, variadics, TLS and unwind metadata
- [[kabi]] — KAPI vs KABI, exported symbols, symbol namespaces, module versioning and vendor stablelists
- [[uapi]] — userspace ABI headers, `headers_install`, sysfs/procfs/ioctl/netlink rules and adding syscalls
- [[elf_loader]] — execve/ELF loading, `PT_INTERP`, auxv and binfmt handlers
- [[vdso]] — versioned userspace fast-path calls and vvar timekeeping data
- [[character_devices]] — ioctl encoding (`_IOW`/`_IOR`), 32-bit compat ioctls
- [[netlink]] — the TLV interface that sidesteps struct layout entirely
- [[ebpf_datapath]] — `union bpf_attr` size checking and append-only evolution in action
- [[cross_platform_build]] — why the same source built for another architecture is a different ABI

## Sources

- System V ABI, x86-64 supplement: https://gitlab.com/x86-psABIs/x86-64-ABI
- `syscall(2)` — register conventions and errno range: https://man7.org/linux/man-pages/man2/syscall.2.html
- Adding a syscall, compat layer rules: https://docs.kernel.org/process/adding-syscalls.html
- `stable-api-nonsense`: https://docs.kernel.org/process/stable-api-nonsense.html
- `ld.so(8)` — SONAME, symbol versioning, `LD_*`: https://man7.org/linux/man-pages/man8/ld.so.8.html
- ELF gABI: https://refspecs.linuxfoundation.org/elf/gabi4+/contents.html
- Kbuild modules (vermagic, modversions): https://docs.kernel.org/kbuild/modules.html
- x86-64 syscall table: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/x86/entry/syscalls/syscall_64.tbl?h=v6.12
