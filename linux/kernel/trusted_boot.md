---
aliases:
- trusted boot
- UEFI Secure Boot
- kernel lockdown
- IMA
- EVM
- kernel keyrings
- measured boot
- verified boot
tags:
  - linux
  - kernel
  - security
  - secure-boot
  - lockdown
  - ima
  - evm
  - keyrings
  - tpm
  - abi
  - cheatsheet
---

# Trusted boot: UEFI Secure Boot, kernel lockdown, keyrings and IMA/EVM

> Trusted boot is a chain of separate mechanisms, not one switch: firmware verifies the bootloader/kernel, the kernel optionally locks itself down, and kernel keyrings anchor verification of modules, kexec images, firmware and files.

> **Scope and verification:** this note targets upstream Linux 7.x UAPI/docs (consulted 2026-12-22) and cross-checks the local Linux 7.2.9 system. Local checks were read-only except for a temporary keyctl session key. IMA/EVM and Secure Boot were not enabled on the authoring machine, so those parts are documentation/source verified rather than runtime verified.

## 1. The trust chain

Each link answers a different question:

| Stage | Question | Mechanism |
|---|---|---|
| Firmware | Is the bootloader/kernel allowed to run? | UEFI Secure Boot (`db`, `dbx`, MOK/`shim`) |
| Kernel policy | May userspace modify or read the running kernel? | Lockdown LSM (`integrity` / `confidentiality`) |
| Kernel keys | Which public keys does the kernel trust? | `.builtin_trusted_keys`, `.secondary_trusted_keys`, `.platform`, `.machine`, `.ima`, `.evm` |
| Modules/firmware/kexec | Is this blob signed by a trusted key? | `CONFIG_MODULE_SIG*`, IMA appraisal, signature verification API |
| Files at runtime | Is this file what the system measured/approved? | IMA measurement/appraisal, EVM xattr protection, TPM event log |

```mermaid
flowchart TD
  fw["UEFI firmware + Secure Boot db/dbx"] --> shim["shim / signed bootloader / EFI stub"]
  shim --> kernel["signed kernel image"]
  kernel --> keys["trusted kernel keyrings<br/>builtin + secondary/platform/machine"]
  keys --> mod["module signature check"]
  keys --> kexec["kexec / firmware / policy signatures"]
  keys --> ima["IMA appraisal keys"]
  ima --> files["files + security.ima xattr / appended modsig"]
  evm["EVM key/HMAC"] --> xattrs["security.evm protects xattrs"]
  files --> tpm["TPM PCR extend + event log"]
  xattrs --> tpm
```

Secure Boot proves only that the verified boot chain started. It does not stop `root` from loading an unsigned module, reading `/dev/mem`, or disabling IMA unless the kernel is configured to enforce those policies.

## 2. UEFI Secure Boot

The firmware keeps four main key databases: `PK` (platform key), `KEK` (key exchange keys), `db` (allowed images/keys) and `dbx` (revoked hashes/certificates). Firmware verifies the first-stage bootloader against `db` and refuses anything in `dbx`.

On Linux the kernel can itself be a PE/COFF EFI executable via the EFI stub (`CONFIG_EFI_STUB`); the EFI stub performs bootloader duties and receives `initrd=`/`dtb=` options. Distros commonly use `shim`, which is signed by Microsoft's UEFI CA and verifies the distribution kernel; `shim` also supports Machine Owner Keys (MOK) for locally enrolled keys.

Useful checks (tools may be absent):

```bash
mokutil --sb-state 2>/dev/null || true
ls /sys/firmware/efi/efivars 2>/dev/null | head
cat /sys/kernel/security/lsm
```

Secure Boot state is stored in EFI variables, not in a fixed kernel file path; query it with `mokutil` or `efivar` rather than parsing variable contents by hand. Do not confuse the firmware `db` with the kernel's keyrings: the kernel imports/links trusted keys according to configuration and architecture code, and the resulting state visible in `/proc/keys` is what matters at runtime.

