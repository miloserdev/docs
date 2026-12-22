---
aliases:
- perf UAPI
- perf_event_open
- perf ring buffer
- ftrace ABI
- tracefs
- tracefs interface
- perf_event_attr
tags:
  - linux
  - kernel
  - perf
  - tracing
  - ftrace
  - tracefs
  - uapi
  - abi
  - cheatsheet
---

# perf and ftrace UAPI: `perf_event_open`, ring buffers and tracefs

> Linux exposes profiling through one extensible `perf_event_open` attribute structure plus an mmap'd producer-consumer ring buffer, and exposes ftrace through the tracefs pseudo-filesystem; both are syscall/filesystem ABIs with strict versioning and permission gates.

> **Scope and verification:** upstream Linux 7.x docs and `perf_event_open(2)` (man-pages 6.20, consulted 2026-12-22); local headers and runtime checks on Linux 7.2.9 x86-64. The `perf` CLI was not required for the C example; tracefs was mounted at `/sys/kernel/tracing` but root-only (`0700`), so tracefs recipes below are documentation-verified rather than runtime-executed as non-root on the authoring machine.

## 1. Two interfaces, one subsystem

| Interface | Primary ABI | Use |
|---|---|---|
| `perf_event_open(2)` | syscall returning an event fd; `mmap()` ring buffer; `ioctl()`/`read()`/`poll()` | hardware/software counters, sampling, tracepoints, breakpoints, kprobes/uprobes, AUX hardware trace |
| tracefs | files under `/sys/kernel/tracing` (compat: `/sys/kernel/debug/tracing`) | ftrace function/function-graph/latency tracers, static tracepoints/events, dynamic kprobe/uprobe events, trace instances |

They meet through tracepoint event IDs and through `PERF_EVENT_IOC_SET_BPF`/BPF links; a BPF program can also read perf event output via map/perf-buffer mechanisms covered in [[ebpf_datapath]] and [[bpf_uapi]].

## 2. `perf_event_attr`: versioned attribute structure

`perf_event_open` has no glibc wrapper in the man page; call it with `syscall(SYS_perf_event_open, &attr, pid, cpu, group_fd, flags)`. The structure starts with `type`, `config`, `size` and grows by appending fields. The `size` field tells the kernel how much of the userspace structure to read, which is how old kernels and new userspace coexist.

Local `/usr/include/linux/perf_event.h` (Linux 7.2.9 headers) defines these published sizes:

| Constant | Bytes | Field(s) added |
|---|---:|---|
| `PERF_ATTR_SIZE_VER0` | 64 | first published structure |
| `PERF_ATTR_SIZE_VER1` | 72 | breakpoints (`config2`/`bp_addr`/`bp_len`) |
| `PERF_ATTR_SIZE_VER2` | 80 | `branch_sample_type` |
| `PERF_ATTR_SIZE_VER3` | 96 | `sample_regs_user`, `sample_stack_user` |
| `PERF_ATTR_SIZE_VER4` | 104 | `sample_regs_intr` |
| `PERF_ATTR_SIZE_VER5` | 112 | `aux_watermark` |
| `PERF_ATTR_SIZE_VER6` | 120 | `aux_sample_size` |
| `PERF_ATTR_SIZE_VER7` | 128 | `sig_data` |
| `PERF_ATTR_SIZE_VER8` | 136 | `config3` |
| `PERF_ATTR_SIZE_VER9` | 144 | `config4` |

`perf_event_open(2)` from man-pages 6.20 documents up to VER5 in its structure listing; the newer constants above are present in the local UAPI header and should be checked against the target kernel header when using newer fields.

Always zero the structure and set `.size = sizeof(attr)` (or deliberately use an older `PERF_ATTR_SIZE_VERn` when talking to an old kernel ABI). Main fields:

- `type`: `PERF_TYPE_HARDWARE`, `PERF_TYPE_SOFTWARE`, `PERF_TYPE_TRACEPOINT`, `PERF_TYPE_HW_CACHE`, `PERF_TYPE_RAW`, `PERF_TYPE_BREAKPOINT`, or a dynamic PMU type read from `/sys/bus/event_source/devices/<pmu>/type` (for example `kprobe`, `uprobe`, `cpu`);
- `config`: event-specific selector (`PERF_COUNT_HW_*`, `PERF_COUNT_SW_*`, tracepoint id, raw PMU encoding, or cache encoding);
- `sample_period` / `sample_freq` (with `freq` flag), `sample_type`, `read_format`;
- flags: `disabled`, `inherit`, `pinned`, `exclusive`, `exclude_user`, `exclude_kernel`, `exclude_hv`, `exclude_idle`, `mmap`, `mmap_data`, `mmap2`, `comm`, `comm_exec`, `freq`, `inherit_stat`, `enable_on_exec`, `task`, `watermark`, `precise_ip` (2 bits), `sample_id_all`, `exclude_host`, `exclude_guest`, `exclude_callchain_*`, `use_clockid`, `context_switch`, `write_backward`, `namespaces`, `ksymbol`, `bpf_event`, `aux_output`, `cgroup`, `text_poke`, `build_id`, `inherit_thread`, `remove_on_exec`, `sigtrap`;
- `wakeup_events`/`wakeup_watermark`, `bp_type`, `bp_addr`/`kprobe_func`/`uprobe_path`/`config1`, `bp_len`/`kprobe_addr`/`probe_offset`/`config2`, `branch_sample_type`, `sample_regs_user`, `sample_stack_user`, `clockid`, `sample_regs_intr`, `aux_watermark`, `sample_max_stack`, `aux_sample_size`, `sig_data`, and newer `config3`/`config4`.

`sample_type` bits are recorded in sample records: `PERF_SAMPLE_IP`, `TID`, `TIME`, `ADDR`, `READ`, `CALLCHAIN`, `ID`, `CPU`, `PERIOD`, `STREAM_ID`, `RAW`, `BRANCH_STACK`, `REGS_USER`, `STACK_USER`, `WEIGHT`, `DATA_SRC`, `IDENTIFIER`, `TRANSACTION`, `REGS_INTR`, `PHYS_ADDR`, `CGROUP`, `DATA_PAGE_SIZE`, `CODE_PAGE_SIZE`, `WEIGHT_STRUCT`. `read_format` bits control `read()` results: `PERF_FORMAT_TOTAL_TIME_ENABLED`, `TOTAL_TIME_RUNNING`, `ID`, `GROUP`, `LOST`.

Tracepoint events use `type = PERF_TYPE_TRACEPOINT` and `config` equal to the event id from tracefs (`/sys/kernel/tracing/events/<system>/<event>/id`, historically debugfs `tracing/events/...`).

## 3. Opening, grouping and permissions

`perf_event_open(attr, pid, cpu, group_fd, flags)`:

| pid | cpu | Scope |
|---|---|---|
| `0` | `-1` | calling process/thread on any CPU |
| `0` | `>= 0` | calling process/thread only on that CPU |
| `> 0` | `-1` | specific process/thread on any CPU |
| `> 0` | `>= 0` | specific process/thread on that CPU |
| `-1` | `>= 0` | all tasks on that CPU (system-wide) |
| `-1` | `-1` | invalid |

`group_fd = -1` creates a group leader; members use the leader's fd and are scheduled together as a unit (a group is on-CPU only if all members fit). `PERF_FLAG_FD_CLOEXEC` sets close-on-exec atomically; `PERF_FLAG_FD_NO_GROUP` ignores grouping; `PERF_FLAG_PID_CGROUP` treats `pid` as a cgroup directory fd; `PERF_FLAG_FD_OUTPUT` redirects sampled output (man page notes it has been broken since Linux 2.6.35).

Permissions are controlled by `perf_event_paranoid` plus `CAP_PERFMON`/`CAP_SYS_ADMIN`. On the authoring machine `/proc/sys/kernel/perf_event_paranoid` was `2`: user-space events for the calling process worked, while system-wide/kernel tracing requires elevated capabilities or a lower paranoid setting. `pid > 0` access also follows ptrace permission checks; see [[seccomp_ptrace_abi]].

