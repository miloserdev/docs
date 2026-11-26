---
aliases:
- kernel panic example
- oops analysis
- faddr2line
- ramoops
tags:
  - linux
  - kernel
  - panic
  - oops
  - debugging
  - pstore
  - kdump
  - example
---

# Diagnosing a kernel panic
> a NULL dereference on purpose, an annotated oops, and the three ways to get the trace back after the machine dies

## 1. What the example builds

A module that dereferences a NULL pointer in its init function:

```c
// SPDX-License-Identifier: GPL-2.0
#include <linux/module.h>

static int __init crash_demo_init ( void )
{
	int *p = NULL;
	int val;

	pr_info ( "crash_demo: about to dereference NULL\n" );
	val = *p;
	return val;
}

static void __exit crash_demo_exit ( void )
{
}

module_init ( crash_demo_init );
module_exit ( crash_demo_exit );
MODULE_LICENSE ( "GPL" );
MODULE_DESCRIPTION ( "NULL dereference for oops analysis" );
```

How the failure presents depends on one sysctl:

```bash
# default: the oops kills insmod, the kernel survives (tainted)
echo 0 | sudo tee /proc/sys/kernel/panic_on_oops
sudo insmod crash_demo.ko

# panic: the whole machine goes down, use pstore or kdump to capture
echo 1 | sudo tee /proc/sys/kernel/panic_on_oops
sudo insmod crash_demo.ko
```

`oops=panic` on the kernel command line has the same effect as `panic_on_oops=1`, and `panic=10` reboots ten seconds after the panic.

This note is the practical companion to [[debugging_kernel]]: that one covers the debugging toolkit (dynamic debug, ftrace, KASAN, kgdb); this one is about the crash itself.

## 2. Oops, panic, BUG, WARN

| Event | What happens | Fatal? |
| --- | --- | --- |
| `WARN()` | splat, stack trace, kernel tainted | no, execution continues |
| `BUG()` | oops: current task is killed | usually, often followed by a panic |
| oops (NULL deref, bad access) | current task killed, `panic_on_oops` decides | no by default |
| panic | kernel stops; `panic=` decides reboot or hang | yes |
| hung task | task in `D` state too long, warning only | no unless `hung_task_panic=1` |

The important distinction: an **oops** is a kernel fault in a task context; the kernel tries to kill the task and continue. A **panic** is the kernel deciding it cannot continue. `panic_on_oops=1` turns every oops into a panic, which is what production kernels and syzkaller-style fuzzing use — a half-dead kernel is worse than a clean reboot.

A `BUG()` in interrupt context or while holding a lock usually ends in a panic regardless of the sysctl, because there is no task to kill.

## 3. The oops, field by field

```
BUG: kernel NULL pointer dereference, address: 0000000000000000
#PF: supervisor read access in kernel mode
#PF: error_code(0x0000) - not-present page
PGD 0 P4D 0
Oops: 0000 [#1] PREEMPT SMP NOPTI
CPU: 2 UID: 0 PID: 5123 Comm: insmod Tainted: G           OE      6.12.0 #1
Hardware name: ...
RIP: 0010:crash_demo_init+0x12/0x20 [crash_demo]
Code: 48 c7 c0 00 00 00 00 8b 00 5d c3 ...
RSP: 0018:ffffb4c1c04d7d90 EFLAGS: 00010246
RAX: 0000000000000000 RBX: ffffffffc0a2a000 RCX: 0000000000000000
...
CR2: 0000000000000000 CR3: 000000010a2b8000 CR4: 00000000000006f0
Call Trace:
 <TASK>
 ? __die+0x23/0x70
 ? page_fault_oops+0x175/0x4d0
 ? exc_page_fault+0x7f/0x180
 ? asm_exc_page_fault+0x26/0x30
 ? crash_demo_init+0x12/0x20 [crash_demo]
 do_one_initcall+0x58/0x2b0
 do_init_module+0x60/0x240
 __do_sys_init_module+0x1a5/0x1e0
 do_syscall_64+0x82/0x190
 entry_SYSCALL_64_after_hwframe+0x76/0x7e
 </TASK>
---[ end trace 0000000000000000 ]---
Kernel panic - not syncing: Fatal exception
```

What each part gives you:

- `BUG: kernel NULL pointer dereference, address: ...` — the fault class and the address that was dereferenced. A small address (0, 0x10, 0xdead000000000000) is a pointer bug, not a hardware problem.
- `#PF: supervisor read access in kernel mode` — kernel-mode read; `supervisor write` would be a store. `error_code(0x0002)` means write, `0x0000` means not-present read.
- `RIP: 0010:crash_demo_init+0x12/0x20 [crash_demo]` — the instruction pointer, as `symbol+offset/size` and the module it belongs to. This is the line you feed to `faddr2line`.
- `Code:` — the machine bytes at RIP. `scripts/decodecode` turns them back into instructions when the source is not at hand.
- `Call Trace` — the call stack of the faulting task. `?` marks frames the unwinder is not sure about; `</TASK>` closes the task context.
- `CR2` — on x86, the faulting linear address for page faults; it should match the first line.
- `Tainted: G OE` — `O` is out-of-tree, `E` is unsigned; check `Documentation/admin-guide/tainted-kernels.rst` for the full legend. A taint is not an error, it tells maintainers and bug bots how much to trust the report.
- `Kernel Offset:` (printed further down with KASLR) — the random slide of the kernel image.

