---
aliases:
- BPF UAPI
- bpf syscall ABI
- BPF BTF
- BPF CO-RE
- BPF kfuncs
- BPF helper ABI
- eBPF UAPI
tags:
  - linux
  - kernel
  - ebpf
  - bpf
  - uapi
  - abi
  - btf
  - core
  - cheatsheet
---

# BPF UAPI: `bpf()` syscall, BTF/CO-RE and helper/kfunc contracts

> The eBPF userspace contract is a single syscall with a size-versioned attribute union, file-descriptor objects, a BTF metadata format, and two very different callable surfaces: stable numbered helpers and deliberately unstable BTF kfuncs.

> **Scope and verification:** upstream Linux 7.x kernel docs and UAPI headers (consulted 2026-12-22); local headers `/usr/include/linux/bpf.h` and `/usr/include/linux/btf.h` on Linux 7.2.9. For XDP hooks, map datapaths, ring buffers and a complete loader walkthrough see [[ebpf_datapath]]; this note focuses on the binary contract and metadata layer.

## 1. The syscall contract

Every BPF operation goes through one syscall:

```c
#include <linux/bpf.h>
int bpf(int cmd, union bpf_attr *attr, unsigned int size);
```

- `cmd` selects an operation (`enum bpf_cmd`).
- `attr` points to `union bpf_attr`, an 8-byte-aligned union of per-command anonymous structs.
- `size` is the size of the user's `union bpf_attr`; it is the compatibility mechanism. Zero-initialize the union, fill only fields for that command, pass `sizeof(attr)`, and do not leave unused fields/padding with garbage. Older kernels reject non-zero tails they do not understand or ignore fields beyond what they know, depending on the command; libbpf handles this for production code.

Return convention:

- commands that create or look up an object return a non-negative **file descriptor** (`BPF_MAP_CREATE`, `BPF_PROG_LOAD`, `BPF_BTF_LOAD`, `BPF_LINK_CREATE`, `BPF_ITER_CREATE`, `BPF_TOKEN_CREATE`, `BPF_OBJ_GET`);
- other successful commands return `0`;
- errors return `-1` with `errno` set (`EINVAL`, `EPERM`, `EACCES`, `E2BIG`, `ENOSPC`, `ENOENT`, `ENOSYS`, `EBADF`).

`BPF_MAP_CREATE`/`BPF_PROG_LOAD` file descriptors are close-on-exec according to `bpf(2)`; still treat every BPF fd as a resource that must be managed or explicitly inherited.

```mermaid
flowchart LR
  src["BPF C + BTF types"] --> clang["clang -target bpf<br/>.BTF / .BTF.ext"]
  clang --> loader["libbpf / custom loader"]
  vmlinux["target BTF<br/>/sys/kernel/btf/vmlinux"] --> loader
  loader -->|"CO-RE patch + BPF_PROG_LOAD"| verifier["kernel verifier"]
  btf["BPF_BTF_LOAD<br/>btf fd"] --> mapobj["BPF_MAP_CREATE<br/>map fd"]
  btf --> verifier
  mapobj --> verifier
  verifier --> prog["prog fd"]
  prog --> link["BPF_LINK_CREATE<br/>attach fd"]
  prog --> introspect["BPF_OBJ_GET_INFO_BY_FD<br/>IDs / metadata"]
  link --> introspect
```

## 2. Command families

`enum bpf_cmd` is append-only and has grown far beyond the original map/prog calls:

| Family | Commands (examples) |
|---|---|
| Maps | `BPF_MAP_CREATE`, `BPF_MAP_LOOKUP_ELEM`, `BPF_MAP_UPDATE_ELEM`, `BPF_MAP_DELETE_ELEM`, `BPF_MAP_GET_NEXT_KEY`, `BPF_MAP_LOOKUP_AND_DELETE_ELEM`, `BPF_MAP_FREEZE`, `BPF_MAP_*_BATCH` |
| Programs | `BPF_PROG_LOAD`, `BPF_PROG_TEST_RUN` (alias `BPF_PROG_RUN`), `BPF_PROG_GET_NEXT_ID`, `BPF_PROG_GET_FD_BY_ID`, `BPF_PROG_ATTACH`, `BPF_PROG_DETACH`, `BPF_PROG_QUERY`, `BPF_PROG_BIND_MAP` |
| Links and attachments | `BPF_LINK_CREATE`, `BPF_LINK_UPDATE`, `BPF_LINK_DETACH`, `BPF_LINK_GET_NEXT_ID`, `BPF_LINK_GET_FD_BY_ID`, `BPF_RAW_TRACEPOINT_OPEN`, `BPF_ITER_CREATE` |
| Pinning/introspection | `BPF_OBJ_PIN`, `BPF_OBJ_GET`, `BPF_OBJ_GET_INFO_BY_FD`, `BPF_TASK_FD_QUERY` |
| BTF and stats | `BPF_BTF_LOAD`, `BPF_BTF_GET_NEXT_ID`, `BPF_BTF_GET_FD_BY_ID`, `BPF_ENABLE_STATS` |
| Delegation and newer features | `BPF_TOKEN_CREATE`, `BPF_PROG_STREAM_READ_BY_FD`, `BPF_PROG_ASSOC_STRUCT_OPS` |

The exact enum values in `/usr/include/linux/bpf.h` are the source of truth. User-visible **IDs** (prog/map/btf/link IDs) are stable for an object's lifetime, but you need a file descriptor to inspect it: `*_GET_NEXT_ID` → `*_GET_FD_BY_ID` → `BPF_OBJ_GET_INFO_BY_FD`.

## 3. Objects, fds and lifetimes

BPF objects are referenced by file descriptors and kernel references:

- fds survive `fork()` and `dup()` and can be passed over `AF_UNIX` sockets with `SCM_RIGHTS`;
- closing the last fd destroys the object unless a map/prog is pinned (`BPF_OBJ_PIN` in bpffs, usually `/sys/fs/bpf`), attached to a kernel hook, or referenced by another object;
- `BPF_LINK_CREATE` creates an attachment object; closing the link fd detaches it, while the program fd may be closed independently;
- `BPF_PROG_TEST_RUN` executes a program without attaching it — useful for tests, but it does not validate every context/hook assumption;
- `BPF_OBJ_PIN`/`BPF_OBJ_GET` publish and reopen objects by path.

Permissions are layered on capabilities and sysctls:

- privileged map/program loading requires `CAP_BPF` (plus `CAP_PERFMON` for many tracing/perf operations, and `CAP_SYS_ADMIN` for some legacy/hook-specific operations);
- unprivileged BPF is controlled by `/proc/sys/kernel/unprivileged_bpf_disabled`: `0` allows limited unprivileged use, `1` disables it, `2` disables it and prevents re-enabling until reboot;
- unprivileged programs are restricted to a small program type/helper subset and cannot leak kernel pointers;
- BPF tokens (`BPF_TOKEN_CREATE`) delegate a bounded subset of BPF functionality derived from a bpffs mount with delegation options, associated with the owning user namespace; commands pass a token fd in their `*_token_fd` field with the corresponding `BPF_F_TOKEN_FD` flag. Token UAPI is newer than the classic capability model — probe support.

Local check on the authoring machine (Linux 7.2.9, non-root): `/proc/sys/kernel/unprivileged_bpf_disabled` was `2`, and a raw `bpf(BPF_MAP_CREATE, ...)` returned `EPERM` (`Operation not permitted`). That is the expected permission boundary, not a syscall failure.

## 4. Maps and programs UAPI

