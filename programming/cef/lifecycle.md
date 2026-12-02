---
aliases:
- CEF threading model
- CEF browser lifetime
- cef_api_hash
- CEF UI thread
tags:
  - cef
  - chromium
  - threading
  - lifecycle
  - c-api
  - cheatsheet
---

# CEF threading and lifetime: one thread, one reference, one exit path
> the browser process is a library with a thread contract, an ownership contract, and a process-tree contract

## 1. The thread contract

CEF is not thread-safe in the sense that matters: a defined set of calls belongs to one thread, and that thread is the one that initialized the library. The contract has four parts:

1. `cef_initialize` and the message loop that services it run on the **same** thread. That thread is CEF's UI thread for the rest of the process.
2. Browser-host methods (input, resize, navigation, focus) are UI-thread calls.
3. Render, life-span, display and load callbacks are delivered on the UI thread.
4. Every other thread only queues work; it never calls into the library.

The host may not be able to hand its main loop to CEF — its main loop also drives terminals, input and presentation. In that case it dedicates a thread that becomes CEF's UI thread and communicates through a mutex-protected task queue. CEF's documentation describes the same thread as the main application thread; on platforms where the UI thread must be the process's main thread (macOS), the dedicated-thread arrangement is not available and the host must give CEF the main thread instead.

```mermaid
sequenceDiagram
  participant Main as Host main loop
  participant UI as CEF UI thread
  participant Br as Browser process
  participant Rn as Renderer
  Main->>UI: start thread, cef_initialize
  Main->>UI: task: create browser
  UI->>Br: cef_browser_host_create_browser
  Br-->>UI: on_after_created (take a reference)
  Rn-->>UI: on_paint (frame buffer)
  UI->>Main: queue frame under mutex
  Main->>UI: task: input, resize
  Br-->>UI: on_before_close (release once)
  Main->>UI: cef_shutdown, join thread, dlclose
```

This is the whole lifecycle; the rest of the note explains each constraint and the failure it prevents.

## 2. `cef_api_hash` before any call

A CEF binary and a CEF header can disagree about the ABI. The first call after loading the library is therefore a version probe:

```c
/* the version constant comes from the headers the host was compiled against */
const char *hash = cef_api_hash(CEF_API_VERSION, 0);
if (!hash)
	return -1;    /* binary does not implement this API version */
```

- `CEF_API_VERSION` must match the *binary's* build guards, not the headers' latest value. Binary distributions are usually compiled with every `CEF_API_VERSION` guard enabled, so the constant is pinned to the maximum the binary supports; an older constant asks for a hash table entry that does not exist.
- a mismatch does not fail cleanly: the symptom is a missing symbol, a `NULL` callback or a crash on the first vtable dispatch, often deep in a paint path rather than at load time.
- `cef_api_hash` must run before `cef_execute_process`, `cef_initialize` and every other entry point, including the ones called from subprocesses — each re-executed child repeats the check.

The hash is the cheap check; the expensive one is running a page and confirming that `on_paint` fires. A wrong revision can pass the hash if the constant happens to exist and still misbehave, so pin the header revision and the binary version together in the build files.

## 3. Struct size fields

Every CEF C struct passed by pointer starts with a `size` field. It exists so a library built against newer headers can tell how much of a struct the caller actually initialized.

- always `memset` the struct to zero, then set `size = sizeof(struct)`;
- never pass a stack struct with garbage in fields the caller does not use — the library reads them;
- when the host and the binary are built from different header revisions, a *smaller* size is the only thing that prevents the library from reading past the caller's object;
- a few structs also have padding fields between groups; zeroing is the only reliable initialization across revisions.

A missing `size` (zero) does not fail loudly. The library either ignores the struct or reads defaults, and the setting silently does not apply.

## 4. Initialization and the message loop

```c
/* sketch: the dedicated thread that becomes CEF's UI thread */
static void *cef_thread(void *arg)
{
	cef_main_args_t args = { .argc = g_argc, .argv = g_argv };
	cef_settings_t settings;
	cef_string_t cache = {0};

	memset(&settings, 0, sizeof settings);
	settings.size = sizeof settings;
	settings.no_sandbox = 1;
	settings.windowless_rendering_enabled = 1;
	settings.multi_threaded_message_loop = 0;
	cef_string_set("cache", 5, &cache, 1);
	settings.cache_path = cache;

	if (!cef_initialize(&args, &settings, app, NULL))
		return NULL;

	while (!g_quit) {
		cef_do_message_loop_work();
		drain_host_tasks();                 /* resize, input, creation */
		struct timespec ts = { .tv_nsec = 2000000 };
		nanosleep(&ts, NULL);
	}

	cef_shutdown();
	return NULL;
}
```