## 3. Kernel lockdown

Lockdown is an LSM that restricts kernel features after boot. It is built with `CONFIG_SECURITY_LOCKDOWN_LSM`; `CONFIG_SECURITY_LOCKDOWN_LSM_EARLY` enables it early enough to enforce boot parameters; `CONFIG_LOCK_DOWN_KERNEL_FORCE_{NONE,INTEGRITY,CONFIDENTIALITY}` chooses the default. Selecting lockdown also selects module signing support when modules are enabled.

Modes, in increasing strength:

| Mode | Meaning |
|---|---|
| `none` | No lockdown restrictions |
| `integrity` | Disable features that let userspace modify the running kernel |
| `confidentiality` | Also disable features that let userspace extract confidential kernel information |

Activation methods:

- kernel command line: `lockdown=integrity` or `lockdown=confidentiality`;
- LSM list: `lsm=...,lockdown,...` (the man page notes `lockdown` must be in the active LSM list);
- kernel configuration force options;
- securityfs: read/write `/sys/kernel/security/lockdown` (root, and only in the stronger direction; lockdown is irreversible until reboot).

```bash
cat /sys/kernel/security/lockdown
# [none] integrity confidentiality
```

Brackets mark the active mode. On the authoring system the file reported `[none] integrity confidentiality` and `/sys/kernel/security/lsm` listed `capability,landlock,lockdown,yama,bpf`; lockdown was present but not active.

The baseline coverage documented by `kernel_lockdown(7)` includes restrictions on:

- direct kernel-image access devices (`/dev/mem`, `/dev/kmem`, `/dev/kcore`, `/dev/ioports`);
- BPF and kprobes;
- module parameters that directly set hardware parameters, direct PCI BAR access, x86 `ioperm`/`iopl`, console `KD*IO` ioctls, `TIOCSSERIAL`, MSR writes, PCMCIA CIS replacement, ACPI table overrides/RDSP/custom methods/error injection;
- unsigned modules and unsigned `kexec` images (waived when IMA appraisal vouches for the file);
- unencrypted hibernation;
- debugfs;
- IMA secure-boot appraisal rules (the `secure_boot` policy rules must be added in secure-boot lockdown mode).

Actual restrictions are emitted as `Lockdown: <comm>: <reason> is restricted; see man kernel_lockdown.7`. Treat `integrity` as the minimum for a locked-down kernel and `confidentiality` as the mode for secrets/attestation-sensitive systems; verify exact behavior on the kernel version you ship.

## 4. Kernel keyrings

The key retention service (`CONFIG_KEYS`) stores keys and keyrings in kernel memory. A key has a type, description, payload, owner, permissions and optional expiry. Keyrings are keys that link to other keys; searches walk a keyring tree.

Common key types: `keyring`, `user`, `logon` (payload not readable from userspace), `big_key`, `asymmetric` (X.509 public keys used by verification), and `trusted`/`encrypted` (often TPM-backed or encrypted payloads). Names beginning with `.` are reserved for kernel keyrings.

Process keyring families (`keyrings(7)`):

| Keyring | Lifetime/inheritance |
|---|---|
| thread | per thread; discarded/replaced across clone/exec |
| process | shared by threads of a process; replaced on fork/exec unless `CLONE_THREAD` |
| session | inherited across fork/exec; can be replaced with `keyctl session`/`PR_JOIN_SESSION_KEYRING` |
| user | per UID; persistent user keyring |
| user-session | default session keyring for a UID |
| `KEY_SPEC_*` ids | `-1` thread, `-2` process, `-3` session, `-4` user, `-5` user-session, `-6` group placeholder, `-7` request-key auth, `-8` requestor |

Kernel trust keyrings include `.builtin_trusted_keys` (keys compiled into the kernel via `CONFIG_SYSTEM_TRUSTED_KEYS` plus the module-signing public key), `.secondary_trusted_keys` (links builtin plus platform/machine keys depending on configuration), `.platform` (platform/firmware keys), `.machine` (machine-owner keys), and `.ima`/`.evm` for integrity appraisal. Exact linkage depends on kernel configuration and firmware; inspect `/proc/keys` instead of assuming.

