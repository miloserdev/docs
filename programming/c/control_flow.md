---
aliases:
- C control flow
- C switch and loops
- goto cleanup in C
- statements in C
tags:
  - c
  - control-flow
  - statements
  - loops
  - switch
  - cheatsheet
---

# C control flow: branches, loops and the disciplined `goto`
> statements decide what runs next; the interesting bugs are the missing `break`, the dangling `else` and the loop that never advances

## 1. Statements and blocks

C has expression statements, compound statements (blocks), selection statements (`if`, `switch`), iteration statements (`while`, `do`, `for`), jump statements (`break`, `continue`, `return`, `goto`) and labels. A block introduces a scope; declarations may appear since C99.

```c
int total = 0;
for (int i = 0; i < 4; i++) {
	int square = i * i;
	total += square;
}
```

`i` and `square` are scoped to the block. The loop body is one statement; braces make it a compound statement, which is almost always what you want.

## 2. `if` and the dangling `else`

An `else` binds to the nearest unmatched `if`. Without braces, an added statement can silently change which branch owns the `else`:

```c
if (ready)
	if (valid)
		run();
else
	report();   /* belongs to the inner if */
```

Always brace multi-line branches. For simple guards, an early return keeps nesting shallow:

```c
static int handle(const struct request *r)
{
	if (!r) return -1;
	if (r->length == 0) return 0;
	return process(r);
}
```

## 3. `switch` is a computed jump

`switch` selects a case label and then falls through until a `break` or the end of the switch. Fall-through is sometimes intentional (grouping cases); otherwise a missing `break` is a bug.

```c
#include <stdio.h>

static const char *classify(char c)
{
	switch (c) {
	case 'a': case 'e': case 'i': case 'o': case 'u':
		return "vowel";
	case '0': case '1': case '2': case '3': case '4':
	case '5': case '6': case '7': case '8': case '9':
		return "digit";
	case ' ':
	case '\t':
	case '\n':
		return "space";
	default:
		return "other";
	}
}
```

The controlling expression must have an integer type. `case` labels are integer constant expressions and must be unique. A `default` label is optional; placing it last is a convention, not a requirement. Compilers warn about implicit fall-through under `-Wimplicit-fallthrough`; mark intentional fall-through explicitly.

## 4. Loops

- `while (cond) body` — test before the body; may run zero times.
- `do body while (cond);` — test after the body; runs at least once.
- `for (init; cond; step) body` — init and step are expressions; all three parts are optional.

```c
#include <stddef.h>

static size_t count_until_zero(const int *a, size_t n)
{
	size_t i = 0;
	while (i < n && a[i] != 0)
		i++;
	return i;
}

static void fill_squares(int *a, size_t n)
{
	for (size_t i = 0; i < n; i++)
		a[i] = (int)(i * i);
}

static int read_positive(int *out)
{
	int value;
	do {
		if (scanf("%d", &value) != 1) return -1;
	} while (value <= 0);
	*out = value;
	return 0;
}
```

`break` exits the nearest loop or switch; `continue` skips to the next iteration. In a `for` loop, `continue` still runs the step expression; in a `while` loop it does not, so a manual increment must happen before `continue`.

## 5. `goto` for one exit path

`goto` is widely considered harmful for general control flow, but it is the idiomatic C tool for a single cleanup path when a function allocates several resources:

```c
#include <stdio.h>
#include <stdlib.h>

static int copy_file(const char *src, const char *dst)
{
	int rc = -1;
	FILE *in = NULL, *out = NULL;
	char *buf = NULL;

	in = fopen(src, "rb");
	if (!in) goto done;
	out = fopen(dst, "wb");
	if (!out) goto done;
	buf = malloc(64 * 1024);
	if (!buf) goto done;

	size_t n;
	while ((n = fread(buf, 1, 64 * 1024, in)) > 0)
		if (fwrite(buf, 1, n, out) != n) goto done;

	rc = 0;
done:
	free(buf);
	if (out) fclose(out);
	if (in) fclose(in);
	return rc;
}
```

Every resource is released in reverse order on every path. The alternative — nested `if` pyramids with duplicated cleanup — is harder to audit. Keep labels at function scope, jump only forward to cleanup, and never jump into a block with a variable-length array.

## 6. Expressions in conditions

Conditions are expressions; assignment is an expression too. `if (x = y)` compiles and assigns. Use a comparison, or make the assignment explicit and parenthesized when it is intentional. Short-circuit evaluation is a control-flow tool:

```c
if (p && p->size > 0 && p->data[0] != '\0') {
	/* safe: each test guards the next dereference */
}
```

Function calls in conditions are fine, but side effects in a condition are easy to miss during review. Prefer computing the value on its own line when it matters.

## 7. A verified example: a tiny token scanner

```c
#include <ctype.h>
#include <stdio.h>

enum token { TOK_WORD, TOK_NUMBER, TOK_PUNCT, TOK_END };

static enum token next_token(const char **pp)
{
	const char *p = *pp;
	while (isspace((unsigned char)*p))
		p++;

	if (*p == '\0') {
		*pp = p;
		return TOK_END;
	}
	if (isalpha((unsigned char)*p)) {
		while (isalnum((unsigned char)*p) || *p == '_')
			p++;
		*pp = p;
		return TOK_WORD;
	}
	if (isdigit((unsigned char)*p)) {
		while (isdigit((unsigned char)*p))
			p++;
		*pp = p;
		return TOK_NUMBER;
	}
	p++;
	*pp = p;
	return TOK_PUNCT;
}

int main(void)
{
	const char *input = "count = items_2 + 42;";
	const char *p = input;

	while (*p != '\0') {
		while (isspace((unsigned char)*p))
			p++;
		if (*p == '\0')
			break;

		const char *start = p;
		enum token t = next_token(&p);
		printf("%.*s [%d]\n", (int)(p - start), start, (int)t);
	}
	return 0;
}
```

The scanner is intentionally small; the loop skeleton shows the important part:

```c
while ((t = next_token(&p)) != TOK_END) {
	/* consume one token; next_token advanced p past it */
}
```

`isspace`, `isalpha` and `isdigit` require an `unsigned char` cast for negative `char` values. The scanner never advances past the terminator, so the outer loop terminates.

## 8. Pitfalls

- Missing `break` in a `switch`; enable `-Wimplicit-fallthrough` and mark intentional fall-through.
- A dangling `else` caused by a missing brace.
- `if (x = 0)` instead of `if (x == 0)`; compile with `-Wall`.
- A `for` loop whose condition uses a signed index that overflows, or an unsigned index compared with a signed bound.
- `continue` in a `while` loop skipping the increment and producing an infinite loop.
- `goto` jumping backwards across initialization or into a block with a VLA.
- Reading input with `scanf` without checking the return value.
- A loop that never changes the condition variable; add an explicit bound or assertion.

## Sources

- Brian W. Kernighan, Dennis M. Ritchie, *The C Programming Language*, 2nd ed., chapter 3 (control flow) and §4.1–4.4 (functions and program structure).
- ISO/IEC 9899:2018 (C17), §6.8 (statements), §6.8.4 (selection statements), §6.8.5 (iteration statements), §6.8.6 (jump statements).
- Verified with GCC 16.2.1, `-std=c17 -Wall -Wextra -Werror`; the complete example's token loop was compiled and run.

## Related

- [[types_and_operators]] — the expressions that conditions and loop steps are built from
- [[functions_and_scope]] — early returns, recursion and the scope of loop variables
- [[pointers_and_arrays]] — pointer-based iteration and one-past-the-end bounds
- [[args_dispatcher]] — table-driven dispatch as an alternative to a large `switch`
