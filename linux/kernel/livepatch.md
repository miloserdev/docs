---
aliases:
- livepatch
- kernel live patching
- klp_patch
- kpatch
- kgraft
- live patch
tags:
  - linux
  - kernel
  - livepatch
  - ftrace
  - kabi
  - cheatsheet
---

# Livepatch: replacing kernel functions without a reboot

> Livepatch redirects calls to selected kernel functions to new implementations shipped in a livepatch module, while a consistency model moves every task to the new code safely

## 1. Why livepatch exists and what it is not

A livepatch fixes critical kernel functions without rebooting. It is distributed as a normal loadable kernel module whose `module_init()` calls `klp_enable_patch()`. The patch module contains new versions of the selected functions plus metadata describing which original functions they replace.

It is not a general binary-rewrite or data-layout tool:

- it redirects **functions** via dynamic ftrace, not arbitrary instructions;
- it does not make modules ABI-compatible or change `struct` layouts safely (see [[kabi]]);
- it does not patch functions that cannot be traced or that implement ftrace/livepatch internals;
- it relies on a consistency model so that tasks do not run a mix of old and new code where that would be unsafe.

Livepatch is related to kprobes and ftrace:

| Mechanism | How it redirects | Typical use |
|---|---|---|
| kprobes | Replaces an instruction with a breakpoint; handler runs at the probe | Debugging/tracing |
| ftrace | Compiler-emitted call at function entry (`-pg`/`-fentry`), patched by dynamic ftrace | Tracing and function redirection |
| livepatch | Custom ftrace handler redirects the function entry to a new implementation | Fixing live kernel code |

All three modify running text and coordinate through the dynamic ftrace infrastructure; kprobes can be registered on ftrace when `CONFIG_KPROBES_ON_FTRACE` is enabled. Livepatch needs the redirection at the very start of the function before parameters or the stack are touched (`-fentry` on x86-64).

## 2. Kernel objects: patch, object, function, callbacks

A livepatch is described by three nested structures:

- **`struct klp_patch`** — the whole patch. It points to objects and has a `replace` flag for cumulative patches.
- **`struct klp_object`** — a group of patched functions in one target object: either `vmlinux` (`name == NULL`) or a kernel module name. It can carry `klp_callbacks` for that object.
- **`struct klp_func`** — one old/new function pair: the original function name (looked up via kallsyms), the new implementation's address, and an optional symbol-position disambiguator for duplicate names.

A minimal shape (kernel side; this is a sketch, not a standalone buildable module):

```c
static int my_open(struct inode *inode, struct file *file)
{
	/* replacement implementation */
	return 0;
}

static struct klp_func funcs[] = {
	{
		.old_name = "target_open",
		.new_func = my_open,
	},
	{ }
};

static struct klp_object objs[] = {
	{
		.funcs = funcs,
	},
	{ }
};

static struct klp_patch patch = {
	.mod = THIS_MODULE,
	.objs = objs,
};
```

`module_init()` calls `klp_enable_patch(&patch)`; failure is returned to the module loader so loading can be refused. `module_exit()` normally only cleans up resources owned by the patch itself; the livepatch core handles disabling and removal when the module is safely unloaded.

The patch module must carry the livepatch modinfo marker:

```text
$ modinfo livepatch-example.ko
livepatch:              Y
license:                GPL
vermagic:               ...
```

The kernel module loader recognizes the `livepatch` modinfo field and preserves the ELF section/symbol tables needed for livepatch relocations.

### Access to local and static symbols

New functions may need variables or functions from the original translation unit that are local or not exported. The module loader cannot resolve those symbols normally. Livepatch solves this with its own ELF format:

- relocation sections named `.klp.rela.<objname>.<section_name>` with the `SHF_RELA_LIVEPATCH` flag;
- symbols named `.klp.sym.<objname>.<symbol_name>,<sympos>` with section index `SHN_LIVEPATCH`;
- the kernel preserves the full module symbol table and section headers (`module->klp_info` / `klp_modinfo`) and applies these relocations through the normal architecture relocation code (`apply_relocate_add()`).

This also lets a livepatch target a module that is not loaded yet; the relocation and function patch are applied when the target module appears.

## 3. Lifecycle and the consistency model

```mermaid
stateDiagram-v2
  [*] --> loaded: module_init calls klp_enable_patch
  loaded --> transitioning: enable patch
  transitioning --> enabled: all tasks switched
  enabled --> disabling: echo 0 into enabled
  disabling --> disabled: all tasks switched back
  enabled --> replaced: cumulative patch with replace true
  replaced --> enabled: old patches disabled
  disabled --> [*]: module removal when safe
```

### Enabling and the transition

`klp_enable_patch()`:

1. resolves the original function addresses by name (and optional symbol position) through kallsyms;
2. creates `/sys/kernel/livepatch/<patch-name>`;
3. installs a custom ftrace handler for each patched function that does not already have one;
4. enters a **transition** state in which tasks converge to the new code.

The `/sys/kernel/livepatch/<patch>/transition` attribute is `1` while a transition is in progress; once all affected tasks have switched it becomes `0`. Only one patch can be in transition at any time. Writing the opposite value to `enabled` during a transition reverses it.

