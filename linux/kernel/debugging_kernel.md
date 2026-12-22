---
aliases:
- kernel debugging
- ftrace guide
- KASAN lockdep
tags:
  - linux
  - kernel
  - debugging
  - ftrace
  - kasan
  - lockdep
  - printk
  - cheatsheet
---

# Debugging the kernel
> from `printk` to ftrace, sanitizers and decoding an oops

## 1. Start with `printk`

Every kernel message goes through the printk ring buffer and lands in `dmesg`. Use the level macros so filtering stays useful:

```c
#define pr_fmt(fmt) KBUILD_MODNAME ": " fmt

#include <linux/printk.h>

pr_info ( "loaded, threshold=%u\n", threshold );
pr_err ( "failed to map registers: %d\n", ret );
dev_info ( &pdev->dev, "probe complete\n" );
dev_err ( &pdev->dev, "IRQ %d request failed: %d\n", irq, ret );
```

- `pr_info` / `pr_err` / `pr_warn` carry a loglevel; `dmesg -l err,warn` shows only the important ones.
- `dev_*` prefixes the device name, which is what you want in a driver.
- `pr_debug` and `dev_dbg` are compiled out unless `DEBUG` or `CONFIG_DYNAMIC_DEBUG` is set. That is the point: leave them in the code and enable them per file at runtime.
- `printk_ratelimited()`, `pr_info_ratelimited()`, `dev_err_ratelimited()` stop a chatty path from flooding the ring buffer. A `printk` per packet is itself a load test.
- End messages with `\n`; without it, the next message continues on the same line and `dmesg` becomes unreadable. Use `pr_cont()` for deliberate continuations.

Follow the log live:

```bash
dmesg -w                       # follow
dmesg -l err,warn              # errors and warnings only
journalctl -k -f               # systemd systems
```

`kernel.dmesg_restrict=1` limits `dmesg` to privileged users; use `sudo` or `journalctl`. `dmesg -n 8` changes the console loglevel, not the ring buffer.

## 2. Dynamic debug

`pr_debug()` costs nothing when disabled. With `CONFIG_DYNAMIC_DEBUG`, you can turn it on per file, function, or module through debugfs:

```bash
mount -t debugfs none /sys/kernel/debug       # usually already mounted
echo 'file mymod.c +p' > /sys/kernel/debug/dynamic_debug/control
echo 'module mymod +p' > /sys/kernel/debug/dynamic_debug/control
echo 'func my_probe +p' > /sys/kernel/debug/dynamic_debug/control
echo 'module mymod -p' > /sys/kernel/debug/dynamic_debug/control
```

Flags can add context: `+p` print, `+f` function name, `+l` line number, `+m` module name, `+t` thread id. The same can be set at boot with `dyndbg="file mymod.c +p"` on the kernel command line. This is the cheapest way to get detailed logs from a production kernel without rebuilding.

## 3. ftrace: trace functions and latency

ftrace records function calls and timing without recompiling. The interface is in tracefs, usually `/sys/kernel/tracing` (older systems: `/sys/kernel/debug/tracing`):

```bash
cd /sys/kernel/tracing

echo function > current_tracer
echo 'mymod_*' > set_ftrace_filter
cat trace_pipe

echo function_graph > current_tracer
echo 'my_probe' > set_graph_function
cat trace_pipe
```

- `function` records every call to the filtered functions; `function_graph` records entry/exit and duration, which is what you want for latency.
- `set_ftrace_filter` accepts globs; `set_ftrace_notrace` excludes. Without a filter, `function_graph` traces the world and produces enormous output.
- `trace_pipe` streams and consumes events; reading `trace` gives a snapshot. `echo 0 > tracing_on` pauses recording, `echo > trace` clears it.
- `available_tracers` lists what the kernel supports; `available_filter_functions` lists what can be traced (inlined functions may be absent).
- `trace-cmd record -p function_graph -l 'mymod_*'` and `trace-cmd report` wrap the same machinery with less shell work.

ftrace itself adds overhead. Keep filters narrow and turn the tracer off (`echo nop > current_tracer`) when done.

## 4. perf and probes

`perf` answers "where is the time going?" across the whole system:

```bash
perf top
perf stat -a -- sleep 5
perf record -g -a -- sleep 5
perf report
perf trace -p $(pidof my_app)
```

For a specific function, a kprobe can count or inspect calls without rebuilding:

```bash
echo 'p:mymod_probe my_probe' > /sys/kernel/tracing/kprobe_events
echo 1 > /sys/kernel/tracing/events/kprobes/mymod_probe/enable
cat /sys/kernel/tracing/trace_pipe
echo '-:mymod_probe' > /sys/kernel/tracing/kprobe_events
```

`perf probe --add my_probe` and `perf probe --del` are the friendlier front end. Uprobes (`uprobe_events`) do the same for userspace functions. Probes run in restricted context: keep the handler trivial and do not assume you can sleep.

## 5. Sanitizers: catch the bug class, not the symptom

A debug kernel with sanitizers finds memory and concurrency bugs that otherwise show up as random crashes:

|Config|Finds|Cost|
|---|---|---|
|`CONFIG_KASAN`|use-after-free, out-of-bounds, double-free|large shadow memory, slower|
|`CONFIG_KCSAN`|data races|instrumentation overhead|
|`CONFIG_UBSAN`|undefined behavior (shifts, overflow, alignment)|moderate|
|`CONFIG_KMSAN`|uninitialized memory (clang)|large|
|`CONFIG_DEBUG_KMEMLEAK`|leaked `kmalloc` allocations|scan-time overhead|

