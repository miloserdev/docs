---
aliases:
- args dispatcher
- iproute2-style CLI library
tags:
  - c
  - cli
  - repl
  - readline
  - embedded
  - header-only
  - library
  - cheatsheet
---

# args_dispatcher: hierarchical CLI and REPL in C
> one command tree, two frontends: argv and readline

**Source code:** [github.com/miloserdev/args_dispatcher](https://github.com/miloserdev/args_dispatcher)

## 1. The model

args_dispatcher is a header-only C library for building command-line tools in the style of iproute2: `ip addr add 10.0.0.1/24 dev eth0` instead of `tool --addr --add --dev=eth0`. Commands live in a tree of static tables, are matched by exact name or unique abbreviation, and take typed `keyword [value]` options in free order.

The whole model is three ideas:

- **Command tree.** Each level is an array of `args_command_t`, terminated by a `name == NULL` entry. A node either runs a handler, descends into a sub-table, or both.
- **One input line.** `argv` is joined back into a single line, tokenized in place, and dispatched by walking the tree. Because the input is just "a line", the same tree serves a one-shot CLI, an interactive REPL, or lines read from a config file.
- **Two-level options.** Positional arguments come first (a fixed count per command), everything after them is `keyword [value]` pairs, the way `ip route ... via ... dev ... onlink` works.

Dispatch walks the tree token by token: look up the token in the current table (exact match wins, unique prefix accepted), run the node's handler if it has one, descend into its sub-table if it has one, repeat with the next token.

## 2. Getting the library

The library is `src/args.h` plus the logging macros in `src/debug.h`. Copy both into your project, add `-Isrc`, done: C11, only libc, no heap allocations in the dispatcher. GNU readline is needed only if you build the interactive REPL part (`ARGS_REPL`).

```
src/args.h              the library (include this)
src/debug.h             logging macros used by args.h and the demos
examples/example.c      one-shot CLI frontend
examples/example_repl.c interactive readline REPL frontend
examples/commands/      demo command set: ip, chassis, power, info
tests/run.sh            test suite: CLI, REPL, completion, ASan/UBSan, leaks
Config.in               Buildroot package fragment
```

Build and test the demos:

```bash
make           # build/example, build/example_repl (needs libreadline)
make test      # 200+ cases; uses ASan/UBSan when available
make install   # PREFIX defaults to /usr/local
```

## 3. A minimal CLI

A command is a handler plus a table entry; a table is an array plus a terminator. This is a complete working tool:

```c
/* mycli.c */
#include <stdio.h>
#include "args.h"

static int led_off ( args_context_t *ctx )
{
	(void) ctx;
	printf ( "led off\n" );
	return 0;
}

static int led_on ( args_context_t *ctx )
{
	(void) ctx;
	printf ( "led on\n" );
	return 0;
}

static args_command_t led_table[] = {
	{ "off", led_off, NULL, 0, "Switch the LED off", NULL },
	{ "on",  led_on,  NULL, 0, "Switch the LED on",  NULL },
	{ NULL, NULL, NULL, 0, NULL, NULL },
};

static const args_command_t led = { .name = "led", .next = led_table };

static args_command_t root[] = {
	led,
	{ .name = NULL },
};

int main ( int   argc,
	   char *argv[] )
{
	char  buf[MAX_LINE];
	char *line = args_parse ( buf, sizeof ( buf ), argc, argv );
	if ( line == NULL )
		return 1;

	args_argv_t    av;
	args_context_t ctx = { .av = &av, .line = line, .command = root };

	if ( args_tokenize ( &ctx ) == 0 || args_dispatch ( &ctx ) < 0 )
		return 1;

	return 0;
}
```

Build and run:

```console
$ cc -Isrc -o mycli mycli.c
$ ./mycli led on
led on
$ ./mycli l on         # abbreviations work at every level
led on
```

The four dispatcher calls are always the same: `args_parse()` joins `argv` into a writable buffer, `args_tokenize()` splits it (this modifies the buffer), `args_dispatch()` walks the tree, and the return value maps to the exit status. The line can also come from anywhere else — a REPL prompt, a socket, a config file — as long as the buffer is writable.

## 4. Command tables

Each node of the tree is:

```c
struct args_command_t
{
	const char     *name;   /* keyword: exact match, else unique prefix      */
	int ( *fn ) ( args_context_t *ctx ); /* handler; NULL for a group      */
	args_command_t *next;   /* subcommand table; == own table: repeatable   */
	size_t          args;   /* positional args consumed before fn runs      */
	const char     *help;   /* one-liner, shown by help and usage errors    */
	args_keyword_t *kw;     /* "keyword [value]" options, may be NULL       */
};
```

The combination of `fn` and `next` defines four node kinds:

|fn|next|kind|behavior|
|---|---|---|---|
|yes|NULL|leaf|runs, the line ends here|
|NULL|table|group|descends; typed alone, prints its subcommands|
|yes|table|parent|handler runs first, then dispatch descends|
|yes|own table|chain|command is repeatable on the same line (section 7)|

A node with `fn == NULL && next == NULL` is a configuration error and is reported as such at dispatch time.

**Positional arguments.** `args` is the fixed number of tokens the handler consumes. Dispatch checks that they exist before calling (otherwise it prints `usage: <help>`), and inside the handler `ctx->idx` points at the first one:

```c
static int chassis_identify ( args_context_t *ctx ) {
	log_info ( "[fn] chassis identify=%s", ctx->av->tokens[ctx->idx] );
	return 0;
}

/* in the table: */
{ "identify", chassis_identify, NULL, 1, "Blink identify LED [on|off|<sec>]", NULL },
```

**Parent nodes.** A node with both `fn` and `next` runs its handler and then descends — the demo uses this for `chassis status`, where the `chassis` handler runs a scan before the subcommand executes.

**Handlers** return 0 on success; a negative return aborts dispatch with an error and a non-zero exit status. A positive return is treated as success. Useful context fields:

|field|meaning|
|---|---|
|`av`|tokenized line (`tokens` + `count`)|
|`idx`|index of the handler's first positional argument|
|`command`|the matched command (e.g. to reach its `kw` table)|
|`data`|free pointer for application state|
|`depth`|current subcommand depth (used for log indentation)|
|`repl`|non-NULL only in a REPL|

`args_dispatch()` returns 0 on success and -1 on any error: unknown or ambiguous command, usage error, or a handler that returned < 0.

## 5. Keyword options

Keywords are the iproute2-style trailing options: `via 10.0.0.254 dev eth0 onlink`. Each command owns a table of them; the handler opts in by calling `args_parse_keyword()`, which parses everything after the positional arguments:

```c
enum { RT_VIA, RT_DEV, RT_ONLINK, RT_N };

static args_keyword_t kw[] = {
	[RT_VIA]    = { "via",    0, 0, NULL }, /* takes a value, optional     */
	[RT_ONLINK] = { "onlink", 1, 0, NULL }, /* flag: no value, "" when set */
	[RT_DEV]    = { "dev",    0, 1, NULL }, /* required                    */
	[RT_N]      = { NULL },
};

static int route_add ( args_context_t *ctx )
{
	args_keyword_t *kw = ctx->command->kw;

	if ( args_parse_keyword ( ctx ) != 0 )
		return -1; /* unknown, ambiguous, duplicated or missing keyword */

	if ( kw[RT_DEV].val != NULL )
		; /* keyword was given, .val holds its value */

	return 0;
}
```

The fields are `key`, `flag` (1 = keyword without a value), `required` (1 = command fails when absent), and `val`, which the parser fills in. After a successful parse `.val` is:

- `NULL` — the keyword was not given,
- `""` — a flag that was given (`onlink`),
- the value string otherwise.

Parsing rules, all enforced with a logged reason: keywords may appear in any order; duplicates are an error; unknown keywords are an error; a value keyword at the end of the line is an error; missing `required` keywords are an error. Keywords abbreviate like commands (`d eth0` = `dev eth0`), and a value is never re-parsed as a keyword — `dev d` stores `"d"`.

Indexing the table with an enum (`kw[RT_VIA].val`) keeps handlers readable; that is how `examples/commands/ip.h` implements `ip addr/route/link/neigh`.

## 6. Matching rules

One function does all lookups, for commands and keywords alike: exact match wins, otherwise a unique prefix is accepted, an ambiguous prefix is rejected:

```console
$ ./example pow on             # unique prefix at the root
$ ./example ch bootdev pxe     # unique prefix at both levels
$ ./example power o
error: ambiguous command o     # on / off
$ ./example i s
error: ambiguous command i     # info / ip
```

Matching is case-sensitive: `CHASSIS` is an unknown command. The generic form is exposed as a macro and works on any NULL-terminated array of structs with a name field:

```c
int idx = args_find ( token, table, args_command_t, name, ARGS_NT );
/* element index, ARGS_NONE (-1) or ARGS_AMBIGUOUS (-2) */
```

Reuse it for your own lookup tables (device lists, protocol names) so abbreviations behave identically everywhere.

## 7. Chains: self-loop tables

A node whose `next` points to the table it lives in makes the command repeatable: after the handler runs, dispatch continues in the same table, so several commands can be typed on one line, like statements separated by an implicit semicolon:

```c
static args_command_t info_table[] = {
	{ "set",  info_set,  info_table, 2, "set <what> <to>", NULL },
	{ "show", info_show, info_table, 1, "Show info", NULL },
	{ NULL,   NULL,      NULL,       0, NULL, NULL },
};
```

```console
$ ./example info set a b set c d
[fn] info set a=b
[fn] info set c=d
```

Every chain member is dispatched normally, so each one must get its own positional arguments — in `info set a b show` the trailing `show` fails with a usage error because the demo's `show` expects one. A chain also aborts on the first error: if a handler returns < 0 or a token is unknown, the rest of the line does not run. This is the mechanism for batch-style input (`set x 1 set y 2 ...`) without any extra parsing.

## 8. Validating values

The library gives one helper for numbers; everything else is a plain function you write once per value type. `args_parse_uint()` rejects empty strings, signs, non-digits and out-of-range values:

```c
unsigned long mtu;

if ( args_parse_uint ( kw[LINK_MTU].val, 68, 65535, &mtu ) != 0 ) {
	log_info ( "error: invalid mtu <%s> (68..65535)", kw[LINK_MTU].val );
	return -1;
}
```

The demo `ip` command shows the pattern for richer types — an address/prefix validator built on `inet_pton()`, an interface-name check, a MAC check:

```c
/* aa:bb:cc:dd:ee:ff */
static int ip_valid_mac ( const char *s ) {
	if ( strlen ( s ) != 17 )
		return 0;
	for ( int i = 0; i < 17; i++ ) {
		char c = s[i];
		if ( i % 3 == 2 ) {
			if ( c != ':' ) return 0;
		} else if ( !( ( c >= '0' && c <= '9' ) || ( c >= 'a' && c <= 'f' )
			       || ( c >= 'A' && c <= 'F' ) ) )
			return 0;
	}
	return 1;
}
```

The convention worth copying: parse keywords first, then validate every value, then act — never act on a half-validated line. Cross-field rules (route needs `via` or `dev`, `onlink` needs `via`, `up` conflicts with `down`) are plain `if`s after the per-value checks.

## 9. The REPL and tab completion

Defining `ARGS_REPL` before including `args.h` pulls in readline and the completion engine. The REPL frontend reuses one context and re-dispatches every line through the same tree the CLI uses:

```c
#define ARGS_REPL
#include "args.h"

static args_command_t cmd_table[] = { led, { .name = NULL } };

/* readline callbacks carry no user data, so the context lives here */
static args_context_repl_t repl = { .root = cmd_table };
static args_argv_t         av;
static args_context_t      ctx = { .av = &av, .repl = &repl };

static char **complete ( const char *text, int start, int end )
{
	(void) end;
	return args_complete ( &ctx, rl_line_buffer, text, start );
}

int main ( void ) {
	rl_attempted_completion_function = complete;

	char *line;
	while ( ( line = readline ( "> " ) ) != NULL ) {
		if ( line[0] == '\0' ) { free ( line ); continue; }
		if ( strcmp ( line, "exit" ) == 0 ) { free ( line ); break; }

		add_history ( line );

		/* reset per line: the dispatcher mutates all of this */
		ctx.line    = line;
		ctx.command = cmd_table;
		ctx.idx     = 0;
		ctx.depth   = 0;
		ctx.data    = NULL;

		if ( args_tokenize ( &ctx ) > 0 )
			args_dispatch ( &ctx );

		free ( line );
	}
	return 0;
}
```

Build it with `-lreadline`. Tab completion works at every position:

- command names at any level (`ch<Tab>` → `chassis`);
- keyword names of the current command, without re-offering ones already typed (`ip a a 10.0.0.1/24 dev eth0 <Tab><Tab>` offers only `broadcast` and `label`);
- per-command help when the cursor sits past a complete command or on a keyword value position — the one-liner is printed under the prompt.

Keyword *values* are not completed (no per-keyword value completers). The completion machinery builds its match lists with `malloc`, as readline requires — that is the only heap use in the library.

## 10. Structuring a real application

The demos scale by one rule: **one header per command group**, each exporting a single `const args_command_t`:

```c
/* commands/power.h */
static args_command_t power_table[] = {
	{ "status", power_status, NULL, 0, "Show power status", NULL },
	{ "on",     power_on,     NULL, 0, "Power on the chassis", NULL },
	{ "off",    power_off,    NULL, 0, "Power off the chassis", NULL },
	{ NULL,     NULL,         NULL, 0, NULL, NULL },
};

const args_command_t power = { .name = "power", .next = power_table };
```

The root table just lists them:

```c
args_command_t cmd_table[] = {
	chassis,
	power,
	info,
	ip,
	{ .name = NULL },
};
```

Shared state travels through `ctx->data` — a parent handler can attach a struct that subcommand handlers read. The demo also uses it to prove state does not leak between REPL lines (the context is reset per line).

Write `help` strings as usage lines (`"add <addr>[/plen] dev <if> [label <s>]"`): dispatch prints them verbatim as `usage: ...` when positional arguments are missing, and `args_help()` prints the whole tree when a group command is typed alone.

Note the single-translation-unit design: command headers define non-`static` globals, so include them from exactly one `.c` file (the demos are one-file programs). This is also what makes the whole tool trivially cross-compilable — one compile command, no link dependencies beyond libc (+readline).

## 11. Testing a command tree

`tests/run.sh` is a good template for testing your own tree. It builds the binaries (with ASan/UBSan and LeakSanitizer when available) and drives them with golden-output checks:

- **CLI cases**: run the binary, grep stdout, assert the exit code (`cli $EX power on; has '\[fn\] power on'; rc_is 0`).
- **REPL cases**: pipe lines into the binary, including raw keystrokes — `\t` for Tab, `\x15` (Ctrl-U) to discard the line — and assert on the rendered completion output.
- **Parity cases**: the same input through the CLI and the REPL must produce identical dispatcher output; this is what guarantees the two frontends never diverge.
- **Synthetic tables** (`tests/example_test.c`): a separate tiny binary over a made-up tree covers dispatcher semantics the real commands cannot — exact-vs-prefix collisions (`ab`/`abc`), handler return codes, long chains, the 32-token boundary.
- **xfail markers**: known defects (no quoting, extra tokens silently ignored, no `-h`) are encoded as expected-failures, so the suite documents them and notices when they get fixed.

The suite is plain bash with four assertion helpers (`has`, `lacks`, `count`, `rc_is`) — no framework. Copying the pattern for a new command group is a matter of adding `begin`/`end` blocks.

## 12. What you can build with it

- **BMC / chassis management console.** The demo command set is already one: `chassis identify|bootdev|policy`, `power on|off|status`. Add handlers that talk to the hardware (IPMI, GPIO, serial) and you have an OpenBMC-style CLI for a board, exposed over a UART or SSH.
- **Network device configuration shell.** `examples/commands/ip.h` implements a working iproute2 subset (`addr/route/link/neigh` with full validation). The same shape scales to switch/router config CLIs — Cisco-style abbreviations come for free.
- **Debug and diagnostics shell inside a daemon.** Compile the tree into your service, run the REPL on a debug TTY or behind a Unix socket, and expose internal state as commands (`cache show`, `worker N restart`). The dispatcher does no heap allocation, so it is safe to bolt onto long-running processes.
- **Firmware and embedded tooling.** Fixed buffers, libc only, one translation unit — it fits bare-ish targets where getopt-style flat flags stop scaling. The repo ships a `Config.in` for Buildroot packaging (see [[buildroot_custom_board|Buildroot: custom boards]] for wiring external packages).
- **Scriptable tools with one syntax for humans and scripts.** Interactive bring-up happens in the REPL; the exact same lines then go into shell scripts as one-shot invocations or into a file replayed line by line at boot — no second parser, no drift between the two.

When not to use it: if you need GNU-style flags (`-f`, `--long`), use getopt/argp; if values must contain spaces, there is no quoting; if you need permissive licensing, note the library is GPL-2.0-or-later and the REPL links GPL readline.

## 13. Limitations

- Tokenizing splits on whitespace only: no quoting (`"a b"` becomes two tokens).
- Input is capped at `MAX_TOKENS` (32) tokens and `MAX_LINE` (256) bytes; excess is rejected or truncated rather than reported precisely.
- Extra tokens after a command with no subcommands and no `kw` table are silently ignored (`power on off` runs `power on`).
- No built-in `-h` / `--help` handling.
- Matching is case-sensitive.
- Keyword value completion is not implemented (only names complete).

## Common pitfalls

- **Storing `kw[].val` or `tokens[]` pointers** — they point into the writable line buffer (tokenizing inserts NULs in place), and the REPL frees the line after each command. `strdup` anything that must outlive the handler.
- **Forgetting `args_parse_keyword()` in the handler** — keywords are parsed on demand, not by the dispatcher; without the call `.val` stays NULL and trailing tokens go unchecked. The call also resets all `.val` fields, which is what makes static tables reusable.
- **Keyword tables are mutable static state** — the parser writes `.val` into the shared table, so two threads dispatching concurrently race. Serialize dispatches or give each thread its own tables.
- **Logging macros need `ctx` in scope** — `log()` / `log_info()` from `debug.h` read `ctx->depth` for indentation; in helpers without a `ctx` parameter use plain `printf`/`fprintf`. The same macros print the library's own dispatch trace — shadow `debug.h` to redirect or silence it.
- **`help` doubles as the usage message** — write it as a usage line with placeholders, or missing-argument errors will print prose.
- **Duplicate symbols at link time** — command headers define non-`static` `const args_command_t` globals; include them from one `.c` file only (or mark them `static`).
- **Flags yield `""`, not `"1"`** — test `val != NULL` for presence, never the content.
- **Extra tokens silently ignored** — a leaf command without keywords accepts trailing garbage. If that matters, compare `ctx->idx` against `ctx->av->count` in the handler.
- **REPL state leaks between lines** — the dispatcher mutates `ctx`; reset `line`, `command`, `idx`, `depth`, `data` before every `args_tokenize()`, as `example_repl.c` does.
- **`args_parse()` returns NULL, not a truncated line** — check it; a 300-char command line must fail loudly, not dispatch half a command.
- **Case sensitivity surprises users** — `CHASSIS` is unknown; normalize input yourself if you want case-insensitive commands.
- **Chained commands abort on first error** — in `info set a b bogus show`, `show` never runs; do not rely on later chain members as cleanup.

## Related

- [[buildroot_custom_board]] — packaging the library with the shipped `Config.in`