The transition state is visible in `/proc/<pid>/patch_state`:

- `0` — task is not patched yet;
- `1` — task is patched;
- `-1` — no patch transition is in progress.

### How tasks switch

Livepatch uses a hybrid of per-task consistency (kGraft) and stack-trace checking (kpatch):

1. **Stack checking of sleeping tasks** — if no affected function is on a task's stack, the task can be switched immediately. This requires reliable stack traces (`HAVE_RELIABLE_STACKTRACE`).
2. **Kernel exit switching** — a task switches when it returns to userspace from a syscall, interrupt or signal. This catches CPU-bound tasks on the next interrupt and I/O-bound tasks after returning from the kernel.
3. **Idle loop** — the idle/swapper task calls `klp_update_patch_state()` before entering idle because it never returns to userspace.
4. **Kthreads** — on architectures without reliable stack tracing, kthreads are not automatically safe; they may require explicit safe points, signalling/waking, or are not fully supported.

An interrupt handler inherits the patched state of the task it interrupted. A forked child inherits the state of the parent.

A transition can remain stuck if a task sleeps in an affected function. Administrators can inspect `/proc/<pid>/stack` and the transition state, send `SIGSTOP`/`SIGCONT` (or rely on the kernel's periodic fake signal every 15 seconds), or as a last resort write `1` to `/sys/kernel/livepatch/<patch>/force`. The `force` attribute clears the pending patch flag for all tasks and can leave tasks running old code; using it permanently disables removal (`rmmod`) of the patch module and is dangerous. After forcing, a reboot should be planned.

### Disabling and removing

Writing `0` to `/sys/kernel/livepatch/<name>/enabled` starts a transition back to unpatched code (or to the previous patch in a stack). Once all tasks switch, the ftrace handler is removed if no patch modifies that function anymore, and sysfs entries are removed. The module can be unloaded only when no task can still run its code; module removal is refused if the force path was used.

## 4. Cumulative patches and atomic replace

Multiple livepatches modifying the same function form a stack; ordering and maintenance become fragile. A **cumulative patch** includes all changes and replaces previous patches atomically by setting `.replace = true` in `struct klp_patch`:

```c
static struct klp_patch patch = {
	.mod = THIS_MODULE,
	.objs = objs,
	.replace = true,
};
```

When the new patch finishes its transition, all older livepatches are disabled automatically and ftrace handlers are removed from functions no longer modified by the new patch. This gives:

- one transition from old to complete new state;
- no dependency stack between incremental patches;
- removal of no-longer-needed ftrace overhead.

Limitations:

- atomic replace is not straightforward to reverse; keeping `.replace` on released patches makes re-adding an older patch behave like a downgrade;
- only callbacks from the **new** cumulative patch run; callbacks from replaced patches are ignored;
- shadow variables are not migrated automatically; the cumulative patch must define how to carry or clean them up.

A good practice is to clean up shadow variables in a post-unpatch callback rather than blindly in `module_exit()`.

## 5. (Un)patching callbacks

`klp_callbacks` adds optional hooks per `klp_object`:

| Callback | Called |
|---|---|
| `pre_patch` | Before a `klp_object` is patched; returns `0` or `-ERRNO` |
| `post_patch` | After the object is patched and active across all tasks |
| `pre_unpatch` | Before the object is unpatched, while patched code is still active |
| `post_unpatch` | After code is restored and no task runs patched code |

Callbacks execute symmetrically: pre-patch pairs with post-unpatch, post-patch with pre-unpatch. An unpatch callback only runs if its corresponding patch callback ran. A failing `pre_patch` stops patching and causes the module loader to refuse loading either the livepatch or the target module (if the livepatch was already loaded). Callbacks run only if the target object is loaded.

Callbacks are a power feature for:

- updating global data safely;
- emulating patches to `__init`/probe functions that cannot be directly patched;
- patching assembly code that cannot be redirected by ftrace.

They usually need explicit synchronization (mutexes/spinlocks, memory barriers, sometimes `stop_machine()`) because they run in the context of patching while other tasks continue.

## 6. Shadow variables

Shadow variables associate extra data with an existing kernel object without changing its `struct` layout; the parent object is left untouched. The livepatch core stores a global hash table keyed by `<parent pointer, numeric id>`.

API summary:

| Function | Purpose |
|---|---|
| `klp_shadow_get(obj, id)` | Look up shadow data for a parent/id pair |
| `klp_shadow_alloc(obj, id, size, gfp, ctor, ctor_data)` | Allocate a new shadow variable; warns/returns NULL if it already exists |
| `klp_shadow_get_or_alloc(...)` | Return existing shadow data or allocate it; useful for objects already in flight |
| `klp_shadow_free(obj, id, dtor)` | Detach and free one shadow variable; optional destructor |
| `klp_shadow_free_all(id, dtor)` | Free all shadow variables with that id |

`klp_shadow_alloc()`/`klp_shadow_get_or_alloc()` zero the data by default and can call a constructor to initialize it. The constructor runs under the internal `klp_shadow_lock` spinlock, so it must not sleep; callers still need their own locking for operations on the shadow data. Typical uses:

- attach a new spinlock to an existing `struct sta_info` (the mac80211 example in the kernel docs);
- allocate lazily with `klp_shadow_get_or_alloc()` for already-live parent objects;
- mark objects allocated by patched code with a shadow flag.

Lifecycle rule: free the shadow variable before or together with the parent object; otherwise the hash table retains a dangling key or leaks memory.

## 7. Observing and administering livepatches

```bash
# list patches and their state
ls /sys/kernel/livepatch
for p in /sys/kernel/livepatch/*; do
    echo "$p enabled=$(cat "$p/enabled") transition=$(cat "$p/transition")"
done

# tasks in a transition
cat /proc/<pid>/patch_state
cat /proc/<pid>/stack

# loaded modules and metadata
lsmod | grep livepatch
modinfo -F livepatch mypatch.ko

# kernel messages about livepatch/transitions
dmesg | tail -50
```

During a stuck transition:

- inspect `/proc/<pid>/stack` and `/proc/<pid>/patch_state`;
- wake or signal blocking tasks (`SIGSTOP` then `SIGCONT`), or let the automatic fake signal wake them;
- cancel the transition by writing the opposite value to `enabled`;
- use `force` only after collecting stack traces and understanding the safety consequence; it disables module removal and may require a reboot.

Relevant configuration: `CONFIG_LIVEPATCH`, dynamic ftrace support (`CONFIG_DYNAMIC_FTRACE_WITH_REGS`/architecture support), `CONFIG_FUNCTION_TRACER`, `CONFIG_HAVE_RELIABLE_STACKTRACE` on architectures that provide it, and `CONFIG_KPROBES_ON_FTRACE` for probe coordination. Check the target kernel's `Kconfig` for the exact option set.

## 8. Limitations and pitfalls

- **Only ftrace-able functions:** functions marked `notrace`, ftrace/livepatch internals, or code not compiled with the expected function-entry hook cannot be patched.
- **Entry-point redirection only:** patching must happen before parameters/stack are modified; x86-64 needs compiler function-entry instrumentation (`-fentry`).
- **Kretprobes conflict:** kretprobes and livepatch both modify return addresses through ftrace; the first user wins and the other fails.
- **Kprobes on patched functions:** probes in the original function are bypassed when calls are redirected to the new implementation.
- **No ABI magic:** livepatch replaces code under the running kernel's layout and symbol expectations; it does not make incompatible modules or changed structs safe.
- **Semantic consistency is the author's job:** independent function patches are safe only if each function keeps its contract; multi-function locking/lifetime changes need a cumulative patch and careful consistency.
- **Stuck transitions:** sleeping tasks holding an affected call frame block convergence; forcing is dangerous and disables removal.
- **kthreads and architectures:** without reliable stack traces, patching kthreads may require explicit patch points; do not assume every architecture is fully supported.
- **Callbacks in atomic context:** constructors run under a spinlock and callbacks execute during patching; no sleeping/blocking allocations inside them.
- **Shadow variable leaks/dangling parents:** free shadow data alongside the parent; cumulative patches must transfer/clean shadow state explicitly.
- **Signed modules:** a livepatch module is a kernel module and follows the same signing/vermagic/KABI rules; see [[module_loader]] and [[kabi]].

## Sources

- Linux kernel documentation, *Livepatch*: <https://docs.kernel.org/livepatch/livepatch.html>
- Linux kernel documentation, *(Un)patching Callbacks*: <https://docs.kernel.org/livepatch/callbacks.html>
- Linux kernel documentation, *Atomic Replace & Cumulative Patches*: <https://docs.kernel.org/livepatch/cumulative-patches.html>
- Linux kernel documentation, *Livepatch module ELF format*: <https://docs.kernel.org/livepatch/module-elf-format.html>
- Linux kernel documentation, *Shadow Variables*: <https://docs.kernel.org/livepatch/shadow-vars.html>
- Linux kernel documentation, *Livepatching APIs* (`klp_patch`, `klp_object`, `klp_func`, callbacks): <https://docs.kernel.org/livepatch/api.html>
- Kernel source paths: `kernel/livepatch/`, `include/linux/livepatch.h`, `samples/livepatch/`; documentation fetched on 2026-12-22 (docs version 7.4.0). Livepatch modules were not built or loaded on the authoring host.

## Related

- [[kabi]] — KABI, vermagic, symbol CRCs and why out-of-tree modules are tied to kernel builds
- [[module_loader]] — livepatch modules use the normal ELF module loader, signatures and modinfo
- [[kernel_modules]] — module anatomy, build, parameters and lifecycle
- [[debugging_kernel]] — ftrace, kprobes, dynamic debug and kernel diagnostics
- [[kernel_synchronization]] — locks and memory barriers needed around callbacks and shadow data
- [[processes_scheduling]] — task state, context switching and signals used during transitions
- [[sysfs]] — `/sys/kernel/livepatch` attributes and ABI conventions
- [[interrupts]] — interrupt handling context that inherits a task's patched state