`cef_do_message_loop_work()` processes one iteration of the loop and returns. Practical consequences:

- a loop with no sleep burns a core doing nothing;
- a long sleep delays every callback, so paints and load callbacks arrive late; a couple of milliseconds is the usual compromise;
- `cef_run_message_loop()` (which blocks until quit) is the alternative when the thread does nothing else;
- `cef_quit_message_loop()` must not be called from another thread as a shortcut for shutdown — post a quit task instead.

With `multi_threaded_message_loop = 1`, CEF runs its own loop thread and the host no longer owns the UI thread; callbacks then arrive on that thread, and the host must marshal everything. Mixing the two models (setting the flag *and* pumping manually) produces two loops competing for the same state.

## 5. Bridging callbacks to the host loop

Callbacks run on the UI thread and must return quickly. They also must not touch host state that other threads mutate without a lock. The pattern that holds up:

- the UI thread copies data into a queue protected by a mutex (frame buffers, titles, addresses, load states);
- the host main loop drains that queue on its own cadence, performs conversion, layout and presentation;
- the host main loop pushes requests (create, navigate, resize, input) into a second queue that the UI thread drains each iteration;
- no host object is dereferenced from a CEF callback except under the lock that owns it.

A condition variable wakes the host loop when a frame arrives; otherwise it polls on its timer. The reverse direction does not need one: the UI thread wakes every few milliseconds anyway.

The cost of this bridge is visible: one `memcpy` into the queue, a swizzle, a second copy into the view and a texture upload. Removing the copies means letting host code run inside callbacks, which is how deadlocks start.

## 6. Browser ownership

The browser object has explicit reference counting and a lifetime that ends before the process does.

- `on_after_created` delivers the browser. If the host stores the pointer beyond the callback, it takes a reference (`add_ref`).
- `on_before_close` fires when the browser is going away. The stored reference is released **exactly once**, here.
- the pointer must be cleared under the same lock that guards it, before or at release; a stale pointer used for input after close is a use-after-free.
- `do_close` asks the host to close the window, and the browser still delivers `on_before_close`; closing the browser is not the same as destroying the process.

```mermaid
stateDiagram-v2
  [*] --> absent
  absent --> created: create_browser
  created --> live: on_after_created, add_ref
  live --> closing: close / do_close
  closing --> closed: on_before_close, release once
  closed --> absent
```

Two independent counters are easy to confuse: CEF's internal count (what keeps the object alive) and the host's stored pointer (what the host uses). The rule is one reference, one release, on one thread.

Shutdown has two directions and they must not race. The host requests a close (`do_close`, or destroying the pane that owns the browser); CEF reports the end through `on_before_close`. A host that frees the pane as soon as it *requests* the close still receives paints and input callbacks for a browser that is still alive, and the pane data must outlive the request. Free the pane after `on_before_close`, never before.

## 7. Resize, focus and visibility

An offscreen view has no window manager to tell the browser that its size changed. The host must:

- answer the render handler's view-rect query with the current pane rectangle;
- call `was_resized` on the host after a pane geometry change, and `notify_screen_info_changed` when the device scale factor changes;
- call `was_hidden` when the pane is not visible, so the browser can stop producing frames;
- set focus explicitly, since nothing else will.

All of these are UI-thread calls. They are also the ones most often issued from the host thread "because it was convenient": the call appears to work and then a paint arrives with the old dimensions, and the copy in `on_paint` overruns the bridge buffer.

Ordering matters: update the host-side rect under a lock *first*, then call `was_resized` on the UI thread. The next frame then matches the buffer the callback will allocate.

## 8. The GPU process

The embedded Chromium GPU path is the least predictable part of the stack. The recurring failure is a GPU process that crashes and takes the browser's ability to paint with it, most visibly under Wayland compositors and with SwiftShader as the software fallback:

- the browser process stays alive, navigation works, `on_paint` never fires, and the pane is blank;
- the crash reappears after warnings about a lost context or a failed surface creation.

The mitigation is to not depend on it: `ozone-platform=headless`, `disable-gpu` and `disable-gpu-compositing` (see [[offscreen]]) give a stable software path. Enable the GPU only for a known set of display server and driver combinations, and treat "no frames" as a possible GPU-process event rather than a host bug.

## 9. Shutdown and `dlclose`

Unloading a library with live threads is undefined behavior: the threads' code is unmapped while they run, and the crash lands in whatever was returned from `dlopen`.

The sequence that works:

1. close the browser and wait for `on_before_close`;
2. set the quit flag and let the UI thread leave its loop;
3. call `cef_shutdown()` on the UI thread;
4. join the thread;
5. only then `dlclose`.

Subprocesses never reach step 5: after `cef_execute_process` returns a code, the process calls `_exit(code)` and the library stays mapped for the entire (short) life of the child. A child that returns from `main` instead unwinds frames and triggers the stack-guard failure below.

## 10. Process-level hazards

### Zygote forks and the stack guard

Chromium's zygote forks helper processes from a multi-threaded parent. After the fork the child inherits a copy-on-write stack, and when the parent intentionally re-randomizes its stack canary, a frame that was created before the fork and returns after it is checked against a different guard. The result is a `stack smashing detected` abort in a process that never smashed anything.

The rule: code reached after a fork in a CEF child must not return through frames belonging to the host or the library. Subprocess branches terminate with `_exit()` immediately after doing their work.

### Descriptor inheritance

CEF children are `exec`'d copies of the host binary, and `exec` keeps every descriptor that is not close-on-exec. A host that also owns pipes, pty masters or device fds leaks all of them into every renderer and utility process. The classic symptom is a pipe that never reaches EOF because a browser child holds the write end, so a blocking `read()` hangs forever ([[fd_and_poll]]).

- create descriptors with `O_CLOEXEC` (`open`, `pipe2`, `accept4`);
- close capture pipes in the child branch before CEF starts;
- audit with `ls -l /proc/<child>/fd` when a pipe misbehaves; the child shows the inherited end.

### Orphaned children

With `SIGCHLD` ignored the host has no wait status, so child lifetime is enforced from the other side: each child sets `PR_SET_PDEATHSIG` so the kernel kills it when the parent dies ([[processes_signals]]).

```c
/* in each forked child, before any CEF work */
prctl(PR_SET_PDEATHSIG, SIGKILL);
if (getppid() == 1)
	_exit(1);        /* parent died between fork and prctl */
```

The `getppid()` check is not paranoia: the parent can die in the window between `fork` and `prctl`, and the death signal would then be armed against a parent that already does not exist.

## 11. Texture tags and popups

Two host-side lessons complete the lifetime picture.

**Texture tags.** The renderer caches uploaded textures by a tag chosen by the host. Tags are not namespaced, so a browser frame and an image pane that pick the same tag overwrite each other's cache entry. The visible failure is a pane showing another pane's pixels for seconds until something forces a re-upload. Assign disjoint tag ranges per view kind and bump a generation counter on every paint ([[decode]] uses the same mechanism for still images).

Three rules keep such a cache coherent:

- reserve a numeric range per view kind — frames, images, glyphs — and allocate tags only from it;
- treat the tag as identity and the generation as version: the same tag with a new generation updates the texture, it does not create a second one;
- never derive a tag from a hash of the pixels; identical content in two panes is still two independently clipped quads.

**Popups.** `on_before_popup` returns nonzero to cancel the popup; the host then receives the URL and opens it as a new pane ([[offscreen]]). In-page popups — select menus, context menus — are not windows: they arrive as `PET_POPUP` paints with their own small rectangle, and the host draws them over the view at the popup origin. Ignoring the paint type either drops the popup or stretches it across the whole pane.

## 12. Failure modes

- **Deadlock at shutdown** — the host thread called a UI-thread method while the UI thread was waiting for the host thread. Only the queue crosses threads.
- **`stack smashing detected` in a child** — a subprocess returned through a pre-fork frame; use `_exit`.
- **Hang in a capture `read()`** — a CEF child inherited the pipe's write end; `O_CLOEXEC` on every descriptor.
- **"No frames" after a while** — GPU process crash loop; fall back to software compositing.
- **Use-after-free on a browser handle** — reference released twice, or not released at all because `on_before_close` never ran; the second case leaks the browser and keeps the process alive.
- **Wrong-size frame** — resize applied on the host thread, or the view rect answer and the `was_resized` call raced.
- **Crash in `dlclose`** — threads were still running; join before unloading, and never unload in a subprocess.
- **Version mismatch at start** — `cef_api_hash` skipped or compiled against a newer constant than the binary supports.

## Related

- [[offscreen]] — the paint, input and settings side of the same integration
- [[fd_and_poll]] — close-on-exec and blocking reads on inherited descriptors
- [[processes_signals]] — parent-death signals, `SIGCHLD` and child lifetime
- [[background_blur]] — compositor-specific behavior that affects the GPU path
- [[rendering]] — where host-side frames and textures are actually consumed