`BPF_MAP_CREATE` takes at least `map_type`, `key_size`, `value_size`, `max_entries`, plus `map_flags`, `map_name` (`BPF_OBJ_NAME_LEN == 16`), `numa_node`, `inner_map_fd`, `map_ifindex`, BTF ids (`btf_fd`, `btf_key_type_id`, `btf_value_type_id`, `btf_vmlinux_value_type_id`, `value_type_btf_obj_fd`), and on newer kernels `map_extra`/`map_token_fd`. Map types are `enum bpf_map_type` (`HASH`, `ARRAY`, `PROG_ARRAY`, `PERF_EVENT_ARRAY`, `PERCPU_*`, `RINGBUF`, `STRUCT_OPS`, `ARENA`, and many specialized types). Element operations use the map fd plus `key`/`value`/`next_key` pointers encoded as `__aligned_u64`; standard update flags include `BPF_ANY`, `BPF_NOEXIST`, `BPF_EXIST`. Map values are opaque bytes unless BTF describes them; `BPF_MAP_FREEZE` prevents further updates to certain maps.

`BPF_PROG_LOAD` is where the verifier ABI lives. Key fields:

| Field | Meaning |
|---|---|
| `prog_type`, `expected_attach_type` | select verifier context, helper set and attach semantics |
| `insns`, `insn_cnt` | array of `struct bpf_insn` (8 bytes each: opcode, regs, signed offset, immediate) |
| `license` | GPL-compatible string required for GPL-only helpers (same licensing model as modules) |
| `log_level`, `log_buf`, `log_size` | verifier log request; the log is diagnostic text, not a stable machine format |
| `prog_flags`, `prog_name`, `prog_ifindex` | load behavior/name/device hints |
| `attach_btf_id`, `attach_prog_fd`/`attach_btf_obj_fd` | attach target for tracing/LSM/fentry-style programs |
| `prog_btf_fd`, `func_info*`, `line_info*` | BTF function/line metadata passed alongside instructions |
| `fd_array`, `fd_array_cnt` | file descriptors made available during verification/load |
| newer fields | tokens, core relocation metadata, signatures/keyring ids in recent headers — probe rather than assume |

Verifier failures usually return `EACCES` (unsafe program) with details in the log; invalid instructions/context return `EINVAL`; an undersized log buffer returns `ENOSPC`; a pending signal during verification can return `EAGAIN` (retry the call). Program fd lifetime follows references: an attached program remains alive while the link/attachment or pinned path holds it, even if the original fd is closed.

`BPF_OBJ_GET_INFO_BY_FD` is the introspection door: caller passes a `bpf_*_info` struct whose `info_len` is both input and output. Kernel fills as much as fits, updates `info_len`, and returns ids/names/BTF ids/map type/program type/attach metadata. Always zero the struct and set `info_len = sizeof(info)` for the kernel version you compiled against.

## 5. BTF: type metadata shared with the kernel

BTF (BPF Type Format) is the debug/metadata format used for map pretty-printing, verifier type checking, function signatures, CO-RE and line information. The authoritative definitions are `include/uapi/linux/btf.h` and the kernel's *BPF Type Format* documentation.

A BTF blob starts with `struct btf_header`:

```c
struct btf_header {
    __u16 magic;      /* 0xeB9F, endian-sensitive */
    __u8  version;
    __u8  flags;
    __u32 hdr_len;
    __u32 type_off, type_len;
    __u32 str_off,  str_len;
};
```

The string section starts with a NUL byte and then contains NUL-terminated strings. Type IDs start at 1; ID 0 is `void`. Each type starts with `struct btf_type`:

- `name_off`: offset into string table;
- `info`: bits 0-23 `vlen`, bits 24-30 `kind`, bit 31 `kind_flag`;
- `size`/`type`: size for sized kinds, referenced type ID for reference kinds.

Supported kind values are `BTF_KIND_INT` (1), `PTR` (2), `ARRAY` (3), `STRUCT` (4), `UNION` (5), `ENUM` (6), `FWD` (7), `TYPEDEF` (8), `VOLATILE` (9), `CONST` (10), `RESTRICT` (11), `FUNC` (12), `FUNC_PROTO` (13), `VAR` (14), `DATASEC` (15), `FLOAT` (16), `DECL_TAG` (17), `TYPE_TAG` (18), `ENUM64` (19), plus newer `LOC_PARAM`/`LOC_PROTO`/`LOCSEC` kinds in recent headers. Struct/union members carry bit offsets and optional bitfield sizes; `FUNC_PROTO` ends with a `(name_off=0, type=0)` entry for variadic functions.

