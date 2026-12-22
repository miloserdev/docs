---
aliases:
- KAPI
- KABI
- kernel ABI
- kernel API
- kABI stablelist
- exported symbols and module versioning
tags:
  - linux
  - kernel
  - abi
  - kabi
  - kapi
  - modules
  - symbols
  - cheatsheet
---

# KAPI and KABI: kernel APIs, exported symbols and module compatibility

> Upstream Linux has no stable in-kernel API or binary module ABI; distributions add a narrower, policy-defined kABI contract on top of exported symbols, symbol versions and patches

## 1. Five terms that are easy to mix up

| Term | Boundary | Source or binary? | Upstream stability |
|---|---|---|---|
| **API** | General term: functions, types, macros called by source code | Source | Depends on the interface; recompile callers when it changes |
| **ABI** | General term: calling convention, data layout, symbol meaning between already-built code | Binary | Depends on the interface; existing binaries break when it changes |
| **KAPI** | In-kernel C API: headers, functions, structs and macros used by kernel code and modules | Source | Not stable upstream; changes with the kernel |
| **KABI** | In-kernel binary interface used by loadable modules, especially in vendor kernels: exported symbols, their versions and type/meaning contracts | Binary | Not stable upstream; distributions may guarantee a subset for a product lifetime |
| **UAPI** | Userspace API/ABI exposed by the kernel: syscalls, ioctls, netlink, sysfs/procfs contracts and `include/uapi/` headers | Both | Backwards compatible for userspace; treated as a near-sacred contract |

"KAPI" and "KABI" are not separate kernel subsystems. They are terms used by kernel and distribution engineers to distinguish:

- **KAPI** — the source-level programming interface you compile against (for example `kmalloc()`, `struct file`, `EXPORT_SYMBOL` visibility, kernel headers).
- **KABI** — the binary-level contract a previously compiled `.ko` needs at load time: symbol names, symbol versions/CRCs, struct layout and semantics that the module was built against, plus the running kernel's config and architecture.

KABI is sometimes written "kABI" in distribution documentation. It is **not** the userspace syscall ABI; the latter is documented separately in [[uapi]] and [[abi]].

```mermaid
flowchart LR
  app["userspace program"] -->|"syscall / ioctl / netlink / sysfs"| uapi["UAPI<br/>backwards-compatible userspace ABI"]
  uapi --> core["kernel core"]
  mod["loadable module .ko"] -->|"imported symbols, CRCs,<br/>vermagic, namespaces"| kabi["KABI<br/>in-kernel binary contract"]
  kabi --> core
  inkernel["in-tree kernel code"] -->|"C headers, types, macros"| kapi["KAPI<br/>in-kernel source API"]
  kapi --> core
```

The diagram is about contracts, not about where code executes: every box except the userspace program is kernel or module code.

## 2. The upstream position: no stable kernel API or ABI

The kernel's own statement is *The Linux Kernel Driver Interface* (`stable-api-nonsense`), written by Greg Kroah-Hartman. Its central points, paraphrased:

- Linux **does not have a binary kernel interface and does not have a stable kernel source interface** for in-kernel drivers.
- The **userspace** interface (syscalls) is different: it is very stable and old userspace binaries are expected to keep working.
- Binary compatibility is impossible to promise across the whole ecosystem because:
  - compiler version and flags affect struct alignment and whether functions are inlined;
  - kernel build options change which fields exist, whether locks or other code compile away, and memory alignment;
  - Linux supports many CPU architectures, and binaries are architecture-specific.
- Internal interfaces are refactored continuously as bugs, security issues and better designs are found; all in-tree users are fixed in the same change.
- If internal interfaces had to remain stable, obsolete and unsafe designs would have to be preserved, and security fixes would be harder.
- The recommended solution for a driver that must remain working is to get it into the mainline kernel tree; in-tree code is fixed by whoever changes the interface.

