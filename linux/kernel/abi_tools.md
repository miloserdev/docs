---
aliases:
- ABI tools
- ABI verification
- pahole
- abidiff
- bpftool btf
- ABI diff
tags:
  - linux
  - kernel
  - abi
  - tooling
  - btf
  - pahole
  - libabigail
  - cheatsheet
---

# ABI verification toolbox: inspecting and diffing interfaces

> ABI review means comparing the right artifact at the right layer — UAPI headers, exported symbols, DWARF/BTF types, ELF dynamic symbols or vendor symvers — with the tools that actually understand that layer

## 1. Choose the layer first

| What changed | Artifact to compare | Tools |
|---|---|---|
| Userspace headers/constants/structs | Two `headers_install` trees or UAPI headers | `diff`, `readelf`/compiler checks, libabigail with `--headers-dir1/2` |
| Exported kernel symbols | `Module.symvers` / ELF symbols | `diff`, `readelf`, `nm`, `modprobe --dump-modversions` |
| Kernel/type layouts (KABI) | DWARF/BTF/symtypes/CRCs | `pahole`, `gendwarfksyms`, `suse-kabi-tools`, `abidiff --kmi-whitelist` |
| Userspace shared libraries | ELF + DWARF/CTF/BTF | `readelf`, `objdump`, `abidiff`, `abidw`, `abi-dumper` |
| Running kernel types | `/sys/kernel/btf/vmlinux`, module BTF | `pahole`, `bpftool btf dump` |
| ELF hardening/ABI metadata | Program headers, notes, dynamic tags | `readelf -l -n -d -V`, `eu-readelf` |

No single tool catches everything: a struct change can affect a CRC, a DWARF/BTF diff, an exported symbol type and a UAPI header at the same time. Pick the layers that matter for the boundary being protected.

```mermaid
flowchart TD
  change["what changed?"] --> uapi{"userspace UAPI?"}
  uapi -->|yes| headers["diff headers_install trees;<br/>abi-dumper/abidiff with headers"]
  uapi -->|no| module{"kernel module / KABI?"}
  module -->|yes| symvers["diff Module.symvers;<br/>ksymvers/gendwarfksyms"]
  module -->|no| lib{"userspace shared library?"}
  lib -->|yes| abidiff["abidiff / abidw<br/>+ readelf/objdump"]
  lib -->|no| types{"type layout / BTF?"}
  types -->|yes| pahole["pahole / bpftool btf dump"]
  types -->|no| elf["readelf / eu-readelf<br/>ELF, notes, symbol versions"]
```

## 2. Inspecting ELF and symbol versions

`readelf` (binutils) and `eu-readelf` (elfutils) work without debug information and are the first check for binaries and kernel modules.

```bash
# ELF type, class, machine and entry point
readelf -hW ./libfoo.so.1
readelf -hW ./vmlinux

# program headers: PT_LOAD, PT_INTERP, PT_GNU_RELRO, PT_GNU_STACK, PT_GNU_PROPERTY
readelf -lW ./libfoo.so.1

# sections: .dynsym, .gnu.version*, __ksymtab, __versions, .BTF, .gnu.property
readelf -SW ./module.ko

# dynamic tags: SONAME, NEEDED, BIND_NOW, FLAGS_1
readelf -dW ./libfoo.so.1

# GNU symbol versions (definitions and requirements)
readelf -V ./libfoo.so.1

# dynamic symbols with versions and sizes
readelf --dyn-syms -W ./libfoo.so.1 | head

# notes: build-id, ABI tag, GNU property, signatures
readelf -nW ./libfoo.so.1
```

Useful companions:

- `nm -D --defined-only libfoo.so` — dynamic symbol table;
- `objdump -T libfoo.so` — dynamic symbols with version tags;
- `objdump -d --no-show-raw-insn` — disassembly when checking calling conventions or exact instructions;
- `eu-readelf -n` — elfutils note decoder, often prints GNU properties clearly;
- `ldd ./prog` — resolved dependency names (runs the loader; not suitable for untrusted binaries).