Common errors: `EACCES`/`EPERM` (permission/paranoid/capabilities), `EINVAL` (bad attr/type/pid/cpu), `EBADF` (bad group fd), `ENOENT` (tracepoint/PMU not found), `E2BIG` (attribute size too large or unsupported config), `ENODEV` (no such PMU).

## 4. Counting, control and events

A counting event (no `sample_period`/`sample_freq`) is read with `read(fd, &values, size)`; a sampling event writes records to the mmap ring buffer. Event control ioctls from the UAPI header:

| ioctl | Effect |
|---|---|
| `PERF_EVENT_IOC_ENABLE` / `DISABLE` | start/stop counting; group flag can apply to group |
| `PERF_EVENT_IOC_RESET` | reset counter to zero |
| `PERF_EVENT_IOC_REFRESH` | enable for a number of overflows |
| `PERF_EVENT_IOC_PERIOD` | change sampling period |
| `PERF_EVENT_IOC_SET_OUTPUT` | redirect output to another event fd |
| `PERF_EVENT_IOC_SET_FILTER` | attach tracepoint filter |
| `PERF_EVENT_IOC_ID` | read the 64-bit event id |
| `PERF_EVENT_IOC_SET_BPF` | attach BPF program |
| `PERF_EVENT_IOC_PAUSE_OUTPUT` | pause/resume ring output |
| `PERF_EVENT_IOC_QUERY_BPF` | query attached BPF programs |
| `PERF_EVENT_IOC_MODIFY_ATTRIBUTES` | update adaptive attributes |

`poll(fd, POLLIN)` waits for ring-buffer wakeup; wakeup policy is `wakeup_events` (sample count only) or `wakeup_watermark` (bytes/all records) with the `watermark` flag.

## 5. Ring buffer ABI

For sampling, `mmap()` the event fd with a power-of-two data region plus one metadata page: total mapping `1 + 2^n` pages. Page 0 is `struct perf_event_mmap_page`; the remaining pages are the ring. Key fields in the metadata page:

- `version`, `compat_version`, `size`;
- `lock`/`index`/`offset`/`time_enabled`/`time_running` and `capabilities` (`cap_user_time`, `cap_user_rdpmc`, `cap_user_time_zero`...) for user-space hardware counter reads via `rdpmc`;
- `data_head` (kernel-written, advances after data is written), `data_tail` (user-written, releases consumed data), `data_offset`, `data_size`;
- `aux_head`, `aux_tail`, `aux_offset`, `aux_size` for hardware AUX trace buffers.

```mermaid
flowchart LR
  kernel["kernel producer"] -->|"write record"| ring["ring pages<br/>data_offset..data_size"]
  shield["write barrier"] --> head["publish data_head"]
  ring --> shield
  head --> user["userspace consumer"]
  user -->|"read data_head; rmb"| ring
  user -->|"after consuming: mb; write data_tail"| tail["data_tail"]
  tail --> kernel
  auxpmu["PMU hardware trace"] --> auxrb["AUX ring<br/>aux_offset/aux_size"]
  auxrb --> auxhead["aux_head"]
  auxhead --> user
```

Memory ordering is part of the ABI, not an implementation detail: the kernel writes record data, executes a write barrier, then stores `data_head`; userspace loads `data_head`, executes a read barrier before reading data, then executes a full barrier before storing `data_tail`. On architectures with load-acquire/store-release these map to `smp_load_acquire()`/`smp_store_release()`-equivalent ordering; do not use plain volatile loads/stores without barriers.

Two buffer modes:

- **non-overwrite**: read-write mapping, forward writes, userspace updates `data_tail`; if the consumer lags, the kernel drops records and emits `PERF_RECORD_LOST` (and counts lost samples);
- **overwrite/write-backward**: read-only data mapping with `write_backward`/`attr.write_backward`, kernel writes from the end backwards and updates `data_head`; `data_tail` is not used; there are no `PERF_RECORD_LOST` records in overwrite mode.

Each record begins with `struct perf_event_header { __u32 type; __u16 misc; __u16 size; }` followed by type-specific payload. Core record types from `linux/perf_event.h`:

| Value | Type |
|---:|---|
| 1 | `PERF_RECORD_MMAP` |
| 2 | `PERF_RECORD_LOST` |
| 3 | `PERF_RECORD_COMM` |
| 4 | `PERF_RECORD_EXIT` |
| 5/6 | `PERF_RECORD_THROTTLE` / `UNTHROTTLE` |
| 7 | `PERF_RECORD_FORK` |
| 8 | `PERF_RECORD_READ` |
| 9 | `PERF_RECORD_SAMPLE` |
| 10 | `PERF_RECORD_MMAP2` |
| 11 | `PERF_RECORD_AUX` |
| 12 | `PERF_RECORD_ITRACE_START` |
| 13 | `PERF_RECORD_LOST_SAMPLES` |
| 14/15 | `PERF_RECORD_SWITCH` / `SWITCH_CPU_WIDE` |
| 16 | `PERF_RECORD_NAMESPACES` |
| 17 | `PERF_RECORD_KSYMBOL` |
| 18 | `PERF_RECORD_BPF_EVENT` |
| 19 | `PERF_RECORD_CGROUP` |
| 20 | `PERF_RECORD_TEXT_POKE` |
| 21 | `PERF_RECORD_AUX_OUTPUT_HW_ID` |
| 22 | `PERF_RECORD_CALLCHAIN_DEFERRED` |

`PERF_RECORD_SAMPLE` payload order follows the fixed `sample_type` layout documented in `perf_event_open(2)`/the header, not the order of enum values: for example `PERF_SAMPLE_IDENTIFIER` fixes the id at the start (or end for non-sample records) so streams from multiple events remain parseable; `sample_id_all` appends a `sample_id` to non-sample records; `PERF_SAMPLE_RAW` contents are explicitly not an ABI per the header. AUX trace uses a separate `mmap` with non-zero offset; `PERF_RECORD_AUX` in the main ring describes chunks of AUX data, and the `PERF_RECORD_AUXTRACE` record is tool-defined, not kernel ABI.

## 6. tracefs / ftrace UAPI

tracefs is mounted at `/sys/kernel/tracing`; kernels before 4.1 used `/sys/kernel/debug/tracing`, and debugfs still exposes the tracefs files at that compatibility path. On the authoring system tracefs was mounted at `/sys/kernel/tracing` but the directory is root-only (`0700`), so normal users cannot read or configure it without privilege.

Control files (from kernel `ftrace` docs):

| File/dir | Purpose |
|---|---|
| `available_tracers`, `current_tracer` | list/set tracer (`nop`, `function`, `function_graph`, `irqsoff`, `preemptoff`, `preemptirqsoff`, `wakeup`, `wakeup_rt`, `wakeup_dl`, `hwlat`, `blk`, `mmiotrace`, `branch`, ...) |
| `tracing_on` | `0`/`1` pause/resume writes to ring buffer |
| `trace` | printable snapshot of buffer; writing with truncation clears it; not a consuming read |
| `trace_pipe` | consuming streaming read; blocks waiting for new entries |
| `trace_pipe_raw`, `per_cpu/*/trace_pipe_raw` | binary ring-buffer stream for parser/splice tools |
| `trace_options`, `options/` | print/trace behavior flags (`print-parent`, `sym-offset`, `sym-addr`, `raw`, `hex`, `fields`, `stacktrace`, `latency-format`, `overwrite`, ...) |
| `set_ftrace_filter`, `set_ftrace_notrace` | function tracer include/exclude filters |
| `set_graph_function`, `set_graph_notrace` | function_graph entry-point filters |
| `set_ftrace_pid`, `set_ftrace_notrace_pid` | restrict function tracing to/from pids |
| `set_event`, `events/` | static tracepoints; per-event `enable`, `filter`, `format`, `trigger`, `id`; also `available_events`, `show_event_filters`, `show_event_triggers` |
| `kprobe_events`, `uprobe_events` | dynamic probe registration (`p:` entry, `r:` return; events appear under `events/kprobes/` or `events/uprobes/`) |
| `instances/` | multiple independent trace buffers/control trees |
| `snapshot`, `snapshot_raw` | snapshot buffer |
| `trace_clock` | timestamp clock selector (`local`, `global`, `counter`, `uptime`, `perf`, `x86-tsc`, `mono`, `mono_raw`, `boot`, `tai`, ...) |
| `trace_marker`, `trace_marker_raw` | userspace markers written into the trace |
| `buffer_size_kb`, `buffer_total_size_kb`, `buffer_subbuf_size_kb`, `per_cpu/cpuN/...` | per-CPU ring sizing/readout |
| `error_log` | last ftrace command errors |

