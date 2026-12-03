---
aliases:
- C pointers
- pointer arithmetic
- arrays and pointer decay
- dynamic arrays in C
tags:
  - c
  - pointers
  - arrays
  - memory
  - strings
  - cheatsheet
---

# Pointers and arrays: addresses, decay and ownership
> an array is a contiguous block; a pointer is an address; most C bugs live where the two are confused

## 1. A pointer is a typed address

A pointer stores the address of an object and remembers the object's type. `&x` takes an address, `*p` names the object at that address. A pointer that does not point to a valid object must not be dereferenced; `NULL` is the explicit "no object" value.

```c
int x = 41;
int *p = &x;          /* p points to x */
*p += 1;              /* x is now 42 */
```

The type matters for arithmetic and for the compiler's aliasing assumptions. `int *` and `char *` may hold the same bits but are not interchangeable without a cast (and `char *` has special permission to inspect object bytes).

## 2. Arrays are not pointers

An array object is a contiguous sequence of elements. In most expressions the array **decays** to a pointer to its first element; it does not decay in `sizeof`, `_Alignof`, the address-of operator, or when initializing a reference. This is why `sizeof` inside a function sees a pointer:

```c
#include <stdio.h>

/* GCC warns about this on purpose: the parameter is a pointer, not an array.
   The warning is suppressed so the example still builds with -Werror. */
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wsizeof-array-argument"
static void wrong(int a[10])
{
	printf("%zu\n", sizeof a);   /* pointer size, not 10 * sizeof(int) */
}
#pragma GCC diagnostic pop

int main(void)
{
	int a[10];
	printf("%zu\n", sizeof a);   /* 10 * sizeof(int) */
	wrong(a);
	return 0;
}
```

Pass the length explicitly, or pass a pointer to the whole array: `void f(int (*a)[10])`.

## 3. Indexing is pointer arithmetic

`a[i]` is defined as `*(a + i)`. Pointer arithmetic moves in units of the pointed-to type, and is only defined inside an array object (or one past its end). Subtracting two pointers into the same array yields `ptrdiff_t`; comparing or subtracting pointers into different arrays is not meaningful.

```c
#include <stddef.h>

static ptrdiff_t index_of(const int *base, const int *p)
{
	return p - base;   /* valid only when both point into the same array */
}
```

One-past-the-end is a valid pointer value for comparison and subtraction, but dereferencing it is undefined behaviour. This is the rule that makes `for (p = a; p != a + n; p++)` correct.

## 4. Strings are arrays with a terminator

A C string is a `char` array ending in `'\0'`. The terminator is part of the array and is not counted by `strlen`, but it must fit in the buffer. A string literal has static storage and must not be modified; point at it with `const char *`.

```c
#include <stddef.h>

static size_t str_len(const char *s)
{
	const char *p = s;
	while (*p != '\0')
		p++;
	return (size_t)(p - s);
}

static int str_copy(char *dst, size_t cap, const char *src)
{
	size_t n = str_len(src);
	if (n + 1 > cap) return -1;
	for (size_t i = 0; i <= n; i++)
		dst[i] = src[i];
	return 0;
}
```

`str_copy` checks `n + 1` for the terminator. Off-by-one errors in the terminator are the classic string overflow.

## 5. Dynamic arrays: ownership and growth

`malloc` returns uninitialized storage or `NULL`; `calloc` zeroes; `realloc` may move the block. The pointer returned by `realloc` must replace the old pointer only after a successful call — otherwise the original allocation leaks.

```c
#include <stdint.h>
#include <stdlib.h>

struct i32_vec {
	int *data;
	size_t len;
	size_t cap;
};

static int vec_reserve(struct i32_vec *v, size_t need)
{
	if (need <= v->cap) return 0;
	if (need > SIZE_MAX / sizeof *v->data) return -1;

	size_t cap = v->cap ? v->cap : 8;
	while (cap < need) {
		if (cap > SIZE_MAX / 2) return -1;
		cap *= 2;
	}

	int *p = realloc(v->data, cap * sizeof *p);
	if (!p) return -1;
	v->data = p;
	v->cap = cap;
	return 0;
}

static int vec_push(struct i32_vec *v, int value)
{
	if (vec_reserve(v, v->len + 1) != 0) return -1;
	v->data[v->len++] = value;
	return 0;
}
```

The growth check prevents `cap * sizeof *p` from wrapping `size_t`. The `realloc` result goes into a temporary so a failure leaves `v->data` intact.

## 6. Two-dimensional data

There are three common layouts, and they are not interchangeable:

- **true 2D array** — `int m[R][C]`: one contiguous block, row-major; pass it as `int (*m)[C]`;
- **array of pointers** — `int *rows[R]`: each row is a separate allocation; indexing has an extra load;
- **flattened array** — `int *m` with `m[y * C + x]`: one allocation, explicit stride, easy to resize.

```c
static int matrix_get(const int *m, size_t cols, size_t row, size_t col)
{
	return m[row * cols + col];
}
```

Choose the layout from the access pattern and the ownership model, not from the syntax. A function that takes `int **` cannot accept `int m[R][C]`.

## 7. Function pointers

A function pointer stores the address of a function with a matching signature. A table of function pointers replaces a long `switch` and keeps dispatch data-driven.

```c
#include <stdio.h>

typedef int (*binop)(int, int);

static int add(int a, int b) { return a + b; }
static int sub(int a, int b) { return a - b; }

static const struct {
	const char *name;
	binop fn;
} ops[] = {
	{ "add", add },
	{ "sub", sub },
};

int main(void)
{
	for (size_t i = 0; i < sizeof ops / sizeof ops[0]; i++)
		printf("%s(7, 3) = %d\n", ops[i].name, ops[i].fn(7, 3));
	return 0;
}
```

`sizeof ops / sizeof ops[0]` works because `ops` is a real array in this scope; inside a function parameter it would decay to a pointer.

## 8. `const` and pointers

Read the declaration from the identifier outward:

| Declaration | Meaning |
|---|---|
| `const char *p` | pointer to const char: the characters are read-only |
| `char *const p` | const pointer to char: the pointer cannot move, the characters can change |
| `const char *const p` | both are read-only |

`const` is a promise to the compiler, not a runtime lock. Casting it away and writing through the result is undefined behaviour when the object is actually const.

## 9. A verified example: a growable vector

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

struct i32_vec {
	int *data;
	size_t len;
	size_t cap;
};

static void vec_free(struct i32_vec *v)
{
	free(v->data);
	v->data = NULL;
	v->len = v->cap = 0;
}

static int vec_reserve(struct i32_vec *v, size_t need)
{
	if (need <= v->cap) return 0;
	if (need > SIZE_MAX / sizeof *v->data) return -1;

	size_t cap = v->cap ? v->cap : 4;
	while (cap < need) {
		if (cap > SIZE_MAX / 2) return -1;
		cap *= 2;
	}
	int *p = realloc(v->data, cap * sizeof *p);
	if (!p) return -1;
	v->data = p;
	v->cap = cap;
	return 0;
}

static int vec_push(struct i32_vec *v, int value)
{
	if (vec_reserve(v, v->len + 1) != 0) return -1;
	v->data[v->len++] = value;
	return 0;
}

int main(void)
{
	struct i32_vec v = {0};
	for (int i = 1; i <= 10; i++)
		if (vec_push(&v, i * i) != 0) {
			vec_free(&v);
			return 1;
		}

	long sum = 0;
	for (size_t i = 0; i < v.len; i++)
		sum += v.data[i];
	printf("len=%zu cap=%zu sum=%ld\n", v.len, v.cap, sum);
	vec_free(&v);
	return 0;
}
```

Compiled and run with `-fsanitize=address,undefined`; the output is `len=10 cap=16 sum=385`.

## 10. Pitfalls

- Dereferencing a pointer after `free`, or freeing the same pointer twice.
- `sizeof p` on a pointer where an array size was intended.
- Pointer arithmetic outside the array (including before the start) — undefined behaviour.
- Forgetting the `'\0'` terminator, or writing it past the buffer.
- Overwriting the only pointer with a failed `realloc`.
- Returning a pointer to a local variable.
- Passing `int **` to a function that expects `int (*)[C]`.
- Modifying a string literal through a non-const pointer.
- Assuming pointer and integer sizes match; use `uintptr_t` only when the conversion is genuinely needed.

## Sources

- Brian W. Kernighan, Dennis M. Ritchie, *The C Programming Language*, 2nd ed., §5.1–5.12 (pointers, arrays, address arithmetic, function pointers).
- ISO/IEC 9899:2018 (C17), §6.5.2.1 (array subscripting), §6.5.3.2 (address and indirection), §6.5.6 (additive operators), §6.7.6 (declarators), §7.22 (memory management).
- Verified with GCC 16.2.1, `-std=c17 -Wall -Wextra -Werror` and `-fsanitize=address,undefined`; the examples were compiled and run.

## Related

- [[types_and_operators]] — integer types, conversions and the expressions used here
- [[structures_and_unions]] — objects that pointers usually point to
- [[args_dispatcher]] — table-driven C code in practice
- [[abi]] — pointer sizes and struct layout across ABIs