For kernel modules, `readelf` needs the **uncompressed** `.ko`. On systems using zstd-compressed modules:

```bash
zstd -dc /path/to/module.ko.zst > /tmp/module.ko
readelf -SW /tmp/module.ko | grep -E '__ksymtab|__kcrctab|__versions|__version_ext|\.modinfo|\.BTF'
```

## 3. `pahole`: structure layouts from DWARF/BTF/CTF

`pahole` (dwarves project) shows data structure layouts encoded in DWARF, CTF or BTF and is the standard tool for checking holes, padding, field offsets and sizes.

```bash
# with no file argument it reads /sys/kernel/btf/vmlinux (if available)
pahole -C list_head

# structure from a binary with DWARF (compile with -g)
pahole -C node ./demo

# only data members, with offsets and sizes in hex
pahole -M --hex -C node ./demo

# show structs with at least N bytes of padding/holes
pahole -H 8 ./vmlinux

# emit compilable type definitions (vmlinux.h style) from BTF/DWARF
pahole --compile ./vmlinux > /tmp/vmlinux.h

# encode BTF into an ELF object (kernel/module builds also do this)
pahole -J ./module.o
```

A verified local example:

```c
struct node {
    uint32_t id;
    uint8_t flags;
    uint64_t value;
};
```

```text
$ pahole -C node /tmp/pahole_demo
struct node {
        uint32_t                   id;                   /*     0     4 */
        uint8_t                    flags;                /*     4     1 */
        /* XXX 3 bytes hole, try to pack */
        uint64_t                   value;                /*     8     8 */
        /* size: 16, cachelines: 1, members: 3 */
};
```

On the authoring system `pahole -C list_head` worked through `/sys/kernel/btf/vmlinux` without a `vmlinux` file; `pahole --version` reported `v1.32`.

Useful flags:

| Flag | Use |
|---|---|
| `-C NAME` | Inspect only named struct/union/class (comma-separated list allowed) |
| `-M` | Show only data members (skip methods) |
| `-H N` / `-B N` | Show only structs with at least N bytes of holes / bit holes |
| `--hex` | Offsets and sizes in hex |
| `--compile` | Emit compilable definitions for all types |
| `-J` | Encode BTF into an ELF object |
| `--btf_features=...` | Select BTF features for encoding |
| `--kabi_prefix=STRING` | Treat strings with that prefix as KABI names (for BTF encoding) |

`pahole` needs debug info (DWARF, CTF or BTF); a stripped binary has none and produces no type layout. Compare two builds by running `pahole` with the same options on both and diffing the output; for large kernels use `pahole --compile` or libabigail rather than raw textual diffs alone.

## 4. BTF and `bpftool`

BTF (BPF Type Format) is the kernel's compact type metadata format. It is defined in `include/uapi/linux/btf.h` and the kernel BTF documentation; it encodes types, functions, line info and variables, and is used by BPF maps/programs, CO-RE relocations, module loading and introspection.

- `CONFIG_DEBUG_INFO_BTF` builds BTF into `vmlinux`; it is exposed at `/sys/kernel/btf/vmlinux`.
- Modules can carry split BTF referencing vmlinux's base BTF (`/sys/kernel/btf/<module>`); `.BTF.base` helps relocate split BTF when the base changes (kernel docs; pahole `distilled_base`, pahole v1.28+).
- `pahole -J` encodes BTF from DWARF/CTF; Clang can emit `.BTF`/`.BTF.ext` for BPF targets directly.
- BTF is a **description of actual types**, not a stability guarantee: it can change whenever the kernel types change. Its value for ABI work is that it makes type changes visible and drives CO-RE relocation.

`bpftool` is the canonical BTF dump utility (it was not installed on the authoring host; install `bpftool`/`bpftool` package on the target):

