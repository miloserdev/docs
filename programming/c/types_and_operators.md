---
aliases:
- C types and conversions
- integer promotions
- C operator precedence
- undefined behaviour in C
tags:
  - c
  - types
  - operators
  - conversions
  - undefined-behavior
  - cheatsheet
---

# C types and operators: the rules that decide what a value means
> a type is a contract about representation and operations; conversions, promotions and undefined behaviour are where that contract is tested

## 1. Why types matter

A C type tells the compiler how many bits a value occupies, which operations are valid, and how the value is converted when it meets another type. Two programs with the same source can behave differently when they assume a type is wider than the standard guarantees, overflow a signed integer, or rely on the signedness of `char`.

The language fixes only minimum ranges. `<limits.h>` and `<stdint.h>` are the portable way to ask what the current implementation actually provides.

```c
#include <inttypes.h>
#include <limits.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
	printf("char %d bits, int %zu bytes, long %zu, long long %zu\n",
	       CHAR_BIT, sizeof(int), sizeof(long), sizeof(long long));
	printf("int32 range: %" PRId32 " .. %" PRId32 "\n",
	       INT32_MIN, INT32_MAX);
	printf("uint32 max: %" PRIu32 "\n", UINT32_MAX);
	return 0;
}
```

`sizeof` returns `size_t`, so print it with `%zu`. The fixed-width types (`int32_t`, `uint64_t`) exist only when the platform has exact-width types; `int_least32_t` and `int_fast32_t` are the portable alternatives.

## 2. Integer types and ranges

The standard integer types are ranked: `char`, `short`, `int`, `long`, `long long`, signed and unsigned. The minimum guarantees are:

- `char` is exactly one byte, and a byte has at least 8 bits (`CHAR_BIT`);
- `short` and `int` hold at least −32767..32767;
- `long` holds at least −2147483647..2147483647;
- `long long` holds at least −9223372036854775807..9223372036854775807.

Nothing stops an implementation from making `int` 64-bit. Code that writes binary file formats or network protocols must use fixed-width types and explicit byte order, not `int`.

Plain `char` is **not** guaranteed to be signed or unsigned; it is implementation-defined. Use `signed char`/`unsigned char` when the distinction matters, and `uint8_t` for raw bytes.

## 3. Signed, unsigned and wrap-around

Unsigned arithmetic is defined modulo 2^N: `UINT32_MAX + 1u` is `0u`. Signed overflow is **undefined behaviour** in C17: the compiler may assume it never happens and optimize accordingly. Do not test for signed overflow after the fact.

```c
#include <stdint.h>

/* Unsigned wrap is defined. */
uint32_t next_seq(uint32_t seq) { return seq + 1u; }

/* Signed overflow would be UB; do the arithmetic in a wider type instead. */
int32_t sat_add_i32(int32_t a, int32_t b)
{
	int64_t sum = (int64_t)a + (int64_t)b;
	if (sum > INT32_MAX) return INT32_MAX;
	if (sum < INT32_MIN) return INT32_MIN;
	return (int32_t)sum;
}
```

Mixing signed and unsigned in a comparison is another common trap. The usual arithmetic conversions turn the signed operand into the unsigned type when the unsigned type has at least the same rank. A negative `int` compared with an unsigned value can therefore look "large".

```c
unsigned u = 1u;
int i = -1;
if (i < u) { /* not taken: i is converted to unsigned, becoming a huge value */ }
```

Compare in a common signed type, or explicitly cast after checking the range.

## 4. Floating point

`float`, `double` and `long double` are binary floating-point types with implementation-defined precision. They cannot represent most decimal fractions exactly: `0.1 + 0.2` is not equal to `0.3` in binary floating point. Compare with a tolerance appropriate to the domain, or compare integers/scaled values when exactness matters.

```c
#include <math.h>
#include <stdbool.h>

bool close_enough(double a, double b, double eps)
{
	return fabs(a - b) <= eps;
}
```

Do not use floating point for money, counters or anything that must be exact; use integers with a documented scale. Also remember that `printf("%f")` expects `double` (float arguments are promoted), while `printf("%Lf")` expects `long double`.

## 5. Conversions and the usual arithmetic conversions

Conversions happen implicitly in assignments, function calls and expressions. The integer promotions first turn types narrower than `int` into `int` (or `unsigned int`) when the value fits; then the usual arithmetic conversions pick a common type for the operands.

A cast is not a licence to ignore ranges:

- converting a wider signed value to a narrower type is implementation-defined when the value does not fit;
- converting an out-of-range floating value to an integer is undefined behaviour;
- converting a pointer to an integer is implementation-defined and may lose information.

Make the intent explicit:

```c
#include <stddef.h>
#include <stdint.h>

/* size_t -> uint32_t is safe only after a bounds check. */
int to_u32(size_t n, uint32_t *out)
{
	if (n > UINT32_MAX) return -1;
	*out = (uint32_t)n;
	return 0;
}
```

## 6. Operators and precedence

Precedence is not a style preference: a misread expression compiles and produces a different value. The most frequent mistakes are:

