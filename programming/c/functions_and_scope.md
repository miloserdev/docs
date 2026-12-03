---
aliases:
- C functions
- call by value
- C scope and linkage
- static and extern in C
tags:
  - c
  - functions
  - scope
  - linkage
  - headers
  - cheatsheet
---

# Functions, scope and linkage: what a name means and who owns it
> C passes arguments by value; `static` and `extern` decide which translation units can see a name; headers declare, exactly one file defines

## 1. Declaration, prototype and definition

A **declaration** tells the compiler the name and type; a **definition** provides the body or storage. A function prototype includes the parameter types, which lets the compiler check calls and apply conversions.

```c
int add(int a, int b);          /* declaration / prototype */
int add(int a, int b) { return a + b; }  /* definition */
```

`int f(void)` means no parameters; `int f()` means an unspecified parameter list in C17 and should not be used for new code. Implicit function declarations were removed in C99: every function must be declared before use, normally through a header.

## 2. Call by value

Every argument is evaluated and copied into the parameter. Assigning to a parameter never changes the caller's object. To let a function modify an object, pass its address:

```c
#include <stdio.h>

static void swap_bad(int a, int b)
{
	int t = a;
	a = b;
	b = t;           /* only the local copies changed */
}

static void swap(int *a, int *b)
{
	int t = *a;
	*a = *b;
	*b = t;
}

int main(void)
{
	int x = 1, y = 2;
	swap_bad(x, y);
	printf("after swap_bad: %d %d\n", x, y);
	swap(&x, &y);
	printf("after swap:     %d %d\n", x, y);
	return 0;
}
```

Arrays are not an exception: an array argument decays to a pointer, so the function receives an address and can modify the elements. The size is lost; pass the length explicitly or pass a pointer to the whole array.

```c
static int sum(const int *a, size_t n)
{
	int total = 0;
	for (size_t i = 0; i < n; i++)
		total += a[i];
	return total;
}
```

`const` on the parameter documents that the function does not write through the pointer; it is part of the interface contract.

## 3. Return values and lifetime

A function returns a value by copy. Returning a pointer to a local object is a bug: the object's lifetime ends when the function returns.

```c
static int *bad(void)
{
	int local = 42;
	return &local;   /* dangling pointer */
}
```

Return a pointer to static storage, to caller-provided storage, or to heap memory with a documented owner. `main` returning 0 is equivalent to a successful `exit(0)`; returning from `main` flushes standard streams, while `_exit` does not.

## 4. Scope, linkage and storage duration

Three properties are independent:

- **Scope** — where the name is visible: block, function prototype, function, file.
- **Linkage** — whether the same name in another translation unit refers to the same object: external, internal or none.
- **Storage duration** — automatic (block), static (whole program), or allocated.

At file scope:

- `static` gives **internal linkage**: the name is private to this translation unit.
- no storage class gives **external linkage**: another file can refer to it with `extern`.
- `extern` in a declaration says "defined elsewhere" and does not allocate storage.

Inside a block, `static` gives the object static storage duration but keeps the name block-scoped: it is initialized once and survives calls.

```c
#include <stdio.h>

static unsigned calls;

static int gcd(int a, int b)
{
	calls++;
	return b == 0 ? a : gcd(b, a % b);
}

int main(void)
{
	printf("%d\n", gcd(84, 30));
	printf("%d\n", gcd(30, 84));
	printf("calls=%u\n", calls);
	return 0;
}
```

`calls` and `gcd` are private to this file. A block-scope `static unsigned n;` inside `gcd` would persist across calls but would not be visible outside the function.

## 5. Headers and the one-definition rule

The usual C module is a header plus an implementation:

```c
/* counter.h */
#ifndef COUNTER_H
#define COUNTER_H

void counter_bump(void);
unsigned counter_value(void);

#endif
```

```c
/* counter.c */
#include "counter.h"

static unsigned value;

void counter_bump(void) { value++; }
unsigned counter_value(void) { return value; }
```

Rules that keep the linker happy:

