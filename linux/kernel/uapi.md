---
aliases:
- UAPI
- Linux UAPI
- userspace ABI
- kernel headers userspace
- headers_install
tags:
  - linux
  - kernel
  - uapi
  - abi
  - headers
  - syscalls
  - cheatsheet
---

# UAPI: the kernel-to-userspace contract

> UAPI is the part of the kernel interface that userspace sees: syscalls, ioctls, netlink, sysfs/procfs and the `include/uapi/` headers that define their constants and structures

## 1. What belongs to UAPI

"UAPI" (userspace API) is the kernel's public interface to programs. It is both a source contract (headers, constants, struct definitions) and, where the kernel and architecture carry them into compiled code, a binary ABI. The kernel's userspace interface is expected to remain backwards compatible: programs built against older headers/kernels must keep working on newer kernels, though new features may be unavailable.

| Interface | Typical form | Stability notes |
|---|---|---|
| System calls | `SYSCALL_DEFINEn`, syscall table numbers | Existing calls and numbers stay; new behavior is added through flags, new calls or new `*at` variants |
| `ioctl` | device/file-specific command numbers and argument structs | Command numbers and struct layouts are ABI; use `_IO*` encoding |
| Netlink | netlink family, command IDs, TLV attributes | Attributes are extensible; numeric IDs are never reused |
| `sysfs` | ASCII attributes under `/sys` | Considered ABI; new attributes must be documented in `Documentation/ABI`; one value per file is preferred |
| `procfs` | process and system files under `/proc` | Stable interfaces are documented; not every proc file is a promise |
| `debugfs` | debug files under `/sys/kernel/debug` | Not a production ABI; do not build stable userspace contracts on it |
| eBPF / io_uring / device APIs | `bpf()` attributes, rings, ioctls | Append-only structs with size/flag fields and feature probing |

Kernel-internal APIs (KAPI) and module-facing binaries (KABI) are different contracts; see [[kabi]] and [[abi]].

## 2. Headers: layout, export and separation

UAPI headers live in:

- `include/uapi/` — the main UAPI tree (`linux/`, `asm-generic/`, `sound/`, etc.);
- `arch/<arch>/include/uapi/` — architecture-specific UAPI bits such as `asm/`;
- `include/linux/` — kernel-internal headers, not installed as UAPI by `headers_install`.

Internal kernel code may include both internal and UAPI headers. Userspace must only see the exported subset. UAPI headers therefore follow strict rules:

- no libc headers, no kernel-internal headers (no `linux/sched.h` internals, no `linux/mm.h`), only self-contained UAPI types;
- use fixed-width types `__u8`, `__u16`, `__u32`, `__u64`, `__s32`, etc. from `<linux/types.h>`; `__aligned_u64` is available from that header for an 8-byte-aligned 64-bit value;
- avoid `long`, `int`, `size_t`, raw pointers, `bool` and compiler-specific types whose size or layout varies across 32/64-bit or architectures;
- document whether values are little/big endian where it matters (`__le32`, `__be32`, `__sum16`, etc. are kernel UAPI types);
- `__user` annotations belong on kernel-side syscall prototypes and implementation (`include/linux/syscalls.h`), not in the exported userspace header; they tell sparse/compiler checks that a pointer points to userspace;
- `#ifdef __KERNEL__` exists in some shared legacy headers, but new interfaces should be split into a dedicated UAPI header rather than relying on guards.

### Exporting headers with `headers_install`

The kernel does not export the whole source tree. `make headers_install` exports a sanitized set of userspace headers:

```bash
# from the kernel source root (or an out-of-tree build)
make headers_install
# default destination: ./usr/include

# install into /usr (usually done by a distribution build)
make headers_install ARCH=i386 INSTALL_HDR_PATH=/usr
```

- `ARCH` selects the architecture; it defaults to the current architecture. `ls -d include/asm-* | sed 's/.*-//'` lists supported architecture names.
- `INSTALL_HDR_PATH` defaults to `./usr`; an `include/` directory is created inside it and headers are installed under `INSTALL_HDR_PATH/include`.
- On a normal system the result is `/usr/include/linux` and `/usr/include/asm` (or `asm-generic` plus `asm`); libc headers include kernel UAPI headers from the `linux` subdirectory.
- Kernel docs state the compatibility direction explicitly: kernel headers are **backwards compatible, but not forwards compatible** — a program built with older headers runs on a newer kernel (possibly without new features), while a program built with newer headers may not work on an older kernel.

## 3. Evolving UAPI without breaking userspace

The general rule from kernel process documentation: an existing userspace interface is forever; you add, you do not change.

Techniques:

- **Flags argument** — new syscalls should accept a `flags` argument and reject unknown bits with `-EINVAL`; if no flags exist yet, require zero so future flag bits are available.
- **Size-tagged structs** — for calls with many arguments, pass a pointer to a struct whose first field is its size (`struct xyzzy_params { u32 size; ... }`). The kernel checks that fields beyond the size the caller supplied are zero, and zero-extends smaller structs when the caller is older. `perf_event_open(2)`/`perf_copy_attr()` is the canonical example; `bpf()` uses the same `union bpf_attr` + `size` pattern.
- **Append-only fields** — never reorder, resize or reuse a UAPI field; add at the end (and use reserved padding only as explicitly defined by the ABI).
- **TLV attributes** — netlink attributes carry `(type, length, payload)`; unknown attributes are skipped, so old and new peers can interoperate. `ioctl` is less forgiving because the struct layout itself is the protocol.
- **Never reuse command/attribute numbers** — a removed ioctl or netlink command stays reserved; old callers should get a clean error, not a new operation.
- **Feature probing, not version checks** — try the new interface and handle `-ENOTSUP`/`-EINVAL`/`-E2BIG`; kernel and header versions vary by distribution.
- **File-descriptor handles** — if userspace needs a handle to a kernel object, return a file descriptor instead of inventing opaque types; new fds should support `O_CLOEXEC` and `poll`/`poll`-like readiness where appropriate.
- **`*at()` variants** — path-based calls should consider a `...at()` variant taking a dirfd and flags, allowing `AT_EMPTY_PATH` and avoiding path races.
- **Capabilities** — privileged operations check an appropriate capability; do not add new uses of the broad `CAP_SYS_ADMIN` when a narrower capability fits.
- **32-bit compat** — if a struct contains pointers, `long`, `time_t`, `off_t` or explicit 64-bit arguments split across registers, add a `compat_sys_*` wrapper and `struct compat_*` layout; `_IOC` encodes struct size, so incompatible ioctl sizes naturally produce a different command number.

UAPI documentation and review:

- sysfs attributes are documented in `Documentation/ABI`; the sysfs doc calls the directory/attribute layout an ABI between kernel and userspace and requires new attributes to be documented there;
- `Documentation/ABI/README` describes the ABI documentation format;
- debugfs is explicitly not a production interface in the syscall-alternatives guidance; do not expose stable features only through debugfs;
- userspace API documentation in the kernel tree lives under `Documentation/userspace-api/`; man-pages are maintained separately.

## 4. Choosing the interface for a new feature

```mermaid
flowchart TD
  op["new userspace feature"] --> file{"Does it fit<br/>file/fd operations?"}
  file -->|yes| fd["file or device + fd"]
  fd --> poll["fd + poll/epoll for events"]
  fd --> ioctl["ioctl for non-read/write ops"]
  file -->|no| info{"Expose runtime<br/>system info?"}
  info -->|yes| sysfs["sysfs or procfs attribute"]
  info -->|no| simple{"Simple per-fd<br/>or per-task flag?"}
  simple -->|"file descriptor"| fcntl["fcntl command"]
  simple -->|"process"| prctl["prctl option"]
  simple -->|"neither"| syscall["new syscall"]
```

This follows the alternatives in *Adding a New System Call*:

- filesystems/devices and file descriptors are preferred when operations resemble files and events; ioctl is available but produces a less self-describing interface;
- sysfs/procfs fit runtime system information, but may not be mounted or visible in chroots/sandboxes;
- `fcntl(2)` and `prctl(2)` are multiplexors reserved for close analogs and simple flags;
- a new syscall is appropriate when the operation is a genuine process/system operation that does not fit the others;
- avoid debugfs; it is a developer/debug interface, not a stable production API.

### Adding a syscall: the UAPI footprint

The process guide requires more than a function body:

- `SYSCALL_DEFINEn(xyzzy, ...)` entry point and prototype in `include/linux/syscalls.h`;
- syscall table entry: since Linux 6.11, many generic architectures share `scripts/syscall.tbl` (with per-arch `Makefile.syscalls` where needed); older trees list the call in `include/uapi/asm-generic/unistd.h` (`__SYSCALL`/`__SC_COMP`) plus architecture tables such as `arch/x86/entry/syscalls/syscall_64.tbl` and `syscall_32.tbl`; x86 compat and x32 entries may use `COMPAT_SYSCALL_DEFINEn`/`__x32_compat_sys_*`;
- fallback stub in `kernel/sys_ni.c` returning `-ENOSYS`;
- a `CONFIG` option when the feature is optional;
- a selftest under `tools/testing/selftests/` that invokes the call via `syscall(2)` (there may be no libc wrapper yet) and tests the supported ABIs;
- a man page and review cc'ing `linux-api@vger.kernel.org`.

A UAPI header for such a call must use the rules from section 2. A sketch:

```c
/* include/uapi/linux/acme.h */
#ifndef _UAPI_LINUX_ACME_H
#define _UAPI_LINUX_ACME_H

#include <linux/types.h>
#include <linux/ioctl.h>

struct acme_config {
	__u32 size;        /* sizeof(struct acme_config) */
	__u32 flags;       /* reject unknown flags in the kernel */
	__aligned_u64 addr; /* 8-byte aligned in 32-bit and 64-bit builds */
};

#define ACME_IOC_SET _IOW('A', 1, struct acme_config)

#endif /* _UAPI_LINUX_ACME_H */
```