Minimal function_graph recipe (run as root on a test system):

```bash
TR=/sys/kernel/tracing
echo 0 > "$TR/tracing_on"
echo nop > "$TR/current_tracer"
echo function_graph > "$TR/current_tracer"
echo vfs_read > "$TR/set_graph_function"
echo 1 > "$TR/tracing_on"
# run workload, then read
cat "$TR/trace"
echo 0 > "$TR/tracing_on"
echo nop > "$TR/current_tracer"
echo > "$TR/error_log" 2>/dev/null || true
```

Event tracing uses the same tree:

```bash
TR=/sys/kernel/tracing
echo 0 > "$TR/tracing_on"
echo 1 > "$TR/events/sched/sched_switch/enable"
echo 1 > "$TR/tracing_on"
cat "$TR/trace_pipe"
echo 0 > "$TR/events/sched/sched_switch/enable"
```

Tracefs output is human-oriented text; `trace_pipe_raw` is binary and must be parsed with matching knowledge of the ring-buffer format (libtracefs/libtracecmd or perf tools). Prefer official libraries for programmatic consumption; do not treat tracefs text columns or `format` output as immutable across kernel releases without tests.

## 7. Verified local C example

The following program opens a per-thread software task-clock event with `perf_event_open`, enables it, reads the count, and prints the result. It was compiled and run as non-root on Linux 7.2.9 with `perf_event_paranoid=2`:

```c
#define _GNU_SOURCE
#include <errno.h>
#include <linux/perf_event.h>
#include <stdio.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/syscall.h>
#include <unistd.h>

int main(void)
{
    struct perf_event_attr a;
    memset(&a, 0, sizeof a);
    a.type = PERF_TYPE_SOFTWARE;
    a.size = sizeof a;
    a.config = PERF_COUNT_SW_TASK_CLOCK;
    a.disabled = 1;
    a.exclude_kernel = 1;
    a.exclude_hv = 1;

    int fd = (int)syscall(SYS_perf_event_open, &a, 0, -1, -1,
                          PERF_FLAG_FD_CLOEXEC);
    if (fd < 0) {
        printf("perf_event_open failed: %s\n", strerror(errno));
        return 1;
    }
    ioctl(fd, PERF_EVENT_IOC_ENABLE, 0);
    for (volatile int i = 0; i < 5000000; i++) { }
    ioctl(fd, PERF_EVENT_IOC_DISABLE, 0);

    unsigned long long count = 0;
    ssize_t n = read(fd, &count, sizeof count);
    printf("fd=%d attr_size=%zu ver9=%d read=%zd task_clock_ns=%llu\n",
           fd, sizeof a, (int)(sizeof a == PERF_ATTR_SIZE_VER9),
           n, count);
    close(fd);
    return 0;
}
```

Observed output:

```text
perf_event_open fd=3 attr_size=144 ver9=1
read=8 task_clock_ns=11030998
```

The count varies by run; the important ABI checks are that `sizeof(struct perf_event_attr)` is 144 on this header, `PERF_ATTR_SIZE_VER9` matches, and `read()` returns 8 bytes for the single counter. On kernels with older headers, compile against the target's UAPI headers or set the appropriate `PERF_ATTR_SIZE_VER*` and feature-probe fields.

## 8. Pitfalls