Permissions have four masks — possessor, user, group, other — and six rights: view, read, write, search, link, setattr. `root` or a key owner can change attributes; adding a key to `.builtin_trusted_keys` requires the new X.509 certificate to be signed by a key already trusted there (module-signing docs).

Short `keyctl` tour (run in an isolated session keyring to avoid polluting the login keyring):

```bash
keyctl show
keyctl list @u
keyctl list @s
keyctl session - sh -c '
  id=$(keyctl padd user qoder:demo @s <<<"secret-value")
  keyctl print "$id"
  keyctl show
'
```

On the authoring system this created `user: qoder:demo` inside an anonymous session keyring and `keyctl print` returned the hex payload (`:hex:...`). `/proc/keys` showed the session/user keyrings; quotas live in `/proc/key-users` and `/proc/sys/kernel/keys/{maxkeys,maxbytes,root_maxkeys,root_maxbytes}`.

## 5. Module signing and IMA/EVM

### Module signing

`CONFIG_MODULE_SIG` enables X.509-based module signatures; current kernel docs describe RSA, NIST P-384 ECDSA and NIST ML-DSA support with SHA-2/SHA-3 hashes. `CONFIG_MODULE_SIG_FORCE` or `module.sig_enforce=1` rejects unsigned/untrusted modules; otherwise unsigned modules load and taint the kernel (flag `E`). A malformed signature block is rejected even in permissive mode. Signing is performed at `modules_install` with `CONFIG_MODULE_SIG_ALL` or manually:

```bash
scripts/sign-file sha512 kernel-signkey.priv kernel-signkey.x509 module.ko
```

The signature is appended after the ELF file, not inside an ELF section; `~Module signature appended~.` marks its presence, but only cryptographic verification proves validity. Stripping or relinking a signed module invalidates it. The private key should be removed from the build tree after signing. See [[module_loader]] for the full load path and [[kabi]] for why a signing key alone does not solve symbol/version compatibility.

### IMA: measurement and appraisal

IMA (`CONFIG_IMA`, `CONFIG_IMA_APPRAISE`, `CONFIG_IMA_APPRAISE_MODSIG`) has three activities:

- **measure**: hash files at hooks and extend a TPM PCR/record the event log;
- **appraise**: compare a file's hash/signature against `security.ima` (or an appended module signature when `modsig` is allowed) and deny access on mismatch;
- **audit**: record policy decisions in the audit log.

Policy rules select an action and conditions. The exact grammar is an ABI (`Documentation/ABI/testing/ima_policy`); core actions are `measure`, `dont_measure`, `appraise`, `dont_appraise`, `audit`, `dont_audit`, `hash`, `dont_hash`. Conditions include `func=`, `mask=`, `fsmagic=`, `fsuuid=`, `uid=`, `euid=`, `gid=`, `egid=`, `fowner=`, `fgroup=`, and LSM labels; options include `appraise_type=imasig|modsig`, `appraise_algos=`, `keyrings=`, `digest_type=verity`, `template=`, `pcr=`.

Important `func` hooks: `BPRM_CHECK` (exec), `MMAP_CHECK` (executable mmap), `FILE_CHECK`, `MODULE_CHECK`, `FIRMWARE_CHECK`, `KEXEC_KERNEL_CHECK`, `KEXEC_INITRAMFS_CHECK`, `KEXEC_CMDLINE`, `POLICY_CHECK`, `KEY_CHECK`, `CRITICAL_DATA`, `SETXATTR_CHECK`.

Built-in boot policies (`ima_policy=`): `tcb` (measures executed/mapped binaries, root-read files, modules, firmware, policy), `appraise_tcb` (appraises root-owned files), `secure_boot` (appraises modules, firmware, kexec kernel and policy using signatures), `fail_securely`, `critical_data`. `ima_appraise=` accepts `off`, `enforce`, `fix`, `log`; `ima_hash=` selects the digest algorithm.