The kernel uses BTF in several places:

- `BPF_BTF_LOAD` uploads a blob and returns a BTF fd;
- `BPF_MAP_CREATE` takes `btf_fd` plus key/value type IDs;
- `BPF_PROG_LOAD` takes `prog_btf_fd` and optional `func_info`/`line_info` records;
- `BPF_BTF_GET_FD_BY_ID` and `BPF_OBJ_GET_INFO_BY_FD` let introspection tools retrieve BTF and map/prog metadata.

`CONFIG_DEBUG_INFO_BTF` exposes the kernel's BTF at `/sys/kernel/btf/vmlinux`; modules have BTF under `/sys/kernel/btf/<module>`. `pahole -J` converts DWARF to BTF; `bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h` produces the header used for CO-RE programs. For modules, newer kernels may use split BTF with a `.BTF.base` section so module BTF can be relocated against a changed base BTF at load time.

`BPF_PROG_LOAD` records `bpf_func_info` and `bpf_line_info` are arrays with caller-supplied record sizes (`func_info_rec_size`, `line_info_rec_size`) so records can grow; empty/uninitialized tail bytes are still part of your ABI responsibility. `line_col` packs `line_num = line_col >> 10`, `line_col = line_col & 0x3ff`.

## 6. CO-RE: relocations against the target kernel's BTF

CO-RE (Compile Once — Run Everywhere) is not a kernel runtime relocation engine in the classic libbpf path. The compiler records type/field accesses in `.BTF.ext` as `struct bpf_core_relo` records:

```c
struct bpf_core_relo {
    __u32 insn_off;
    __u32 type_id;
    __u32 access_str_off;
    enum bpf_core_relo_kind kind;
};
```

Important kinds: `BPF_CORE_FIELD_BYTE_OFFSET`, `FIELD_BYTE_SIZE`, `FIELD_EXISTS`, `FIELD_SIGNED`, `FIELD_LSHIFT_U64`, `FIELD_RSHIFT_U64`, `TYPE_ID_LOCAL`, `TYPE_ID_TARGET`, `TYPE_EXISTS`, `TYPE_SIZE`, `ENUMVAL_EXISTS`, `ENUMVAL_VALUE`, `TYPE_MATCHES`.

Programs mark relocatable types with `__attribute__((preserve_access_index))` (or use `vmlinux.h` plus `__builtin_preserve_field_info`/`__builtin_preserve_type_info`/`__builtin_preserve_enum_value`/`__builtin_btf_type_id`). At load time libbpf compares the program's BTF with target BTF (vmlinux or module BTF), computes offsets/sizes/existence/enum values, and patches instruction immediates or memory offsets:

- `BPF_ALU`/`BPF_ALU64`/`BPF_LD` patch the immediate;
- `BPF_LDX`/`BPF_STX`/`BPF_ST` patch the offset;
- `BPF_JMP`/`BPF_JMP32` are not CO-RE-patched.

Matching rules matter for portability: integer types must match size/signedness; arrays/pointers match recursively; struct/union local members must exist in target with the same name, and nested matches stop at pointers; enums match by symbolic name and size (32/64-bit enum forms can match); function pointers compare arity and recursively compare arguments/return. Use `bpf_core_field_exists()`/`bpf_core_type_exists()` guards when a field/type may disappear, and remember that CO-RE cannot relocate a program past a removed helper, changed hook context semantics or a removed kfunc.

## 7. Helpers and kfuncs: two stability tiers

**Helpers** are numbered kernel functions with fixed verifier prototypes (`enum bpf_func_id`, `BPF_FUNC_*`). They are exposed through `BPF_CALL_FUNC`/`___BPF_FUNC_MAPPER` and documented in `bpf-helpers(7)`. Availability depends on `prog_type` and attach type; some helpers are GPL-only. The helper ID and its verifier-visible signature are the ABI; semantics and allowed contexts can still be refined by kernel version. `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_probe_read*`, `bpf_get_current_pid_tgid`, `bpf_perf_event_output`, `bpf_ringbuf_*` are examples from the generated helper list.