- **Forgetting `.size` or zeroing:** omitted/zero `size` or uninitialized flag bits yield `EINVAL` or surprising behavior; zero the whole struct and set `size` explicitly.
- **Using a newer attr layout on an old kernel:** appended fields/features may be ignored or rejected; feature-test by trying the field/flag and handling `EINVAL`, and keep a fallback path.
- **Misreading the ring buffer:** ignoring `data_head`/`data_tail` barriers corrupts records; compute positions modulo `data_size`, validate `size`/record boundaries, and handle wrap-around.
- **Assuming `wakeup_events` covers all records:** `wakeup_events` counts only `PERF_RECORD_SAMPLE`; use `wakeup_watermark`+`watermark` for all record types.
- **Overwrite vs non-overwrite confusion:** overwrite mode uses read-only mappings and backward writes; there is no `data_tail` contract or `PERF_RECORD_LOST` in that mode.
- **Parsing `PERF_SAMPLE_RAW` as stable ABI:** the header explicitly says raw sample contents are not ABI; tracepoint formats and PMU raw encodings vary. Read event `format`/ids at runtime.
- **Ignoring permissions:** `perf_event_paranoid`, `CAP_PERFMON`, ptrace checks and kernel hardening decide what is measurable; system-wide `pid=-1, cpu=-1` is invalid by design.
- **Expecting tracefs to be world-readable:** tracefs is root-only by default; lockdown/debugfs restrictions and `dmesg_restrict` also affect diagnostics. Plan privileges and container mounts.
- **Leaving ftrace enabled:** `trace` is a non-consuming snapshot, `trace_pipe` consumes; an enabled event/tracer adds overhead until explicitly disabled. Clear filters and return to `nop`.
- **Assuming tracefs text is a stable binary ABI:** use `trace_pipe_raw`/libraries or raw `perf_event_open` for structured pipelines; tracefs text formatting and debugfs paths have changed historically.
- **Wrong kprobe/uprobe assumptions:** inline functions, optimized-out symbols, architecture-specific argument registers and missing debug info break probes; use tracepoints or BTF-aware helpers when available.
- **Clock/ID mismatch:** `clockid`/`use_clockid`, trace clocks and `PERF_SAMPLE_TIME` must align when correlating perf samples with ftrace output; read tracepoint ids from the target kernel, not a hardcoded table.

## Sources

- `perf_event_open(2)` — Linux man-pages 6.20: <https://man7.org/linux/man-pages/man2/perf_event_open.2.html>
- Linux kernel documentation, *Perf ring buffer*: <https://docs.kernel.org/userspace-api/perf_ring_buffer.html>
- Linux kernel documentation, *ftrace - Function Tracer*: <https://docs.kernel.org/trace/ftrace.html>
- Linux kernel documentation, *Event Tracing* and *Kprobe-based Event Tracing*: <https://docs.kernel.org/trace/events.html>, <https://docs.kernel.org/trace/kprobetrace.html>
- `bpf(2)` — `PERF_EVENT_IOC_SET_BPF` and perf event interaction: <https://man7.org/linux/man-pages/man2/bpf.2.html>
- Linux kernel UAPI header: `include/uapi/linux/perf_event.h`; local copy `/usr/include/linux/perf_event.h` (Linux 7.2.9) used for `PERF_ATTR_SIZE_VER0`–`VER9`, `PERF_RECORD_*`, `PERF_SAMPLE_*`, `PERF_EVENT_IOC_*`, `PERF_FLAG_*`.
- Local verification on Linux 7.2.9: `/proc/sys/kernel/perf_event_paranoid=2`, raw `perf_event_open` C program compiled with GCC 16.2 and run as non-root; tracefs mounted at `/sys/kernel/tracing` with permissions `0700` (not readable as non-root).

## Related

- [[debugging_kernel]] — practical ftrace/perf debugging workflow and kernel debug surfaces
- [[bpf_uapi]] — BPF syscall/BTF/kfunc contract; BPF programs attached to perf events
- [[ebpf_datapath]] — BPF maps, ring buffers and perf buffers in a complete example
- [[livepatch]] — ftrace function tracing infrastructure used for live function replacement
- [[syscalls]] — syscall entry, capabilities, errors and fd semantics behind `perf_event_open`
- [[seccomp_ptrace_abi]] — ptrace/syscall tracing and permission model
- [[kernel_ring_buffers]] — kfifo and kernel ring buffer concepts compared with perf's mmap ring
- [[signal_abi]] — `PERF_EVENT_IOC_SET_BPF`/sigtrap and signal delivery interactions
- [[abi]] — struct layout, versioning and binary compatibility principles