```text
# example: measure execution, appraise signed modules, skip pseudo-filesystems
dont_measure fsmagic=0x9fa0          # proc
dont_appraise fsmagic=0x9fa0
measure func=BPRM_CHECK mask=MAY_EXEC
measure func=MMAP_CHECK mask=MAY_EXEC
appraise func=MODULE_CHECK appraise_type=imasig
```

Policy sources and paths:

- boot-time custom policy: `/etc/ima/ima-policy` (loaded early; a malformed or empty policy can prevent boot);
- runtime securityfs: `/sys/kernel/security/ima/policy` (readable if `CONFIG_IMA_READ_POLICY`; writing rules/appending depends on `CONFIG_IMA_WRITE_POLICY` and whether a policy is signed);
- measurement/violation files are under securityfs `ima/` (for example `ascii_runtime_measurements`, `binary_runtime_measurements`, `violations`); verify exact files on the running kernel.

Test a policy by writing it to a temporary file and loading it via `/sys/kernel/security/ima/policy` before making it boot-time, and remember SELinux labels can make a policy fail after a later reboot. Do not appraise pseudo-filesystems (procfs, sysfs, debugfs, securityfs, cgroupfs, tmpfs, FUSE unless policy allows it); they do not support normal xattrs or stable content.

### EVM: protecting xattrs

EVM (`CONFIG_EVM`) protects security-relevant extended attributes, including `security.ima`, with a keyed HMAC or signature stored in `security.evm`. It complements IMA: IMA protects file contents, EVM protects metadata/xattrs. The `evmctl` utility from `ima-evm-utils` creates/signs these xattrs and loads keys; it was not installed on the authoring machine. Boot parameter `evm=fix` allows `security.evm` to be updated regardless of its current integrity state, analogous to `ima_appraise=fix`; do not confuse `fix` mode with enforcement.

### TPM and attestation

Measurements can be extended into TPM PCRs and read later via the TPM event log. A verifier checks the event log against an expected list and validates a TPM quote (a signed set of PCR values) against a nonce. IMA measurement is not attestation by itself; without a verifier comparing the log to a policy/allow-list, measurement only records what happened.

## 6. Diagnostics and local verification

```bash
# active LSMs and lockdown state
cat /sys/kernel/security/lsm
cat /sys/kernel/security/lockdown

# firmware Secure Boot state (if installed)
mokutil --sb-state 2>/dev/null || true

# keyrings visible to the calling user
keyctl show 2>/dev/null || true
cat /proc/keys 2>/dev/null | head

# IMA/EVM state and messages
ls /sys/kernel/security/ima 2>/dev/null || echo "IMA securityfs not present"
dmesg | grep -iE 'lockdown|ima|evm|module verification|secure boot' || true
```

Local observations on the authoring machine (Linux 7.2.9): lockdown LSM was active in the LSM list with mode `none`; `/sys/kernel/security/ima` did not exist (IMA was not enabled in that kernel); `keyctl` worked and supported persistent keyrings, DH and public-key operations; `/sys/kernel/security/tpm0` existed but no TPM attestation workflow was tested.

## 7. Pitfalls