**Kfuncs** are kernel functions exposed to BPF through BTF instead of a fixed numeric ID. They are registered per program type with `register_btf_kfunc_id_set()` using `BTF_KFUNCS_START()`/`BTF_ID_FLAGS()`/`BTF_KFUNCS_END()`. They are deliberately *not* a stable ABI — the kernel docs compare them to `EXPORT_SYMBOL_GPL`: they can be changed or removed with release, hopefully with deprecation. Kfunc metadata and verifier rules include:

- definitions use `__bpf_kfunc`, have external linkage (never `static`), and are not inlined away;
- parameter annotations in the kernel declaration: `__sz` (memory+size pair), `__k` (known constant scalar relevant to safety), `__uninit`, `__nullable`, `__nonown_allowed`, `__str` (constant string), `__const_map`/`__map`, `__arena`/`__arena__nullable`, `__ctx_out`;
- flags in `BTF_ID_FLAGS`: `KF_ACQUIRE`, `KF_RELEASE`, `KF_RET_NULL`, `KF_SLEEPABLE`, `KF_DESTRUCTIVE`, `KF_RCU`, `KF_RCU_PROTECTED`, `KF_DEPRECATED`, `KF_IMPLICIT_ARGS`, `KF_PERFMON`;
- pointer arguments are trusted by default; trusting a nested pointer requires a `BTF_TYPE_SAFE_*` declaration; `KF_ACQUIRE`/`KF_RELEASE` enforce reference lifetimes; `KF_SLEEPABLE` requires `BPF_F_SLEEPABLE`; `KF_DESTRUCTIVE` requires `CAP_SYS_BOOT`;
- return values use R0 (up to 8 bytes) or the R0:R2 pair for 16-byte struct/`__int128` returns on JITs that support it; larger returns are rejected;
- newer kfuncs can be marked deprecated with `KF_DEPRECATED`; once removed, programs calling them fail verification.

If a BPF program uses kfuncs, pin the target kernel range in CI and keep BTF-based tests; do not expect a kfunc to survive a kernel update just because the program loaded before.

## 8. Inspection recipe

```bash
# permissions and kernel BTF availability
cat /proc/sys/kernel/unprivileged_bpf_disabled
ls -l /sys/kernel/btf/vmlinux 2>/dev/null

# with bpftool installed
bpftool btf dump file /sys/kernel/btf/vmlinux format c | head
bpftool prog show
bpftool map show

# compile a raw map-create probe (requires CAP_BPF/CAP_SYS_ADMIN or unprivileged BPF enabled)
cat >/tmp/bpf_probe.c <<'EOF'
#include <errno.h>
#include <linux/bpf.h>
#include <stdio.h>
#include <string.h>
#include <sys/syscall.h>
#include <unistd.h>
int main(void) {
    union bpf_attr a;
    memset(&a, 0, sizeof a);
    a.map_type = BPF_MAP_TYPE_ARRAY;
    a.key_size = 4; a.value_size = 8; a.max_entries = 1;
    long fd = syscall(SYS_bpf, BPF_MAP_CREATE, &a, sizeof a);
    if (fd < 0) { printf("BPF_MAP_CREATE: %s\n", strerror(errno)); return 1; }
    printf("BPF_MAP_CREATE fd=%ld\n", fd);
    close((int)fd);
    return 0;
}
EOF
gcc -O2 -o /tmp/bpf_probe /tmp/bpf_probe.c && /tmp/bpf_probe
```

On Linux 7.2.9 with `unprivileged_bpf_disabled=2`, the probe printed `BPF_MAP_CREATE: Operation not permitted`; with `CAP_BPF`/appropriate permissions it creates the map fd.

## 9. Pitfalls