Without `panic_on_oops`, the last three lines are absent; the task dies and the kernel continues. The oops is still in `dmesg`.

## 4. From address to source line

The oops already gives you `symbol+offset`. Use the kernel's own script on the exact `vmlinux` that produced the crash:

```bash
./scripts/faddr2line vmlinux crash_demo_init+0x12/0x20
```

```
crash_demo_init+0x12/0x20:
crash_demo_init at /home/max/crash_demo/crash_demo.c:12
```

For a module, pass the `.ko` instead of `vmlinux`; its symbols are in the module image:

```bash
./scripts/faddr2line crash_demo.ko crash_demo_init+0x12/0x20
```

`faddr2line` handles inlined functions and prints every source location on the inline chain, which is why it is better than a bare `addr2line`. `--list` adds the source lines around the location.

For a whole log, `decode_stacktrace.sh` decodes every `symbol+offset/size [module]` line:

```bash
./scripts/decode_stacktrace.sh vmlinux /path/to/build < oops.txt
```

The second argument is the path prefix to strip from source file names; `auto` lets the script infer it. The optional third argument is the directory with the `.ko` files, so module frames decode too. Without a local build, `-r $(uname -r)` looks for `vmlinux-$(uname -r)` under `/boot` and `/usr/lib/debug`.

For the `Code:` line:

```bash
echo 'Code: 48 c7 c0 00 00 00 00 8b 00 5d c3' | ./scripts/decodecode
```

### KASLR and modules

`symbol+offset` is relocation-independent: the offset is measured from the symbol, so `faddr2line` works with any KASLR slide. Raw addresses from the log (`RIP: 0010:ffffffff81234567`) are **not** — either boot with `nokaslr`, or subtract the `Kernel Offset` printed in the report, or use `/proc/kallsyms` from the same boot.

For a module, the raw base is in `/sys/module/<name>/sections/.text`; the log's `[module]` suffix plus symbol+offset is much easier than doing that arithmetic by hand.

### Matching the binary

`faddr2line` is only as good as the `vmlinux`:

- use the image built from the exact source and config that produced the crash (the build ID in the log must match);
- `CONFIG_DEBUG_INFO=y` is required; `CONFIG_DEBUG_INFO_DWARF5` is the modern default;
- distro kernels ship a separate `vmlinux` debuginfo package (`kernel-debuginfo`, `linux-image-...-dbgsym`); without it, offsets still work but line numbers do not;
- `CONFIG_RANDOMIZE_BASE=y` explains why raw addresses differ from boot to boot.

## 5. When the console is gone: pstore and ramoops

A panic on a headless board or a laptop with no serial console leaves nothing on screen. Two independent mechanisms persist the log:

**pstore/ramoops** keeps a small region of RAM (or flash) across a warm reboot. The kernel writes the last printk buffer there on oops/panic; the next boot exposes it as files.

```
# kernel command line (x86 example from the ramoops documentation)
mem=128M ramoops.mem_address=0x8000000 ramoops.mem_size=0x100000 \
ramoops.record_size=0x4000 ramoops.console_size=0x4000 ramoops.ecc=1
```

On ARM/ARM64 the usual form is a `reserved-memory` node:

```dts
reserved-memory {
	#address-cells = <2>;
	#size-cells = <2>;
	ranges;

	ramoops@8f000000 {
		compatible = "ramoops";
		reg = <0 0x8f000000 0 0x100000>;
		record-size = <0x4000>;
		console-size = <0x4000>;
	};
};
```

Requirements and reading:

```bash
grep -E 'PSTORE|PSTORE_RAM' /boot/config-$(uname -r)
ls /sys/fs/pstore/
cat /sys/fs/pstore/dmesg-ramoops-0
cat /sys/fs/pstore/console-ramoops-0      # if console_size is configured
```

The region must be reserved before the kernel uses it as RAM, and it must survive the reset: a warm reboot preserves DRAM contents, a power cycle does not. `ramoops.ecc=1` protects against the corruption a watchdog reset can cause. Deleting a file from `/sys/fs/pstore` frees the record.

**kdump** captures the whole memory image with a second kernel:

```bash
# reserve memory for the capture kernel
# kernel command line: crashkernel=256M

# load the capture kernel (the distro's kdump service does this for you)
sudo kexec -p /boot/vmlinuz-$(uname -r) \
	--initrd=/boot/initramfs-$(uname -r).img \
	--append="root=/dev/mapper/root irqpoll nr_cpus=1 reset_devices"

# after the panic and the automatic reboot into the capture kernel:
ls -l /proc/vmcore
cp /proc/vmcore /var/crash/vmcore

# analyze
crash /usr/lib/debug/boot/vmlinux-$(uname -r) /var/crash/vmcore
```