| Expression | Problem | Fix |
|---|---|---|
| `flags & MASK == MASK` | `==` binds tighter than `&` | `(flags & MASK) == MASK` |
| `a << 1 + b` | `+` binds tighter than `<<` | `(a << 1) + b` |
| `*p++` | increments the pointer, not the value | `(*p)++` for the value |
| `i = i++` | unsequenced modification | split the statements |
| `x = a ? b : c = d` | assignment inside conditional arm | parenthesize |

`&&`, `||` and `?:` short-circuit: the right operand is evaluated only when needed. That is a control-flow tool, not just an optimization.

```c
if (p != NULL && p->length > 0) {
	/* p->length is not evaluated when p is NULL */
}
```

Bitwise `&`, `|`, `^`, `~` and shifts work on the integer representation. Shift counts must be non-negative and less than the width of the promoted left operand; anything else is undefined behaviour. Right-shifting a negative signed value is implementation-defined in C17.

## 7. Bit flags and masks

Flags are usually unsigned integers with one bit per feature. Build the mask in the unsigned type and use `~mask` carefully: after promotion, `~` produces an `int`, which can sign-extend when combined with a wider unsigned type.

```c
#include <stdint.h>

enum {
	FLAG_READ  = 1u << 0,
	FLAG_WRITE = 1u << 1,
	FLAG_EXEC  = 1u << 2,
	FLAG_ALL   = FLAG_READ | FLAG_WRITE | FLAG_EXEC,
};

static inline uint32_t flag_set(uint32_t flags, uint32_t mask)
{
	return flags | mask;
}

static inline uint32_t flag_clear(uint32_t flags, uint32_t mask)
{
	return flags & ~mask;
}

static inline int flag_has(uint32_t flags, uint32_t mask)
{
	return (flags & mask) == mask;
}
```

Prefer an `enum` or `#define` for the masks; magic numbers hide which bits are already used.

## 8. Undefined, unspecified and implementation-defined behaviour

Three categories are worth distinguishing:

- **Undefined behaviour (UB)** — the standard imposes no requirements: signed overflow, out-of-bounds access, use after free, shift count out of range, modifying an object twice without a sequence point.
- **Unspecified behaviour** — the implementation chooses, but need not document which choice: evaluation order of function arguments.
- **Implementation-defined behaviour** — the implementation chooses and must document it: signed right shift, `char` signedness, out-of-range integer conversion.

A program with UB is not "probably fine": the optimizer is allowed to delete or transform the code around it. Compile with `-fsanitize=undefined,address` during development to catch the common cases.

## 9. A verified example: decode a big-endian record

This example combines fixed-width types, byte order, bit flags and a checked narrowing conversion. It is self-contained and compiles with `-std=c17 -Wall -Wextra -Werror`.

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

static uint32_t read_be32(const uint8_t *p)
{
	return ((uint32_t)p[0] << 24) | ((uint32_t)p[1] << 16) |
	       ((uint32_t)p[2] << 8)  |  (uint32_t)p[3];
}

struct record {
	uint32_t id;
	uint16_t flags;
	uint16_t length;
};

static int decode_record(const uint8_t *buf, size_t len, struct record *out)
{
	if (len < 8) return -1;
	out->id     = read_be32(buf);
	out->flags  = (uint16_t)((buf[4] << 8) | buf[5]);
	out->length = (uint16_t)((buf[6] << 8) | buf[7]);
	return 0;
}

int main(void)
{
	const uint8_t buf[8] = { 0x00, 0x00, 0x01, 0x2a, 0x00, 0x03, 0x00, 0x10 };
	struct record r;

	if (decode_record(buf, sizeof buf, &r) != 0) return 1;
	printf("id=%" PRIu32 " flags=0x%04x length=%u\n", r.id, r.flags, r.length);
	return 0;
}
```

The shifts stay in `uint32_t` because the bytes are cast before shifting; shifting a 16-bit `int` by 24 would be undefined. The narrowing to `uint16_t` is explicit because the compiler should not guess the intent.

## 10. Pitfalls

- Assuming `int` is 32 bits. Use `int32_t` for exact width and `sizeof` for the actual size.
- Comparing a signed and an unsigned value without a range check.
- Testing `if (x + y < x)` for signed overflow; the check itself relies on UB.
- Using `char` for bytes and assuming it is unsigned.
- Shifting by the width of the type, or by a negative count.
- Writing `flags & MASK == MASK` and getting a boolean instead of a masked value.
- Comparing floating-point values with `==`.
- Casting `size_t` to `int` without checking the range.

## Sources

- Brian W. Kernighan, Dennis M. Ritchie, *The C Programming Language*, 2nd ed., §2.1–2.12 (types, operators, conversions) and §A.6–A.7 (the standard library types and limits).
- ISO/IEC 9899:2018 (C17), §6.2.5 (types), §6.3 (conversions), §6.5 (expressions), §6.5.6 (additive operators), §6.5.7 (bitwise shifts), §7.20 (integer types and limits).
- Verified with GCC 16.2.1, `-std=c17 -Wall -Wextra -Werror`; the examples were compiled and run.

## Related

- [[pointers_and_arrays]] — object representation, pointer arithmetic and array decay
- [[structures_and_unions]] — layout, padding and type punning rules
- [[args_dispatcher]] — a C CLI that puts these conversions and flags to work
- [[abi]] — why the same types can have different layouts across ABIs