```bash
# dump BTF from a file as C-like types
bpftool btf dump file /sys/kernel/btf/vmlinux format c | head

# raw BTF records (types and IDs)
bpftool btf dump file /sys/kernel/btf/vmlinux format raw | head

# dump a module's BTF
bpftool btf dump file /sys/kernel/btf/ext4 format c | head

# dump BTF by loaded id
bpftool btf list
bpftool btf dump id <id> format c
```

Kernel BPF commands that use BTF include `BPF_BTF_LOAD`, `BPF_MAP_CREATE` with key/value type IDs, `BPF_PROG_LOAD` with func/line info, `BPF_BTF_GET_FD_BY_ID` and `BPF_OBJ_GET_INFO_BY_FD`; introspection tools use IDs to retrieve BTF without needing the source tree.

## 5. `abidiff` and Libabigail

`abidiff` compares the ABI of two ELF binaries (typically shared libraries). It uses DWARF by default, falling back to CTF/BTF, and finally to ELF symbols if no debug information is available.

```bash
abidiff libtest-v0.so libtest-v1.so
abidiff --headers-dir1 include-v0 --headers-dir2 include-v1 \
        libtest-v0.so libtest-v1.so
abidiff --leaf-changes-only --impacted-interfaces libtest-v0.so libtest-v1.so
abidiff --stat libtest-v0.so libtest-v1.so
```

Common options from the Libabigail manual:

| Option | Effect |
|---|---|
| `--headers-dir1`, `--headers-dir2` | Restrict analysis to types from public headers |
| `--header-file1`, `--header-file2` | Restrict to specific public headers |
| `--leaf-changes-only`, `-l` | Show leaf changes rather than full impact trees |
| `--impacted-interfaces` | With leaf changes, list interfaces affected by each change |
| `--suppressions FILE`, `--no-default-suppression` | Control suppression files |
| `--stat` | Summary statistics instead of detailed changes |
| `--kmi-whitelist FILE` | For Linux kernel binaries, restrict to symbols in a Kernel Module Interface whitelist |
| `--no-linux-kernel-mode` | Treat kernel binaries as normal ELF (default treats only `__ksymtab`/`__ksymtab_gpl` symbols as ABI) |
| `--fail-no-debug-info` | Fail if no DWARF/CTF/BTF data is found |
| `--follow-dependencies` | Compare a binary together with dependencies |

Exit status is a bit field:

| Bit | Name | Meaning |
|---:|---|---|
| 1 | `ABIDIFF_ERROR` | Tool/processing error |
| 2 | `ABIDIFF_USAGE_ERROR` | Command-line usage error |
| 4 | `ABIDIFF_ABI_CHANGE` | ABI differs; may require human review |
| 8 | `ABIDIFF_ABI_INCOMPATIBLE_CHANGE` | ABI differs incompatibly (for example exported symbol removed or vtable slot changed) |

So exit code `4` means "changed, check it"; `12` means `4 | 8` (incompatible change). Scripts should test bits, not just "nonzero". `abidiff` was not installed on the authoring host; the rules above come from the Libabigail manual.

Related tools in the same suite: `abidw` (write a textual ABI representation used as a baseline), `abipkgdiff` (compare packages), `abi-dumper` (produce ABI dumps from binaries with debug info). For a CI baseline, `abidw` the old build and `abidiff` old-vs-new or feed the textual representation to `abidiff`.

## 6. Kernel KABI-specific tools