So an out-of-tree module is coupled to one kernel build. The usual options are rebuilding it for each kernel (DKMS or a vendor's module package) or relying on a distribution's explicitly limited kABI guarantee.

## 3. Exported symbols: what a module actually links against

A module cannot call arbitrary kernel functions. It can only reference symbols the kernel (or another module) **exports** with the `EXPORT_SYMBOL` family of macros.

| Macro | Export behavior |
|---|---|
| `EXPORT_SYMBOL(sym)` | Export to all modules |
| `EXPORT_SYMBOL_GPL(sym)` | Export only to modules with a GPL-compatible license |
| `EXPORT_SYMBOL_NS(sym, "NS")` | Export into a symbol namespace (not GPL-only) |
| `EXPORT_SYMBOL_NS_GPL(sym, "NS")` | Export into a namespace, GPL-only |
| `EXPORT_SYMBOL_FOR_MODULES(sym, "mod1,mod-*")` | GPL-only and restricted to named modules (tail globs allowed); cannot be imported by arbitrary modules |

`DEFAULT_SYMBOL_NAMESPACE` can assign a default namespace to all `EXPORT_SYMBOL()`/`EXPORT_SYMBOL_GPL()` expansions in a subsystem or compilation unit; an explicit namespace argument still wins.

### Symbol namespaces

Symbol namespaces structure the exported surface (for example `USB_STORAGE`, `USB_COMMON`) and limit accidental use. A module that imports a namespaced symbol must declare the import:

```c
/* exporter side */
EXPORT_SYMBOL_NS(usb_stor_suspend, "USB_STORAGE");

/* consumer module side */
MODULE_IMPORT_NS("USB_STORAGE");
```

At module load time the kernel checks each referenced symbol against its namespace and the module's imported namespaces. By default a missing import causes the load to be rejected with `EINVAL`; `CONFIG_MODULE_ALLOW_MISSING_NAMESPACE_IMPORTS=y` relaxes this to a warning. `modpost` also warns at build time if a module uses a namespaced symbol without importing it. `make nsdeps` can add missing `MODULE_IMPORT_NS()` statements automatically for in-tree and external module builds.

Imports are visible in module metadata and sysfs:

```bash
modinfo drivers/usb/storage/ums-karma.ko | grep import_ns
# import_ns:      USB_STORAGE
cat /sys/module/ums_karma/import_ns
# USB_STORAGE
```

`EXPORT_SYMBOL_FOR_MODULES(preempt_notifier_inc, "kvm,kvm-*")` restricts a symbol to modules whose names match the list; its namespace cannot be imported. Missing namespaces are checked independently from symbol version CRCs, so a module can fail for either reason.

### Module.symvers

During a kernel build, `modpost` produces `Module.symvers`, the symbol-version catalogue for the build. Each line has five tab-separated fields:

```text
<CRC>       <Symbol>        <Module>                         <Export Type>     <Namespace>
0xe1cc2a05  usb_stor_suspend drivers/usb/storage/usb-storage EXPORT_SYMBOL_GPL USB_STORAGE
```

- The CRC is `0x00000000` when the kernel was built without `CONFIG_MODVERSIONS`.
- The export type records `EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`, namespace variants, etc.
- The namespace field is empty if the symbol has no namespace.
- `Module.symvers` lists exported symbols from `vmlinux` and all compiled modules; external module builds read the kernel tree's `Module.symvers` in `modpost` to resolve symbols and detect missing ones.
- When external modules export symbols used by another external module, build them together under one top-level kbuild file or pass `KBUILD_EXTRA_SYMBOLS` to `modpost`.

## 4. Module versioning: vermagic and CRCs

### Vermagic

Every module carries a `vermagic` string in `.modinfo`. It encodes the kernel release plus configuration traits that affect module compatibility, such as `SMP`, `preempt`, `mod_unload` and `retpoline`. The loader rejects a module whose vermagic does not match the running kernel.

```text
$ modinfo /lib/modules/7.2.9-1-MANJARO/kernel/arch/x86/crypto/aegis128-aesni.ko.zst
license:        GPL
depends:        aead
retpoline:      Y
vermagic:       7.2.9-1-MANJARO SMP preempt mod_unload
```

`modinfo -F vermagic file.ko` prints just the compatibility string; `uname -r` gives the release part. On systems with compressed modules (`.ko.zst`), `modinfo` reads the compressed file directly; for `readelf` or `nm` you must decompress it first (`zstd -dc module.ko.zst > module.ko`).

### Symbol CRCs and `CONFIG_MODVERSIONS`

Vermagic is coarse: two kernels with the same release/config traits can still have different exported type signatures. `CONFIG_MODVERSIONS` adds a per-symbol consistency check:

- For every exported symbol, a CRC is derived from the symbol's full prototype/type signature.
- The kernel stores its CRCs and `Module.symvers` records them.
- A module built against those headers carries the CRCs of the symbols it imports; at load time a CRC mismatch causes the module to be rejected.
- `modpost` performs the build-time symbol resolution and records imported CRCs in the module's version sections.

The kernel documents two storage formats:

| Config | Where imports are stored | Notes |
|---|---|---|
| `CONFIG_BASIC_MODVERSIONS` (default with `CONFIG_MODVERSIONS`) | `__versions` section of the importing module | Symbol name + CRC; symbol names up to 64 bytes |
| `CONFIG_EXTENDED_MODVERSIONS` | `__version_ext_names` and `__version_ext_crcs` sections | Required when both `CONFIG_MODVERSIONS` and Rust are enabled; handles long symbol names |

For exports, the kernel build stores symbol metadata in the `__ksymtab` family and related string/flag tables (`__ksymtab_strings` holds names and namespaces), and CRCs in `__kcrctab` when `CONFIG_MODVERSIONS` is enabled.

Traditionally CRCs are generated by **genksyms** from preprocessed source; with `CONFIG_GENDWARFKSYMS` and `CONFIG_DEBUG_INFO`, **gendwarfksyms** derives them from DWARF debug information, which also works for Rust where source preprocessing does not expose the final ABI. `KBUILD_SYMTYPES=1` emits symtypes files describing the types behind exported symbols, useful for diagnosing *why* a CRC changed.

```mermaid
flowchart TD
  load["insmod / modprobe / finit_module"] --> vm{"vermagic matches?"}
  vm -->|no| reject1["load refused<br/>Invalid module format"]
  vm -->|yes| sym{"all imported symbols<br/>present and allowed?"}
  sym -->|"missing symbol, GPL-only<br/>or missing namespace"| reject2["load refused<br/>Unknown symbol / EINVAL"]
  sym -->|yes| crc{"MODVERSIONS CRCs<br/>match?"}
  crc -->|no| reject3["load refused<br/>disagrees about version of symbol"]
  crc -->|yes| init["module_init() runs"]
```

This is a logical summary; the loader and `modpost` enforce the checks at different stages, and exact error text varies by kernel version.

### Limits of version checks

CRC checking catches a changed type signature **if** `CONFIG_MODVERSIONS` is enabled and the module was built against matching headers. It does not prove semantic compatibility:

- the same layout can have different behavior, locking rules or lifetime expectations;
- `vermagic` does not catch every configuration difference;
- a module built against stale headers without `MODVERSIONS` can load and corrupt memory;
- a vendor kABI rule can intentionally hide a layout change from the CRC, so the version matches while the ABI only remains safe if the rule is correct;
- a module built for another compiler/config/architecture may still mismatch at the binary level.

## 5. Vendor kABI: distributions add a guarantee upstream does not make

Because upstream has no kABI, enterprise distributions define their own policy for out-of-tree drivers. The mechanisms are downstream patches, symbol lists and comparison tools, not a change to the upstream rules.

### Red Hat Enterprise Linux: stablelist

Red Hat's kABI is the set of in-kernel symbols used by drivers and other modules. The `kernel-abi-stablelists` package ships architecture-specific reference lists such as:

```text
/lib/modules/kabi-rhel84/kabi_stablelist_x86_64
/lib/modules/kabi-rhel84/kabi_stablelist_aarch64
```

According to Red Hat's knowledge base:

- RHEL 7 and 8: a stablelist is valid for a major release; once a symbol is in kABI for that major release, it is not removed and its meaning does not change during the major release lifecycle.
- RHEL 9: each minor release has a unique stablelist valid throughout that minor release's lifecycle.
- Red Hat recommends rebuilding kernel modules for each minor release.
- `non-stablelist` symbols are generally left alone in errata, but compatibility within a minor release is not guaranteed; changing them is not considered kABI breakage.
- In rare critical security cases a stablelist symbol may still have to change, with partner notification.
- Package names have changed across releases: `kabi-whitelists`, `kernel-abi-whitelists`, `kernel-abi-stablelists`; the reference files live under `/lib/modules/kabi-*`.

### SUSE: service-pack stability, comparison tools

SUSE's published policy is different:

- Keep the kernel ABI stable for the lifetime of each **service pack**; modules built for a service pack remain compatible with update kernels to that service pack.
- Across service packs or major versions there is no general kABI guarantee; modules must be rebuilt for the new service pack.
- SUSE does not use a narrow whitelist: it generally keeps virtually all symbols unchanged for the shorter support window, with rare exceptions for symbols that make no sense for external modules.
- SUSE's `suse-kabi-tools` project provides `ksymtypes` (work with genksyms-produced symtypes files: consolidate and compare) and `ksymvers` (compare symvers data with severity rules). Distribution builds compare the new build's `Module.symvers` and consolidated symtypes against frozen references and report changed exports and the types behind them.

### What both models have in common

- The upstream kernel still has no stable KABI; the guarantee is a **distribution product promise** with a scope (major release, minor release or service pack).
- Only a listed/limited surface or a fixed support window is covered; symbols outside the policy can change.
- Maintaining kABI requires downstream discipline: reserved fields, carefully reviewed backports and tools that compare symbol types/CRCs across builds.
- Even vendor guarantees expect module rebuilds at defined boundaries, and recommend upstreaming drivers where possible.

## 6. How distributions keep a kABI stable

The `gendwarfksyms` documentation describes the current upstream tooling used by distributions for kABI-preserving changes. The `--stable` mode and `KBUILD_GENDWARFKSYMS_STABLE=1` are gated and are **not** used for the mainline kernel build.

Typical techniques:

- **Reserve space in exported structs** for future members. Reserved names starting with `__kabi_reserved` are left out of symbol-version calculation; later the reserved member can be replaced by a union that keeps the original name/type for versioning while using the new member at runtime.
- **Hide members added into alignment holes** with a union whose first member is named starting with `__kabi_ignored`; this keeps the struct size and symbol version unchanged while making the new member available to code built against the new headers.
- **Rename-preserve patterns** using `__kabi_renamed*` names when replacing an existing member without changing its version contribution.
- **Explicit gendwarfksyms rules** in the `.discard.gendwarfksyms.kabi_rules` section:
  - `declonly` — treat a type as declaration-only even if debug information contains a definition;
  - `enumerator_ignore` — hide added enum values from version calculation;
  - `enumerator_value` — override an enumerator's value for versioning;
  - `byte_size` — override a struct's size used in versions when appending members;
  - `type_string` — override the full type string for a type or symbol (last resort).
- **Classic genksyms guard:** `#ifndef __GENKSYMS__` hides code changes from preprocessor-based CRC calculation. With `gendwarfksyms` this trick does not work because it analyzes object DWARF; the rules above replace it.

These are tools for symbol-version stability, not magic permission to break layout: the author must ensure the actual binary layout and semantics remain compatible for already-built modules.

## 7. Inspecting kABI on a running system

```bash
# kernel release and verification strings
uname -r
modinfo -F vermagic /path/to/module.ko
modinfo -F import_ns /path/to/module.ko
modinfo /path/to/module.ko

# imported namespaces of a loaded module
cat /sys/module/<module_name>/import_ns

# inspect ELF sections (decompress .zst modules first)
zstd -dc /path/to/module.ko.zst > /tmp/module.ko
readelf -SW /tmp/module.ko | grep -E '__ksymtab|__kcrctab|__versions|__version_ext|__ksymtab_strings|\.modinfo'

# build an external module against the running kernel headers
make -C /lib/modules/$(uname -r)/build M=$PWD modules
make -C /lib/modules/$(uname -r)/build M=$PWD nsdeps
```

The kernel build tree's `Module.symvers` is what `modpost` reads for external builds (`/lib/modules/$(uname -r)/build/Module.symvers` when the distribution ships it). `/proc/kallsyms` lists kernel symbols for debugging, but it is not the export/version catalogue and should not be treated as a KABI specification.

| Typical failure | Usual cause |
|---|---|
| `Invalid module format` | Vermagic mismatch (release, config traits, compiler/ABI mismatch), wrong architecture or corrupted module |
| `Unknown symbol` / load rejected with `EINVAL` | Symbol not exported, missing `MODULE_IMPORT_NS()`, or GPL-only symbol used by a non-GPL module |
| `disagrees about version of symbol` | `CONFIG_MODVERSIONS` CRC mismatch: the module was built against different exported type signatures |
| Module loads but crashes or corrupts memory | No compiler/ABI/semantic compatibility check caught it, or a kABI rule hid a real break |

## 8. Pitfalls

- **Treating `EXPORT_SYMBOL` as a stable ABI:** an exported symbol can change or be removed in the next release; only a vendor stablelist or a defined support window changes that.
- **Assuming `CONFIG_MODVERSIONS` is enabled:** without it, stale out-of-tree modules may load with incompatible layouts; check the kernel config and `Module.symvers` CRCs.
- **Matching vermagic is not enough:** config/compiler/type/semantic differences can still break a module.
- **Forgetting `MODULE_IMPORT_NS()`:** namespaced symbols require imports; `modpost` warns and the loader rejects with `EINVAL` unless the kernel is built to only warn.
- **Using a GPL-only symbol from a proprietary module:** `EXPORT_SYMBOL_GPL` is unavailable to non-GPL-compatible modules; `MODULE_LICENSE` is part of the interface.
- **Confusing vendor kABI with upstream:** RHEL stablelists and SUSE service-pack policies are guarantees from the distribution, with different scopes and rebuild rules.
- **Assuming stablelist covers everything:** Red Hat explicitly distinguishes stablelist from non-stablelist symbols; SUSE keeps nearly all symbols stable for a service pack but not across service packs.
- **Overusing `type_string` or `__GENKSYMS__` guards:** these hide a change from version calculation; if the layout or semantics really changed, the module can load and fail later.
- **Testing with one architecture/build:** kABI and module compatibility depend on architecture, config, compiler and word size; check the target build, not only a dev machine.
- **Reading `/proc/kallsyms` as an ABI:** it exposes all symbols for diagnostics; it is not a promise of export or version compatibility.

## Sources

- Linux kernel documentation, *The Linux Kernel Driver Interface* (`stable-api-nonsense`): <https://docs.kernel.org/process/stable-api-nonsense.html>
- Linux kernel documentation, *Building External Modules* (`Module.symvers`, module versioning): <https://docs.kernel.org/kbuild/modules.html>
- Linux kernel documentation, *Symbol Namespaces*: <https://docs.kernel.org/core-api/symbol-namespaces.html>
- Linux kernel documentation, *DWARF module versioning* (`gendwarfksyms`, kABI rules): <https://docs.kernel.org/kbuild/gendwarfksyms.html>
- Red Hat Knowledgebase, *What is Kernel Application Binary Interface (kABI)?* (updated 2024-08-29): <https://access.redhat.com/kb/444773>
- SUSE, *SUSE Kernel ABI Stability*: <https://drivers.suse.com/doc/SolidDriver/SUSE_Kernel_ABI_Stability.html>
- SUSE, *suse-kabi-tools* (`ksymtypes`, `ksymvers`): <https://github.com/SUSE/suse-kabi-tools>
- Local verification: `modinfo` on `/lib/modules/7.2.9-1-MANJARO/kernel/arch/x86/crypto/aegis128-aesni.ko.zst` (vermagic and ELF section layout); kernel documentation fetched on 2026-12-22 (docs version 7.4.0).

## Related

- [[abi]] — overview of API vs ABI, syscall conventions, struct layout and ELF/SONAME symbol versions
- [[uapi]] — userspace ABI headers, `headers_install` and stable interface rules
- [[kernel_modules]] — building, loading and inspecting modules; vermagic in practice
- [[module_loader]] — the `finit_module`/`delete_module` path, signature enforcement and `module_init()`
- [[livepatch]] — replacing kernel functions at runtime without rebooting
- [[abi_tools]] — inspecting and diffing symbols, DWARF/BTF types and symvers
- [[syscalls]] — the userspace syscall boundary and `SYSCALL_DEFINE`
- [[character_devices]] — ioctl commands and 32-bit compat as a UAPI problem
- [[netlink]] — TLV-based UAPI that avoids struct-layout fragility
- [[sysfs]] — stable kernel-to-userspace attribute ABI and `Documentation/ABI`
- [[cross_platform_build]] — why the target architecture and prepared kernel tree define a different ABI