KASAN reports include the allocation and free stacks, which is usually enough to find the owner. `kasan_multi_shot` keeps the kernel running after the first report; without it, KASAN may panic on the first error.

KMEMLEAK is triggered manually:

```bash
echo scan > /sys/kernel/debug/kmemleak
cat /sys/kernel/debug/kmemleak
```

Sanitizers are for debug kernels. Do not ship a production kernel with KASAN/KCSAN enabled and expect normal performance.

## 6. lockdep

Lockdep is a runtime lock-order validator. Enable `CONFIG_PROVE_LOCKING` (which selects `CONFIG_LOCKDEP`) on a debug kernel; it records every lock acquisition and reports cycles before they deadlock:

```
======================================================
WARNING: possible circular locking dependency detected
------------------------------------------------------
mymod/1234 is trying to acquire lock:
(&d->lock){+.+.}-{3:3}, at: my_ioctl+0x44/0x120 [mymod]

but task is already holding lock:
(&config_lock){+.+.}-{3:3}, at: my_open+0x28/0x80 [mymod]
...
```

Read the cycle from the bottom up: the "existing dependency chain" names the order that is already established, and the new acquisition closes the loop. Fix the order, not the report.

`lockdep_assert_held(&lock)` documents and enforces that a function is called with a lock held; `lockdep_assert_irqs_disabled()` and `lockdep_assert_irqs_enabled()` check context assumptions. These compile away without lockdep but are invaluable in review.

## 7. Decoding an oops

An oops gives a call trace with symbolic names and offsets:

```
RIP: 0010:mymod_init+0x23/0x40 [mymod]
Call Trace:
 <TASK>
 mymod_init+0x23/0x40 [mymod]
 do_one_initcall+0x5a/0x1e0
```

The offset is relative to the start of the function, so map it back with debug info:

```bash
scripts/faddr2line mymod.ko mymod_init+0x23/0x40
# or, for vmlinux:
scripts/faddr2line vmlinux my_function+0x23/0x40
```

For a module loaded in GDB, `add-symbol-file mymod.ko <text address>` then `list *(mymod_init+0x23)` works too. `scripts/decode_stacktrace.sh vmlinux < oops.txt` resolves a whole trace, including modules if their paths are available.

Build with `CONFIG_DEBUG_INFO=y` (and keep the matching `vmlinux`/`.ko` files); without debug info the offsets are just numbers. `WARN_ON()` prints a trace but continues; `BUG_ON()` oopses. `panic_on_warn=1` turns warnings into panics for CI, which is useful only when the warning is a real bug.

`pstore`/`ramoops` can preserve the oops across a reboot in `/sys/fs/pstore` when the platform reserves a memory region. That is the only way to see a panic that happens before the console is usable.

## 8. A practical order

1. Reproduce with `dmesg -w`; read the first error, not the last cascade.
2. Add `pr_debug`/dynamic debug around the suspect; confirm the path and the arguments.
3. Use `function_graph` with a narrow filter to find the slow or missing call.
4. For memory corruption, boot a KASAN kernel; for races, KCSAN; for lockups, lockdep.
5. If it oopses, decode with `faddr2line` before changing anything.
6. Remove the probes and debug flags; leave the useful `dev_err` messages in place.

## 9. Pitfalls

- **A `printk` per packet or per loop iteration** — the logging becomes the bottleneck. Rate-limit or gate behind a module parameter.
- **Missing `\n`** — messages concatenate and the trace becomes unreadable; use `pr_cont()` only for intentional continuations.
- **`pr_debug` without dynamic debug** — compiled out, so "it never prints" is expected. Enable the callsite or use `pr_info` temporarily.
- **`%p` hashed by default** — the pointer is not the address. Use `%pK` for restricted kernel pointers and `%px` only for deliberate raw output; otherwise `no_hash_pointers` on the command line.
- **Leaving `function_graph` on all functions** — the trace buffer and overhead explode. Filter first.
- **`cat trace_pipe` without a plan** — it blocks and consumes events; use `timeout` or `trace-cmd`.
- **KASAN/KCSAN on a production kernel** — the overhead is not acceptable; use a separate debug build.
- **Reading only the last line of an oops** — the root cause is usually the first `BUG:`/`WARNING:` and its trace, not the subsequent cascade.
- **No debug info** — offsets cannot be resolved. Keep `vmlinux` and module `.ko` files from the exact build.
- **`WARN_ON` in a hot path** — a warning that fires per packet floods dmesg; use a counter or ratelimit.
- **`dmesg` empty or restricted** — check `kernel.dmesg_restrict` and use `journalctl -k` or root.
- **Probing an inlined function** — it has no standalone symbol; check `available_filter_functions` and probe the caller instead.

## Related

- [[kernel_modules]] — module lifecycle and `pr_fmt`
- [[kernel_synchronization]] — lockdep and lock-order reports
- [[kernel_timers]] — tracing timer and workqueue latency
- [[tty_subsystem]] — debugging the RX/TX path
- [[lockdep_deadlock]] — reading a lock-order splat end to end
- [[panic_diagnosis]] — oops decoding and crash capture with pstore/kdump
- [[xdp_ringbuf_filter]] — BPF-side tracing and ring buffers
- [[perf_tracing_uapi]] — `perf_event_open`, mmap ring buffer, tracefs/ftrace control files and ABI rules
- [[bpf_uapi]] — BPF syscall, BTF/CO-RE and kfunc contracts for tracing tools
- [[livepatch]] — ftrace-based live function replacement and shadow variables
- [[abi_tools]] — pahole, abidiff, BTF and symbol-diff workflows for debug info