- **`Module.symvers` diff** — compare `<CRC> <Symbol> <Module> <Export Type> <Namespace>` lines from two builds. Added/removed symbols and changed CRCs are visible immediately. Without `CONFIG_MODVERSIONS`, CRCs are `0x00000000`, so the diff only shows symbol existence.
- **`modprobe --dump-modversions module.ko`** — print the symbol versions recorded in a built module; compare with `Module.symvers`.
- **`gendwarfksyms`** — computes symbol versions from DWARF. With `KBUILD_SYMTYPES=1`, emits symtypes files describing the types used for each export; with `--dump-types`/`--dump-versions` it can explain version computations. `--stable` enables distribution KABI rules and is not used by the mainline build, as described in [[kabi]].
- **`suse-kabi-tools`** — `ksymtypes` consolidates/compares genksyms symtypes and `ksymvers` compares symvers with severity rules; used for distribution kABI maintenance.
- **`pahole`** — compare struct layouts from DWARF/BTF directly (`pahole -C struct name vmlinux-old vmlinux-new` or `--compile` outputs).
- **`abidiff --kmi-whitelist`** — compare kernel ABI considering only whitelisted exported symbols; kernel binaries get special handling for `__ksymtab`/`__ksymtab_gpl`.

```bash
# compare exported symbol/CRC catalogues
diff -u old/Module.symvers new/Module.symvers | head -80

# inspect a module's imported versions
modprobe --dump-modversions ./mydriver.ko

# explain why a symbol version changed (kernel build)
KBUILD_SYMTYPES=1 make ...            # generate symtypes during build
scripts/gendwarfksyms --dump-types ... # inspect type strings (version dependent)
ksymtypes compare ... ; ksymvers compare ...
```

## 7. UAPI and userspace library verification

For kernel-to-userspace headers, install two header sets and compare them:

```bash
make headers_install INSTALL_HDR_PATH=/tmp/hdr-old
# build new tree, then:
make headers_install INSTALL_HDR_PATH=/tmp/hdr-new
diff -ru /tmp/hdr-old/include /tmp/hdr-new/include | head -100
```

Remember that textual header diff is not a semantic ABI check: reordering comments/declarations or adding an enum value at the end may be harmless, while changing a field type or ioctl size is not. For typed analysis:

```bash
# library ABI baseline + diff
abidw --out-file libfoo-v0.abi libfoo-v0.so
abidiff libfoo-v0.so libfoo-v1.so

# check exported symbols and versions
readelf --dyn-syms -W libfoo-v1.so
readelf -V libfoo-v1.so
readelf -dW libfoo-v1.so | grep -E 'SONAME|NEEDED'
```

For UAPI structs, compile small tests against both header sets and compare `sizeof`/`offsetof` (and use `pahole` on objects compiled with `-g`); for ioctl command numbers, print the `_IOC` values. Kernel build selftests (for example under `tools/testing/selftests/`) show the pattern of testing new UAPI across native and compat ABIs.

## 8. A practical CI baseline recipe

1. **Build the same configuration twice**: baseline commit and candidate commit, same compiler, same config, same endianness/arch; keep artifacts.
2. **Enable debug info and BTF** for type comparison (`CONFIG_DEBUG_INFO`, `CONFIG_DEBUG_INFO_BTF`, optionally `CONFIG_MODVERSIONS`/`CONFIG_DEBUG_INFO_DWARF5`), and retain unstripped `vmlinux`/modules.
3. **UAPI layer:** `headers_install` each build and diff; compile UAPI layout tests.
4. **Exported symbol layer:** diff `Module.symvers`; treat removed symbols and changed CRCs as required review; additions are usually compatible.
5. **Type layer:** `abidiff --kmi-whitelist ...` or `pahole`/`gendwarfksyms` symtypes; use vendor severity rules if maintaining a kABI.
6. **Userspace libraries:** `abidw` baseline + `abidiff`; check exit bits `4`/`8`; inspect `--leaf-changes-only --impacted-interfaces` for human review.
7. **Archive baselines** with the exact tool versions/configs; compare only runs produced with matching compiler and configuration to avoid false positives.
8. **Allowlist additions** explicitly and fail on unexpected removals/reorders/CRC changes; review every suppression file entry.

## 9. Pitfalls