- **Garbage in `union bpf_attr`:** unzeroed fields or non-zero tail bytes can turn a valid call into `EINVAL`; always `memset(&attr, 0, sizeof attr)` before filling fields.
- **Wrong `size` argument:** do not pass a smaller union size than the command requires, and do not assume a kernel supports newer commands/fields just because your userspace header has them. Probe (`ENOSYS`/`EINVAL`) and negotiate.
- **Assuming helper IDs cover kfuncs:** helpers are numbered/stable; kfuncs are BTF-based kernel APIs without hard stability. Check `bpftool btf dump` and program load results on the target kernel.
- **Forgetting license:** GPL-only helpers fail verification unless the program license string is GPL-compatible; the same rule as out-of-tree modules.
- **Ignoring verifier log limits:** small `log_buf` yields `ENOSPC`/truncated logs; log format is not a stable ABI, parse only for humans.
- **Map/program lifetime bugs:** closing an object fd detaches/destroys it unless pinned/attached; keep fds alive as long as userspace needs them, and use links for attachment lifetime.
- **Confusing BTF type layouts with source portability:** CO-RE relocates field offsets/sizes, not function signatures, hook semantics or removed fields. Use existence checks and keep feature probes.
- **BTF absent on target:** kernels without `CONFIG_DEBUG_INFO_BTF` cannot supply vmlinux BTF; programs relying on BTF maps/tracing/CO-RE need an alternate path or must fail gracefully.
- **Wrong attach type/context:** `expected_attach_type`, `attach_btf_id`, `prog_ifindex` and `prog_type` are validated at load; a program that passed `BPF_PROG_TEST_RUN` may still be rejected for the real hook.
- **Unprivileged policy changes:** `unprivileged_bpf_disabled=2` is irreversible until reboot; don't rely on unprivileged BPF in scripts without checking `/proc/sys/kernel/unprivileged_bpf_disabled`.
- **Token/delegation assumptions:** tokens only grant the subset encoded by their bpffs mount options and owning user namespace; a token is not a substitute for configuring the target kernel's permissions.

## Sources

- `bpf(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/bpf.2.html>
- Linux kernel documentation, *BPF Type Format (BTF)*: <https://docs.kernel.org/bpf/btf.html>
- Linux kernel documentation, *BPF LLVM Relocations* (CO-RE relocation format and kinds): <https://docs.kernel.org/bpf/llvm_reloc.html>
- Linux kernel documentation, *BPF Kernel Functions (kfuncs)*: <https://docs.kernel.org/bpf/kfuncs.html>
- `bpf-helpers(7)` — helper catalogue: <https://man7.org/linux/man-pages/man7/bpf-helpers.7.html>
- Linux kernel UAPI headers: `include/uapi/linux/bpf.h`, `include/uapi/linux/btf.h`; local copies `/usr/include/linux/bpf.h`, `/usr/include/linux/btf.h`.
- Kernel source checked for BPF token comments and trusted-key/BPF docs: `include/uapi/linux/bpf.h` (`BPF_TOKEN_CREATE`, `BPF_F_TOKEN_FD`).
- Local verification on Linux 7.2.9: `/proc/sys/kernel/unprivileged_bpf_disabled=2`; raw `bpf(BPF_MAP_CREATE)` probe compiled with GCC 16.2 and returned `EPERM`.

## Related

- [[ebpf_datapath]] — XDP/tc hooks, maps, ring buffers, perf buffers and the end-to-end loader
- [[xdp_ringbuf_filter]] — complete BPF ring-buffer event loop example
- [[syscalls]] — raw syscall conventions, errno and fd semantics behind `bpf()`
- [[io_uring]] — another fd/ring-based kernel UAPI with size-versioned structures
- [[perf_tracing_uapi]] — `perf_event_open` and tracing interfaces that BPF programs attach to
- [[abi]] — ABI vs API, struct padding and symbol/versioning principles
- [[uapi]] — stable userspace ABI rules and header evolution
- [[kabi]] — kfuncs as an unstable kernel-side API compared with exported symbols
- [[trusted_boot]] — BPF restrictions under lockdown and BPF signing/keyring concepts