- a function or object with external linkage has **one definition** across the program;
- a header declares; it does not define non-inline objects;
- include guards (or `#pragma once`) prevent multiple inclusion in one translation unit;
- `static inline` functions in a header are allowed because each translation unit gets its own internal-linkage copy.

```c
/* safe in a header: internal linkage, no duplicate symbol */
static inline int clamp_int(int v, int lo, int hi)
{
	return v < lo ? lo : v > hi ? hi : v;
}
```

Plain `inline` without `static` or `extern` has subtle C99/C17 linkage rules; for portable headers, use `static inline`.

## 6. Recursion

A recursive function calls itself with a smaller input and needs a base case. The call stack depth is bounded by the input and the stack size; deep recursion can overflow the stack, and tail-call optimization is not guaranteed in C.

```c
static unsigned long factorial(unsigned n)
{
	return n < 2 ? 1ul : n * factorial(n - 1);
}
```

Use recursion for naturally recursive structures (trees, parsing) and iteration for linear work with a large or unbounded depth.

## 7. A verified example: functions, static state and function pointers

```c
#include <stddef.h>
#include <stdio.h>

static unsigned calls;

static int gcd(int a, int b)
{
	calls++;
	return b == 0 ? a : gcd(b, a % b);
}

static void swap(int *a, int *b)
{
	int t = *a;
	*a = *b;
	*b = t;
}

static int sum(const int *a, size_t n)
{
	int total = 0;
	for (size_t i = 0; i < n; i++)
		total += a[i];
	return total;
}

static int apply(int (*fn)(int), int value)
{
	return fn(value);
}

static int twice(int x) { return x * 2; }

int main(void)
{
	int a = 7, b = 12;
	swap(&a, &b);

	int values[] = { 3, 1, 4, 1, 5 };
	printf("a=%d b=%d sum=%d\n", a, b, sum(values, 5));
	int g = gcd(84, 30);
	printf("gcd=%d calls=%u\n", g, calls);
	printf("twice=%d\n", apply(twice, 21));
	return 0;
}
```

Compiled and run with `-fsanitize=address,undefined`; the output is:

```text
a=12 b=7 sum=14
gcd=6 calls=4
twice=42
```

The `calls` count is 4 because `gcd(84, 30)` recurses through four calls. The original one-line print `printf("%d %u", gcd(...), calls)` would also demonstrate why argument evaluation order is unspecified: the counter could be read before or after the call.

## 8. Pitfalls

- Calling a function without a prototype; the compiler cannot check the arguments, and C99 removed the implicit declaration.
- Returning a pointer to a local variable.
- Defining a non-inline object in a header and including it from several files; the linker sees duplicate symbols.
- Using plain `inline` in a header without `static`/`extern` and getting an undefined reference.
- Assuming `static` at file scope means "constant" or "immutable"; it means internal linkage.
- Assuming a block-scope `static` is reinitialized on every call.
- Recursing without a base case or with a base case that is not reached for some inputs.
- Relying on the evaluation order of function arguments; it is unspecified.

## Sources

- Brian W. Kernighan, Dennis M. Ritchie, *The C Programming Language*, 2nd ed., §1.7–1.10 (functions, arguments, external variables) and §4.1–4.10 (functions, scope, static, headers, initialization).
- ISO/IEC 9899:2018 (C17), §6.2.2 (linkage), §6.2.4 (storage duration), §6.7.4 (function specifiers), §6.9 (external definitions), §6.9.1 (function definitions).
- Verified with GCC 16.2.1, `-std=c17 -Wall -Wextra -Werror` and `-fsanitize=address,undefined`; the complete example was compiled and run.

## Related

- [[control_flow]] — early returns and the loops these functions drive
- [[pointers_and_arrays]] — arrays decay at the call boundary and pointers carry output values
- [[types_and_operators]] — parameter conversions and return types
- [[args_dispatcher]] — a larger C program organized around function tables
- [[abi]] — calling conventions and symbol visibility across translation units
