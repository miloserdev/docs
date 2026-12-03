---
aliases:
- C preprocessor
- C macros
- X-macros
- conditional compilation in C
tags:
  - c
  - preprocessor
  - macros
  - build
  - cheatsheet
---

# The C preprocessor: includes, macros and conditional builds
> macros are token substitution before the compiler sees the code; use them for names, tables and configuration, not for functions

## 1. Where the preprocessor sits

The preprocessor runs before parsing and translation. It handles `#include`, macro replacement, conditional inclusion and a few directives. The output is still C source: a macro is replaced textually, with no type checking and no scope.

```c
#define BUFFER_SIZE 4096
#define ARRAY_LEN(a) (sizeof (a) / sizeof (a)[0])

char buf[BUFFER_SIZE];
int values[8];
size_t n = ARRAY_LEN(values);   /* 8, provided values is a real array */
```

`ARRAY_LEN` works only on an array, not on a pointer. Inside a function parameter, an array has already decayed to a pointer, and the macro silently produces the wrong value.

## 2. Includes and include guards

`#include "x.h"` first searches the including file's directory; `#include <x.h>` searches the implementation's include path. Every public header needs a guard against multiple inclusion in one translation unit:

```c
/* counter.h */
#ifndef COUNTER_H
#define COUNTER_H

void counter_bump(void);
unsigned counter_value(void);

#endif
```

`#pragma once` is widely supported and shorter, but it is not part of the C standard. Include guards are portable.

## 3. Object-like and function-like macros

An object-like macro substitutes a token sequence; a function-like macro matches arguments textually.

```c
#define SQUARE_BAD(x)   x * x
#define SQUARE_OK(x)    ((x) * (x))
#define MAX(a, b)       ((a) > (b) ? (a) : (b))
#define SWAP(a, b)      do { \
	typeof(a) _tmp = (a);   \
	(a) = (b);              \
	(b) = _tmp;             \
} while (0)
```

Problems to see immediately:

- `SQUARE_BAD(1 + 2)` expands to `1 + 2 * 1 + 2`, not `9`.
- `MAX(i++, j++)` evaluates one argument twice; the result is unspecified and the side effect may happen twice.
- `SWAP` uses `typeof`, a GNU extension; standard C would need a typed helper or `_Generic`.
- A statement macro should expand to a single statement, hence the `do { ... } while (0)` wrapper.

For typed operations, prefer a `static inline` function. It has real parameters, type checking and predictable evaluation. Use macros for token pasting, stringizing, table generation and conditional compilation, where a function cannot help.

## 4. Stringizing and token pasting

- `#arg` inside a function-like macro turns the argument into a string literal.
- `a ## b` concatenates tokens before replacement.

```c
#define STR_(x) #x
#define STR(x)  STR_(x)      /* expand x first, then stringize */
#define CONCAT_(a, b) a ## b
#define CONCAT(a, b)  CONCAT_(a, b)

#define VERSION_MAJOR 3
#define VERSION_MINOR 14

const char *version = STR(VERSION_MAJOR) "." STR(VERSION_MINOR);  /* "3.14" */
int CONCAT(flag_, 2) = 0;                                          /* int flag_2; */
```

The extra indirection (`STR_`/`CONCAT_`) is required because `#` and `##` suppress expansion of their operands. Token pasting must form a valid preprocessing token; `a ## +` is invalid.

## 5. Conditional compilation

`#if`/`#ifdef`/`#ifndef`/`#elif`/`#else`/`#endif` select source text. Undefined identifiers in `#if` evaluate to `0`; use `defined` to test a macro.

```c
#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 201112L
# define HAVE_C11 1
#else
# define HAVE_C11 0
#endif

#if HAVE_C11
_Static_assert(sizeof(int) >= 4, "int is too narrow");
#endif
```

`#error` stops compilation with a message; `#line` changes the reported line/file; `#pragma` is implementation-defined. Keep configuration in a small number of headers; deeply nested `#ifdef` trees become unmaintainable.

## 6. Predefined macros

The implementation provides `__FILE__`, `__LINE__`, `__DATE__`, `__TIME__`, `__STDC__` and `__STDC_VERSION__`. They are useful for logging and assertions:

```c
#include <stdio.h>

#define LOG(fmt, ...) \
	fprintf(stderr, "%s:%d: " fmt "\n", __FILE__, __LINE__, __VA_ARGS__)

int main(void)
{
	LOG("value=%d", 42);
	return 0;
}
```

`__VA_ARGS__` requires at least one argument for the trailing comma in this form; C23 adds `__VA_OPT__` for optional arguments. `__DATE__`/`__TIME__` make builds non-reproducible; avoid them in artifacts you want to rebuild bit-for-bit.

## 7. The X-macro pattern

An X-macro keeps one list and generates several related declarations from it. It is the standard answer to "keep the enum and the string table in sync".

```c
#include <stdio.h>

#define COLOR_LIST(X) \
	X(RED,   "red")   \
	X(GREEN, "green") \
	X(BLUE,  "blue")

enum color {
#define X(name, text) COLOR_##name,
	COLOR_LIST(X)
#undef X
};

static const char *color_name(enum color c)
{
	switch (c) {
#define X(name, text) case COLOR_##name: return text;
	COLOR_LIST(X)
#undef X
	}
	return "unknown";
}

int main(void)
{
	for (enum color c = COLOR_RED; c <= COLOR_BLUE; c++)
		printf("%d %s\n", (int)c, color_name(c));
	return 0;
}
```

Adding one line to `COLOR_LIST` updates the enum, the string table and the loop bound. `#undef X` after each expansion prevents the helper macro from leaking into later code.

## 8. What not to put in a macro

- A function with side effects; use `static inline`.
- A constant expression where an `enum` or `static const` works.
- A statement without the `do { } while (0)` wrapper.
- A type name hidden behind a macro; debugging becomes harder and `#include` order starts to matter.
- A public API whose implementation is entirely macro-based; error messages point at the expansion, not the call.

## 9. Pitfalls

- Missing parentheses around macro arguments or the whole expansion.
- Evaluating an argument more than once (`MAX(i++, j++)`).
- Forgetting `#undef` for a helper macro used by an X-macro.
- Relying on `#pragma once` where only standard C is guaranteed.
- Assuming `#if UNDEFINED_NAME` is an error; it is `0`.
- Ending a function-like macro with a semicolon inside the definition.
- Defining a macro that collides with a library name or a struct member.
- Using `__DATE__`/`__TIME__` and expecting reproducible builds.

## Sources

- Brian W. Kernighan, Dennis M. Ritchie, *The C Programming Language*, 2nd ed., §4.11 (the C preprocessor) and §A.12 (preprocessing).
- ISO/IEC 9899:2018 (C17), §6.10 (preprocessing directives), §6.10.1 (conditional inclusion), §6.10.3 (macro replacement), §6.10.6 (predefined macro names).
- Verified with GCC 16.2.1, `-std=c17 -Wall -Wextra -Werror`; the X-macro and logging examples were compiled and run.

## Related

- [[functions_and_scope]] — `static inline` as the type-safe alternative to a function-like macro
- [[types_and_operators]] — token types, integer constants and conversions used in macros
- [[structures_and_unions]] — table-driven structs often generated with X-macros
- [[args_dispatcher]] — a C project where macro-generated tables keep dispatch in sync
