---
aliases:
- POSIX process model
- fork and exec
- child process lifetime
- POSIX signal handling
tags:
  - posix
  - c
  - processes
  - signals
  - fork
  - cheatsheet
---

# POSIX processes and signals: fork, exec and lifetime
> fork copies, exec replaces, and a child that returns through its parent's frames is a bug

## 1. The model

A POSIX process is an address space, a set of credentials, a signal disposition table and a descriptor table. Two calls move between processes:

- `fork()` duplicates the calling process. The child gets a copy of the address space (pages are copy-on-write until either side writes), a copy of the descriptor table, and an independent program counter.
- `execve()` and its wrappers (`execlp`, `execvp`) replace the calling process image with a new program. The pid stays the same, the descriptor table stays the same, the signal table is mostly reset.

The child exists between the two calls only for the code the parent wrote. That window is where most process bugs live: descriptors leak through exec, stdio buffers are duplicated in memory, and the child can return into frames that belong to the parent's library.

In a multithreaded program only async-signal-safe functions may be called between `fork()` and `exec` (POSIX). Another thread may hold `malloc` or stdio locks at the moment of fork, and those locks are copied as held. If the child needs more than `dup2`, `setpgid`, `prctl`, `signal` and `exec`, use `posix_spawn()` instead, or keep a helper process.

## 2. fork plus exec

The pattern is always the same: create a pipe with close-on-exec, fork, in the child wire the pipe to the standard streams and exec, in the parent close the unused end.

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <signal.h>
#include <sys/prctl.h>
#include <sys/wait.h>
#include <unistd.h>

/* sketch: start a child with its stdout connected to a pipe */
static pid_t spawn(char *const argv[], int *out_fd)
{
	int p[2];
	if (pipe2(p, O_CLOEXEC) != 0)
		return -1;

	pid_t pid = fork();
	if (pid < 0) {
		close(p[0]);
		close(p[1]);
		return -1;
	}
	if (pid == 0) {
		/* child: only async-signal-safe calls from here to exec */
		prctl(PR_SET_PDEATHSIG, SIGTERM, 0, 0, 0);
		dup2(p[1], STDOUT_FILENO);   /* clears FD_CLOEXEC on the new fd */
		signal(SIGPIPE, SIG_DFL);    /* ignored dispositions survive exec */
		execvp(argv[0], argv);
		_exit(127);                  /* exec failed; never return */
	}

	close(p[1]);                         /* child owns the write end now */
	*out_fd = p[0];
	return pid;
}
```

`pipe2()` sets `FD_CLOEXEC` on both ends atomically. `dup2()` produces a descriptor without close-on-exec, which is exactly what the child's stdout must be: it is meant to survive exec. Everything else the parent owns must not.

The parent reads the output. If a descriptor without `FD_CLOEXEC` survives into an exec'd child, the parent's `read()` never sees end-of-file, because a write end is still open somewhere in the process tree. The fix is `O_CLOEXEC` at creation and `fcntl(fd, F_SETFD, FD_CLOEXEC)` for descriptors inherited from elsewhere; the latter is not atomic with `open`, so prefer the creation flags in threaded code.

`pipe2()` and `PR_SET_PDEATHSIG` are Linux/glibc interfaces; on other POSIX systems they need the `pipe` + `fcntl` and process-group equivalents.

## 3. forkpty

`forkpty()` (declared in `<pty.h>`, linked with `-lutil` on glibc) combines `openpty`, `login_tty` and `fork`:

1. allocate a pty pair;
2. in the child, make the slave the controlling terminal and attach stdin, stdout and stderr to it;
3. start a new session so the child is a session leader with no controlling terminal until `login_tty` claims one.

```c
#include <pty.h>
#include <termios.h>

/* sketch: pty pane setup */

struct winsize ws = { .ws_row = 24, .ws_col = 80 };
int master = -1;
pid_t pid = forkpty(&master, NULL, NULL, &ws);

if (pid == 0) {
	execl("/bin/sh", "sh", (char *)NULL);
	_exit(127);                 /* forkpty child still must _exit on failure */
}
```

The parent keeps `master`: reads receive the terminal's output, writes go to its input. The child is a normal terminal session — signals from the line discipline (`SIGINT` from Ctrl-C, `SIGHUP` when the master closes) arrive at the foreground process group. Resize is `ioctl(master, TIOCSWINSZ, &ws)`. See [[pty_vt]] for the terminal side and [[tty_subsystem]] for the kernel object behind it.

## 4. Waiting and child lifetime

`waitpid(pid, &status, 0)` blocks until one child changes state; `WIFEXITED`/`WEXITSTATUS` decode the status. Without a wait, a terminated child stays a zombie until the parent exits.

`SIGCHLD` ignored (`signal(SIGCHLD, SIG_IGN)`) changes that contract:
POSIX lets the implementation discard the status of children whose parent ignores `SIGCHLD`: children are reaped automatically, no zombies accumulate, and `waitpid()` fails with `ECHILD` because there is nothing left to report. That is a valid trade — no reaping logic, no exit codes — but it makes wait-based lifetime management impossible. Do not mix the two without deciding which one owns reaping.

Child lifetime is then expressed with `PR_SET_PDEATHSIG`:

```c
/* sketch: PDEATHSIG and the fork/prctl race */
pid_t parent = getpid();
pid_t pid = fork();
if (pid == 0) {
	prctl(PR_SET_PDEATHSIG, SIGTERM, 0, 0, 0);
	if (getppid() != parent)
		_exit(127);   /* parent died between fork and prctl */
	/* ... */
}
```

Three properties matter:

- the setting is **not inherited**: a child forked by the child must set its own;
- Linux delivers the signal when the creating **thread** exits, not necessarily when the whole parent process exits;
- the setting is cleared on `exec` if the new image changes the effective credentials (setuid/setgid binaries), so a child that needs it must be trusted to set it again or must not exec a privileged binary.

The race between `fork` and `prctl` is real: if the parent dies first, the child is reparented and would otherwise run forever. Comparing `getppid()` with the pid captured before the fork closes it.

`PDEATHSIG` protects the direct child only. A shell that starts grandchildren leaves them behind; when the parent goes away, a process-group signal (`setpgid` in the child, then `kill(-pgid, SIGTERM)`) covers the whole tree.

## 5. Signals a long-lived process must handle

| Signal | Source | Disposition |
|---|---|---|
| `SIGINT` | Ctrl-C in a terminal, or `kill -INT` | catch: request clean shutdown |
| `SIGTERM` | service manager, `kill` | catch: same shutdown path as `SIGINT` |
| `SIGHUP` | controlling terminal closed, session hangup | catch: shutdown or reload, depending on policy |
| `SIGPIPE` | write to a pipe/socket whose read end is closed | ignore, handle `EPIPE` on the write |
| `SIGCHLD` | child state change | ignore to auto-reap, or handle with `waitpid` |

A handler must call only async-signal-safe functions. The standard shape is a flag plus a self-pipe:

```c
/* sketch: handler-side wakeup, installed once at startup */
static int sig_pipe[2] = { -1, -1 };