- **Treating Secure Boot as module signing:** Secure Boot does not automatically verify loadable modules. Enforce `CONFIG_MODULE_SIG_FORCE`/`module.sig_enforce=1` and sign modules.
- **Assuming lockdown is enabled by Secure Boot alone:** activation depends on kernel config, command line, LSM ordering, and userspace policy. Check `/sys/kernel/security/lockdown`.
- **Trying to downgrade lockdown:** writing `none` cannot undo `integrity`/`confidentiality`; the transition is one-way until reboot. Test the strictest mode on a non-production boot first.
- **Locking down and then needing debugging:** lockdown blocks BPF/kprobes/debugfs/`/dev/mem`; plan for a debug/recovery boot instead of trying to bypass it.
- **Malformed IMA policy:** empty or syntactically invalid `/etc/ima/ima-policy` can block boot. Test policy at runtime first and keep a recovery kernel/initrd.
- **Appraising pseudo-filesystems or frequently changing files:** procfs/sysfs/debugfs/cgroups/FUSE lack normal xattrs or stable contents; add `dont_appraise` rules and exclude logs/databases from measurement.
- **Treating `security.ima` and `security.evm` as interchangeable:** IMA covers file contents; EVM covers xattrs. Modifying xattrs or restoring files without updating signatures breaks appraisal.
- **Signing an ELF object after stripping:** module signatures cover the whole file and live outside ELF; strip first, sign last.
- **Reusing a module-signing key across incompatible kernels:** use `CONFIG_MODVERSIONS` or distinct `EXTRAVERSION`/`LOCALVERSION`; a valid signature says nothing about kABI compatibility.
- **Trusting the wrong keyring:** `.builtin_trusted_keys` is not writable by arbitrary root keys; new keys must be signed by already-trusted keys. Inspect `/proc/keys` and policy `keyrings=` options.
- **Forgetting TPM/verifier side:** measurements without an attested event log/quote are not proof; an attacker who can change the log or verifier state can hide changes.
- **Old keyring names in scripts:** keyring names and delegation options change with kernel config; discover them from `/proc/keys` and `securityfs` instead of hardcoding old distro names.

## Sources

- `kernel_lockdown(7)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man7/kernel_lockdown.7.html>
- `keyrings(7)` — key types, keyring inheritance, possession, permissions, `/proc/keys`: <https://man7.org/linux/man-pages/man7/keyrings.7.html>
- `keyctl(1)` — command syntax and examples: <https://man7.org/linux/man-pages/man1/keyctl.1.html>
- Linux kernel documentation, *Kernel Key Retention Service*: <https://docs.kernel.org/security/keys/core.html>
- Linux kernel documentation, *Kernel module signing facility*: <https://docs.kernel.org/admin-guide/module-signing.html>
- Linux kernel documentation, *Digital Signature Verification API*: <https://docs.kernel.org/security/digsig.html>
- Linux kernel ABI documentation, `Documentation/ABI/testing/ima_policy`: <https://raw.githubusercontent.com/torvalds/linux/master/Documentation/ABI/testing/ima_policy>
- Linux kernel documentation, *IMA Policy* (IMA project docs): <https://ima-doc.readthedocs.io/en/latest/ima-policy.html>
- Linux kernel documentation, *Kernel Self-Protection*: <https://docs.kernel.org/security/self-protection.html>
- Linux kernel command-line parameters (`lockdown=`, `ima_policy=`, `ima_appraise=`, `evm=`, `module.sig_enforce=`, `efi=`): <https://docs.kernel.org/admin-guide/kernel-parameters.html>
- Kernel source checked for keyring names: `certs/system_keyring.c`, `security/lockdown/lockdown.c`, `security/lockdown/Kconfig`.
- Local verification on Linux 7.2.9: `/sys/kernel/security/lsm`, `/sys/kernel/security/lockdown`, `keyctl show`/`padd`/`print` in an anonymous session keyring, `/proc/keys`, `/sys/kernel/security/tpm0`.

## Related

- [[module_loader]] — `init_module`/`finit_module`, `.ko` layout, module signature enforcement
- [[elf_hardening]] — kernel/toolchain hardening and GNU property notes for user binaries
- [[livepatch]] — signed livepatch modules and kernel text modification restrictions
- [[kabi]] — why module signatures and kABI/version checks solve different problems
- [[uapi]] — stable userspace ABI rules for `keyctl`/securityfs/IMA interfaces
- [[elf_loader]] — `kexec`/ELF image loading and firmware/kernel boot path
- [[debugging_kernel]] — tracing and debugging surfaces restricted by lockdown
- [[syscalls]] — syscall boundary, `keyctl`/`add_key`/`request_key` and capability checks