Inside `crash`, the useful commands are `bt` (backtrace of the crashing task), `bt -a` (all CPUs), `log` (the kernel log up to the panic), `ps`, `dis <address>`, and `struct <type> <address>`. `makedumpfile -d 31 /proc/vmcore /var/crash/vmcore` filters out user pages and free memory when the dump is too large to copy.

pstore and kdump are complementary: pstore is cheap and always available but keeps only the log; kdump needs reserved memory and setup but gives you every task, every lock, and every memory page at the moment of the crash.

## 6. Triggering a crash on purpose

- `echo c | sudo tee /proc/sysrq-trigger` — crash the kernel now (equivalent to Alt-SysRq-C). Useful to test that pstore or kdump actually works before you need it.
- `echo t | sudo tee /proc/sysrq-trigger` — dump all tasks to the console; `echo l` backtraces all CPUs; `echo w` dumps blocked tasks. These work on a hung but not yet panicked machine.
- `echo 1 > /proc/sys/kernel/panic_on_oops` — make the next oops fatal without a reboot.
- `echo 1 > /proc/sys/kernel/panic_on_warn` — same for `WARN()`; useful in CI, brutal on a desktop.
- `hung_task_timeout_secs` / `hung_task_panic` — the hung-task detector reports (or panics on) tasks stuck in `D` state.

## 7. The usual suspects

| Signature | Meaning | First check |
| --- | --- | --- |
| `BUG: kernel NULL pointer dereference` | a NULL or near-NULL pointer | `faddr2line` on RIP, then the pointer's origin |
| `BUG: KASAN: slab-use-after-free` | freed object accessed | the allocation and free stacks in the report |
| `BUG: KASAN: slab-out-of-bounds` | index past the end of an allocation | the access size and the object's real size |
| `kernel stack overflow` / `stack guard page was hit` | recursion or a huge on-stack object | the repeating frame in the trace |
| `BUG: scheduling while atomic` | sleep in atomic context | the `preempt_count` and the call chain |
| `BUG: sleeping function called from invalid context` | same class, caught at the sleep site | the lock or `local_bh_disable()` above it |
| `task:... blocked for more than N seconds` | deadlock or lost wakeup, not a panic | `echo w > /proc/sysrq-trigger`, lockdep |
| `mce: [Hardware Error]` | machine check from the CPU or memory | `ras-mc-ctl`, EDAC, the DIMM |

KASAN reports are not panics by default; they taint the kernel and continue unless `kasan.fault=panic` (or `panic_on_warn=1`) is set. In CI, panic on the first report so the log is not buried under later corruption.

## Pitfalls

- **Analyzing the wrong binary.** A `vmlinux` from a different build gives plausible-looking line numbers that are wrong. Match the build ID.
- **Using raw RIP addresses on a KASLR kernel.** Either use `symbol+offset`, or subtract `Kernel Offset`, or boot with `nokaslr`.
- **Forgetting modules.** A frame in `[my_module]` belongs to the `.ko`, not to `vmlinux`; `faddr2line` needs the module file.
- **Trusting every frame.** `?` frames are unreliable; the first non-`?` frame in your module is usually the culprit, not the fault handler above it.
- **Setting `panic_on_oops=1` without a capture path.** The machine reboots and the log is lost; configure pstore or kdump first, then test with SysRq-C.
- **Assuming an oops killed the kernel.** Without `panic_on_oops`, it killed one task; the kernel may be corrupted and keep running.
- **Reading `BUG()` as a debugging aid in production code.** `BUG()` is for conditions that cannot be recovered from; `WARN()` plus error handling is almost always the right choice.

## Related

- [[debugging_kernel]] — ftrace, dynamic debug, KASAN, kgdb, and the non-fatal tools
- [[kernel_modules]] — building the module with debug info
- [[lockdep_deadlock]] — the report that fires before the deadlock becomes a panic
- [[kernel_synchronization]] — atomic context, sleeping rules, and why "scheduling while atomic" happens

## Sources

- [Ramoops](https://docs.kernel.org/admin-guide/ramoops.html) — parameters, device tree binding, `dmesg-ramoops-N`, ECC
- [Kdump](https://docs.kernel.org/admin-guide/kdump/kdump.html) — `crashkernel=`, `kexec -p`, `/proc/vmcore`, `crash` and `makedumpfile`
- [Magic SysRq](https://docs.kernel.org/admin-guide/sysrq.html) — `c`, `t`, `l`, `w` triggers
- [Tainted kernels](https://docs.kernel.org/admin-guide/tainted-kernels.html) — the `G OE` flags
- [`scripts/faddr2line`](https://elixir.bootlin.com/linux/v6.12/source/scripts/faddr2line) — symbol+offset to source line, inline-aware
- [`scripts/decode_stacktrace.sh`](https://elixir.bootlin.com/linux/v6.12/source/scripts/decode_stacktrace.sh) — decode a whole log, including modules
- [`scripts/decodecode`](https://elixir.bootlin.com/linux/v6.12/source/scripts/decodecode) — disassemble the `Code:` bytes
- [crash-utility](https://github.com/crash-utility/crash) — the `crash` tool used on a `vmcore`
