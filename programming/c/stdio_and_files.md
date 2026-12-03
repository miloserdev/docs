---
aliases:
- C stdio
- C file I/O
- formatted input and output in C
- fgets and strtol
tags:
  - c
  - stdio
  - files
  - io
  - parsing
  - cheatsheet
---

# stdio and files: streams, formatting and checked input
> a `FILE *` is a buffered stream; formatted output is convenient, formatted input is fragile, and every call that can fail must be checked

## 1. Streams and buffering

The C standard library exposes three pre-opened streams: `stdin`, `stdout` and `stderr`. A `FILE *` wraps a file descriptor, a buffer and an error/end-of-file state. `stdout` is line-buffered when connected to a terminal and fully buffered otherwise; `stderr` is normally unbuffered.

```c
#include <stdio.h>

static void log_line(const char *s)
{
	fputs(s, stderr);
	fputc('\n', stderr);
}
```

`fputs` does not add a newline; `puts` does, to `stdout`. Mixing `printf` and `write(2)` on the same stream without flushing can reorder output because the C buffer and the kernel buffer are separate.

## 2. Opening and closing files

```c
#include <stdio.h>

static FILE *open_read(const char *path)
{
	FILE *f = fopen(path, "rb");   /* binary: no newline translation */
	if (!f)
		perror(path);
	return f;
}
```

Modes:

| Mode | Meaning |
|---|---|
| `"r"` / `"rb"` | read; fails if the file does not exist |
| `"w"` / `"wb"` | write; truncates or creates |
| `"a"` / `"ab"` | append; creates if needed |
| `"r+"` / `"w+"` / `"a+"` | read and write; the `b` variant is binary |

On POSIX systems `"b"` is a no-op, but it documents intent and matters on other platforms. Always check `fopen` for `NULL`; always check `fclose` for errors on a stream you wrote, because the final flush happens there.

## 3. Formatted output

`printf` writes to `stdout`; `fprintf` writes to a stream; `snprintf` writes to a bounded buffer. The return value is the number of characters that would have been written (for `snprintf`, excluding the terminator), or a negative value on error.

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

static void show(const char *name, uint32_t value)
{
	printf("%-12s %8" PRIu32 " 0x%08" PRIx32 "\n", name, value, value);
}
```

Use the `<inttypes.h>` macros for fixed-width types, `%zu` for `size_t`, `%td` for `ptrdiff_t`, and `%p` for pointers. A width or precision mismatch is a bug even when it happens to print something.

## 4. Formatted input is fragile

`scanf("%s", buf)` has no bound and can overflow. `scanf("%d", &n)` leaves the rest of the line unread. For line-oriented input, read a line and parse it:

```c
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

static int parse_long(const char *s, long *out)
{
	char *end;
	errno = 0;
	long v = strtol(s, &end, 10);
	if (errno == ERANGE || end == s || *end != '\0')
		return -1;
	*out = v;
	return 0;
}

int main(void)
{
	char line[64];
	while (fgets(line, sizeof line, stdin)) {
		long value;
		if (parse_long(line, &value) != 0) {
			fprintf(stderr, "not an integer: %s", line);
			continue;
		}
		printf("%ld\n", value);
	}
	return 0;
}
```

`fgets` keeps the newline if it fits; `strtol` stops at it unless you trim first. A robust parser trims trailing whitespace, checks `errno` for `ERANGE`, and checks that the entire token was consumed.

## 5. Reading and writing records

For binary data, `fread`/`fwrite` transfer whole objects and return the number of complete elements transferred. A short count means an error or end of file; distinguish them with `ferror` and `feof`.

```c
#include <stdio.h>

struct item {
	int id;
	char name[16];
};

static int write_items(FILE *f, const struct item *items, size_t n)
{
	return fwrite(items, sizeof *items, n, f) == n ? 0 : -1;
}

static int read_items(FILE *f, struct item *items, size_t n)
{
	size_t got = fread(items, sizeof *items, n, f);
	return got == n ? 0 : (ferror(f) ? -1 : 1);  /* 1 = short EOF */
}
```

Writing a struct directly is fine for a private cache, but it is **not portable**: padding bytes, integer sizes and endianness differ across ABIs. For a file format, write fixed-width fields explicitly and document the byte order.

## 6. Seeking and errors

`fseek`/`ftell` work on binary streams with `long` offsets; `fseeko`/`ftello` (POSIX) use `off_t` for large files. After an I/O error, `clearerr` resets the error flag. `feof` becomes true only after a read has hit end of file, not before.

A safe replacement write uses a temporary file in the same directory and an atomic rename (POSIX `rename`); the C standard alone does not guarantee atomicity. If the write fails halfway, the original file remains intact.

## 7. A verified example: a temporary binary file and a checked parser

```c
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct item {
	int id;
	char name[16];
};

static int parse_long(const char *s, long *out)
{
	char *end;
	errno = 0;
	long v = strtol(s, &end, 10);
	if (errno == ERANGE || end == s)
		return -1;
	while (*end == ' ' || *end == '\t' || *end == '\n')
		end++;
	if (*end != '\0')
		return -1;
	*out = v;
	return 0;
}

int main(void)
{
	FILE *f = tmpfile();
	if (!f) {
		perror("tmpfile");
		return 1;
	}

	struct item out[2] = {
		{ .id = 1, .name = "alpha" },
		{ .id = 2, .name = "beta" },
	};
	if (fwrite(out, sizeof out[0], 2, f) != 2) {
		perror("fwrite");
		fclose(f);
		return 1;
	}
	rewind(f);

	struct item in[2];
	if (fread(in, sizeof in[0], 2, f) != 2) {
		fprintf(stderr, "short read: %s\n", ferror(f) ? "error" : "eof");
		fclose(f);
		return 1;
	}

	long parsed;
	if (parse_long(" 42 \n", &parsed) != 0) {
		fprintf(stderr, "parse failed\n");
		fclose(f);
		return 1;
	}

	printf("%s %s parsed=%ld\n", in[0].name, in[1].name, parsed);
	if (fclose(f) != 0) {
		perror("fclose");
		return 1;
	}
	return 0;
}
```

Compiled and run with `-fsanitize=address,undefined`; the output is `alpha beta parsed=42`.

## 8. Pitfalls

- Ignoring `fopen` returning `NULL`.
- Ignoring the return value of `fwrite`, `fread` or `fclose`.
- Using `scanf("%s")` without a field width.
- Assuming `feof` is true before a read has actually failed.
- Mixing text and binary modes, or assuming newline translation on every platform.
- Writing structs to a shared file format without fixing padding, width and endianness.
- Leaving a file open on an error path; use a single cleanup label or `goto` as in [[control_flow]].
- Using a fixed `char buf[N]` for a line that may be longer than `N`; detect the missing newline and grow the buffer.

## Sources

- Brian W. Kernighan, Dennis M. Ritchie, *The C Programming Language*, 2nd ed., chapter 7 (input and output) and §5.5 (character pointers and strings).
- ISO/IEC 9899:2018 (C17), §7.21 (input/output), §7.22 (general utilities, `strtol`), §7.5 (error numbers).
- Verified with GCC 16.2.1, `-std=c17 -Wall -Wextra -Werror` and `-fsanitize=address,undefined`; the complete example was compiled and run.

## Related

- [[pointers_and_arrays]] — buffers, strings and the sizes passed to `fread`/`fwrite`
- [[types_and_operators]] — fixed-width types and conversions for file formats
- [[control_flow]] — `goto` cleanup for files and other resources
- [[pty_vt]] — the terminal-side stream that often sits behind `stdin`/`stdout`