static void on_signal(int sig)
{
	unsigned char b = (unsigned char)sig;
	ssize_t n = write(sig_pipe[1], &b, 1);
	(void)n;               /* the only safe way to wake a poll() loop */
}

static void install_handlers(void)
{
	if (pipe2(sig_pipe, O_CLOEXEC | O_NONBLOCK) != 0)
		abort();
	struct sigaction sa = { .sa_handler = on_signal };
	sigemptyset(&sa.sa_mask);
	sigaction(SIGINT, &sa, NULL);
	sigaction(SIGTERM, &sa, NULL);
	sigaction(SIGHUP, &sa, NULL);
	signal(SIGPIPE, SIG_IGN);
	signal(SIGCHLD, SIG_IGN);
}
```

The read end of `sig_pipe` joins the main `poll()` set; a byte in it means "a signal arrived", and the loop decides what to do at a safe point. Linux also offers `signalfd`, which turns the signal set into a readable descriptor without a handler. [[fd_and_poll]] shows how the descriptor is integrated.

Ignoring `SIGPIPE` is mandatory for any process that writes to pipes it does not control: the default action is termination, and a closed reader turns an ordinary write error into process death. Two details:

- ignored dispositions are **inherited across exec**, so an exec'd child that expects the default must reset it before `exec` (the snippet in §2 does);
- a write that returns `EPIPE` still needs handling: the output stream is gone, not just slow.

## 6. _exit in children

After `fork()`, the child must terminate with `_exit()`, never with `exit()` and never by returning from `main`:

- `exit()` runs `atexit` handlers, flushes stdio buffers and runs the C library's cleanup. The child inherited the parent's buffered output, so unflushed data may be written twice, once by each process.
- Returning from the child's function unwinds frames created by the parent's libraries. Some runtimes deliberately re-randomize the stack canary after fork; a child that returns through such a frame compares a stale canary and aborts with a stack-smashing report that has nothing to do with a real overflow.
- `_exit()` terminates the process immediately: no unwinding, no flushing, no `atexit`. That is the correct semantics for a child that is about to `exec` anyway.

```mermaid
sequenceDiagram
    participant P as Parent
    participant C as Child
    P->>P: pipe2(O_CLOEXEC), fork
    P->>C: fork returns 0
    C->>C: prctl(PDEATHSIG), dup2, exec
    P->>P: close write end, poll read end
    C-->>P: output bytes
    C-->>P: EOF when child exits
    P->>P: SIGCHLD ignored, no wait status
```

The parent's read end reports end-of-file when every copy of the write end is closed: the child's, and any duplicate that leaked into a grandchild. Descriptor hygiene and process lifetime are the same problem seen from two sides.

## 7. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| `read()` on a pipe never returns 0 | a child inherited the write end | `O_CLOEXEC` at creation, `FD_CLOEXEC` on foreign fds |
| stack-smashing abort right after fork | child returned through parent library frames | `_exit()` in every child path |
| zombies accumulate | `SIGCHLD` default and no `waitpid` | reap, or `SIGCHLD = SIG_IGN` |
| `waitpid` returns `ECHILD` | `SIGCHLD` ignored, statuses discarded | do not ignore `SIGCHLD` if exit codes matter |
| child survives the parent | no `PDEATHSIG`, or it was cleared by exec | set it in the child, check `getppid()`, kill the group |
| process dies on a closed pipe | `SIGPIPE` not ignored | ignore it, handle `EPIPE` |
| duplicate output after fork | `exit()` or unflushed stdio in the child | `_exit()`, flush before fork |
| handler hangs or crashes | non-async-signal-safe call inside the handler | flag or self-pipe, act in the main loop |

> [!warning] Signals are not a control channel
> A signal handler is not a place for locking, allocation, logging or rendering. It sets state and returns; the event loop does the work.

## Related

- [[fd_and_poll]] — the descriptors created here are driven by one poll loop
- [[pty_vt]] — forkpty and the terminal session behind it
- [[tty_subsystem]] — controlling terminals, sessions and line discipline
- [[libinput]] — input events that a console backend forwards into a pty
- [[character_devices]] — the kernel side of the descriptors the child inherits
- [[signal_abi]] — kernel signal frame, `rt_sigaction` and `rt_sigreturn` details
- [[clone_tls_rseq]] — thread creation, TLS setup and rseq for runtimes