- **Comparing stripped binaries:** `pahole`/`abidiff` lose type information without DWARF/CTF/BTF and fall back to symbols; keep debug info or do type-free symbol checks deliberately.
- **Compiler/config drift:** different compiler versions, optimization flags, debug formats or `CONFIG` options change padding, inlining and type emission; compare like with like.
- **Ignoring `abidiff` exit bits:** nonzero can mean usage error (2) or tool error (1), not just ABI change (4/8); scripts must decode the bit field.
- **Overusing suppressions:** a suppression file can hide real changes; review entries and keep them narrow.
- **Pahole without a file:** with no file argument `pahole` reads `/sys/kernel/btf/vmlinux`, which describes the **running** kernel, not an arbitrary target build; use `PAHOLE_VMLINUX_BTF_FILENAME` or pass the target image.
- **`Module.symvers` without `CONFIG_MODVERSIONS`:** all CRCs are zero; you only get symbol presence, not signature changes.
- **Treating BTF as a stability contract:** BTF describes actual types; it can change with the kernel. It is an introspection/CO-RE tool, not a guarantee.
- **KABI rules hiding changes:** `__GENKSYMS__` guards, `__kabi_*` reserved fields and `type_string` kABI rules intentionally keep symbol versions stable; a matching CRC does not prove layout/semantic compatibility if the rule was wrong.
- **Wrong layer for the question:** a UAPI header diff says nothing about in-kernel module symbols; `readelf` says nothing about source-level API compatibility.
- **Missing tools:** `abidiff`/`bpftool`/`suse-kabi-tools` may not be installed on a minimal host; plan CI images with explicit tool versions and know which checks are skipped.
- **Huge outputs:** never diff full `pahole --compile` or DWARF dumps without filtering; use `-C`, `--leaf-changes-only`, symbol lists or `--stat`.
- **Non-deterministic paths/debug sections:** build paths, DWARF producer strings and random build-ids can create noise; compare type/ABI data, not raw section bytes.

## Sources

- `pahole(1)` and `pahole --help` — dwarves v1.32 on the authoring host; verified `pahole -C list_head` via `/sys/kernel/btf/vmlinux` and a compiled `-g` demo.
- Libabigail documentation, *abidiff*: <https://sourceware.org/libabigail/manual/abidiff.html>
- Linux kernel documentation, *BPF Type Format (BTF)*: <https://docs.kernel.org/bpf/btf.html>
- Linux kernel documentation, *DWARF module versioning* (`gendwarfksyms`, symtypes, kABI rules): <https://docs.kernel.org/kbuild/gendwarfksyms.html>
- Linux kernel documentation, *Building External Modules* (`Module.symvers`, MODVERSIONS): <https://docs.kernel.org/kbuild/modules.html>
- Linux kernel documentation, *Exporting kernel headers for use by userspace* (`headers_install`): <https://docs.kernel.org/kbuild/headers_install.html>
- `readelf(1)`, `objdump(1)`, `eu-readelf(1)`, `nm(1)` — binutils 2.47 / elfutils on this host; `modprobe(8)` and `man 5 modules.dep` for module metadata commands.
- Documentation fetched on 2026-12-22. `abidiff`, `bpftool`, `abi-dumper` and `suse-kabi-tools` were **not installed** on the authoring host; their behavior is documented from upstream manuals, while `pahole`, `readelf`, `eu-readelf`, `objdump`, `nm`, `gdb` were exercised locally.

## Related

- [[kabi]] — KABI concepts, `Module.symvers`, symbolic CRCs and `gendwarfksyms`
- [[uapi]] — UAPI header rules and `headers_install` compatibility
- [[abi]] — API vs ABI, calling conventions, ELF/SONAME and symbol versions
- [[module_loader]] — where `Module.symvers`, CRCs and signatures are consumed
- [[elf_loader]] — ELF program headers, notes and auxiliary vector semantics
- [[elf_hardening]] — `PT_GNU_*` headers and GNU property notes inspected by `readelf`
- [[debugging_kernel]] — debug info, ftrace, BTF and runtime diagnostics