The kernel side reads the struct with `copy_from_user()`/`copy_struct_from_user()`-style bounds checks and validates `size` and `flags`; a 32-bit process needs a compat path only if the payload changes size or contains pointers/varying-width integers.

## 5. Inspecting and testing UAPI headers

```bash
# where do the installed kernel headers live?
ls /usr/include/linux | head
ls /usr/include/asm 2>/dev/null || ls /usr/include/x86_64-linux-gnu/asm

# export a fresh set from a kernel tree and inspect it
make headers_install INSTALL_HDR_PATH=/tmp/hdr
find /tmp/hdr/include -maxdepth 2 -type f | head
diff -ru /usr/include/linux /tmp/hdr/include/linux | head

# check the definition of a UAPI type
grep -n '__aligned_u64' /usr/include/linux/types.h
grep -n 'struct bpf_attr' -A20 /usr/include/linux/bpf.h 2>/dev/null | head

# inspect a UAPI header in the kernel tree
git log -- include/uapi/linux/<header>.h
```

On this system `/usr/include/linux/types.h` defines `__aligned_u64` as:

```c
#define __aligned_u64 __u64 __attribute__((aligned(8)))
```

That definition is the kind of quiet ABI guarantee UAPI headers carry: the same field is 8-byte aligned in both 32-bit and 64-bit userspace, so kernel and userspace agree on layout.

For compat testing, compile a UAPI test for all supported ABIs; on x86-64 that can include `-m64`, `-m32` and `-mx32` where the toolchain supports them. `tools/testing/selftests/` contains examples for syscalls and UAPI structs.

## 6. Pitfalls

- **Editing an existing UAPI struct in place:** moving/resizing/reordering fields breaks already-built userspace and modules; add at the end with size/flags validation.
- **Reusing padding or reserved fields silently:** old userspace may send nonzero/zero values with assumptions; define reserved fields as zero-checked or new fields only in a versioned way.
- **Leaking kernel-internal types into UAPI:** `struct task_struct`, `long`, raw pointers, `size_t`, kernel-only headers or `__user` annotations in exported headers make the interface unportable and unstable.
- **Forgetting endianness:** use `__le32`/`__be32` and explicit conversion when a value crosses architectures or protocols; do not assume host byte order in a wire/ABI struct.
- **Using `debugfs` as an API:** debugfs is explicitly not a production interface; stable features need a real UAPI (syscall, sysfs/procfs with ABI docs, netlink, ioctl, fd).
- **Treating `procfs` as automatically stable:** only documented, maintained interfaces are promises; internal proc files can change.
- **Reusing ioctl or netlink numbers:** command/attribute IDs are identifiers, not slots to recycle; old callers must get a clean error.
- **Ignoring compat layers:** structs with pointers/`long`/`time_t`/`off_t` need compat handling; `_IOC` size encoding helps only if the layouts differ in size as expected.
- **Version checks instead of feature probing:** kernel/header versions from different distributions do not tell you which fields are supported; test the call and handle errors.
- **Assuming `headers_install` exports everything:** internal headers under `include/linux/` are intentionally not installed; a feature that needs internal definitions is not UAPI.
- **Assuming UAPI stability equals in-kernel API stability:** `EXPORT_SYMBOL`/KAPI/KABI are separate contracts; see [[kabi]].

## Sources

- Linux kernel documentation, *Exporting kernel headers for use by userspace*: <https://docs.kernel.org/kbuild/headers_install.html>
- Linux kernel documentation, *Adding a New System Call*: <https://docs.kernel.org/process/adding-syscalls.html>
- Linux kernel documentation, *The Linux Kernel Driver Interface* (`stable-api-nonsense`, userspace vs in-kernel interfaces): <https://docs.kernel.org/process/stable-api-nonsense.html>
- Linux kernel documentation, *The Linux kernel user-space API guide*: <https://docs.kernel.org/userspace-api/index.html>
- Linux kernel documentation, *sysfs* (ABI stability and `Documentation/ABI` requirement): <https://docs.kernel.org/filesystems/sysfs.html>
- Local verification: `/usr/include/linux/types.h` (`__aligned_u64` definition); kernel documentation fetched on 2026-12-22 (docs version 7.4.0).

## Related

- [[abi]] — API vs ABI, calling conventions, syscall ABI, padding and ELF symbol versions
- [[kabi]] — in-kernel API/ABI, exported symbols, module versioning and vendor kABI
- [[syscalls]] — syscall entry, tables, `SYSCALL_DEFINE` and compat wrappers
- [[sysfs]] — kernel object attributes and the `/sys` ABI
- [[netlink]] — extensible TLV userspace interface and generic netlink
- [[character_devices]] — ioctl encoding and compat handling in drivers
- [[ioctl_device]] — a complete UAPI + misc device + userspace client example
- [[ebpf_datapath]] — `union bpf_attr` size/flag evolution and BPF UAPI
