---
aliases:
- C structures and unions
- struct layout and padding
- flexible array member
- tagged union in C
tags:
  - c
  - structures
  - unions
  - layout
  - abi
  - cheatsheet
---

# Structures and unions: layout, padding and ownership
> a struct groups objects; a union overlays them; the compiler decides the bytes between, and the ABI decides what another program sees

## 1. A struct is a record

A structure groups named members into one object. Members are accessed with `.` on an object and `->` on a pointer. The declaration order is the order a typical ABI lays the members out, but the C standard does not fix the exact offsets: padding may appear between members and after the last member.

```c
struct point {
	int x;
	int y;
};

struct point p = { .x = 3, .y = 4 };
struct point *q = &p;
q->x += 1;
```

Designated initializers (C99) name the members explicitly and leave the rest zero-initialized. This is safer than positional initialization when a struct grows.

## 2. Padding and alignment

Each type has an alignment requirement. A struct member is placed at an offset that satisfies its alignment; the compiler inserts padding. The struct's size is rounded up to its own alignment so arrays of the struct stay aligned.

```c
#include <stddef.h>
#include <stdio.h>

struct mixed {
	char  tag;
	int   value;
	char  flag;
};

int main(void)
{
	printf("sizeof=%zu tag=%zu value=%zu flag=%zu\n",
	       sizeof(struct mixed),
	       offsetof(struct mixed, tag),
	       offsetof(struct mixed, value),
	       offsetof(struct mixed, flag));
	return 0;
}
```

On a typical 64-bit ABI the output is `sizeof=12 tag=0 value=4 flag=8`: three bytes of padding after `tag` and three after `flag`. Reordering members from largest alignment to smallest often reduces the size, but only do it when the ABI and serialized formats allow it.

`offsetof(type, member)` is the portable way to get an offset. Do not compute it by hand.

## 3. Initialization and copying

- `struct s x = {0};` zero-initializes all members.
- `struct s x = { .name = "x", .count = 1 };` initializes named members; the rest are zero.
- Assignment copies the whole struct, including padding (which may be indeterminate).
- Passing a struct by value copies it; large structs are cheaper to pass by pointer.

A struct containing pointers is copied shallowly: both copies point at the same allocation. Document who owns the pointed-to memory.

## 4. Pointers, self-reference and intrusive lists

A struct can contain a pointer to its own type, which is how linked lists and trees are built. The pointer must be to a complete type; a forward declaration is enough inside the struct.

```c
struct node {
	int value;
	struct node *next;
};

static size_t list_length(const struct node *head)
{
	size_t n = 0;
	for (const struct node *p = head; p; p = p->next)
		n++;
	return n;
}
```

The alternative is an **intrusive** list: the link lives inside the payload struct, and `offsetof` recovers the payload from the link. That avoids a separate allocation per element, at the cost of one link per object and a stricter ownership model.

```c
#include <stddef.h>

#define container_of(ptr, type, member) \
	((type *)((char *)(ptr) - offsetof(type, member)))
```

The macro is valid only when `ptr` really points at `member` inside a `type` object.

## 5. Opaque structs and `typedef`

A header can expose an incomplete type and keep the definition private:

```c
/* widget.h */
typedef struct widget widget;
widget *widget_new(void);
void widget_free(widget *w);
```

```c
/* widget.c */
struct widget {
	int fd;
	char name[32];
};
```

Callers can hold pointers but cannot depend on the layout. This is the standard C encapsulation pattern; it also keeps ABI changes local to the implementation.

## 6. Unions: one storage, several views

A union allocates enough space for its largest member; all members start at the same address. The classic safe use is a **tagged union**: a separate tag says which member is active.

```c
#include <stdint.h>

enum sensor_kind {
	SENSOR_TEMPERATURE,
	SENSOR_HUMIDITY,
};

struct reading {
	enum sensor_kind kind;
	union {
		double celsius;
		uint32_t relative_humidity;
	} value;
};
```

Reading a different union member than the one last written is constrained by the standard: the bytes are reinterpreted, and the result may be a trap representation. Portable code uses a tag and reads only the active member, or uses `memcpy` to reinterpret object representations.

```c
#include <string.h>

static uint32_t float_bits(float f)
{
	uint32_t bits;
	memcpy(&bits, &f, sizeof bits);
	return bits;
}
```

`memcpy` through a `char`-like view is the defined way to inspect bytes; type-punning through a union pointer is not portable across ABIs and can break under strict-aliasing optimization.

## 7. Bit-fields

A bit-field declares an integer member with a width in bits:

```c
struct flags {
	unsigned ready : 1;
	unsigned mode  : 3;
	unsigned error : 1;
};
```

The layout — allocation unit, order, padding, whether a bit-field may cross a storage unit — is implementation-defined. Bit-fields are fine for a compiler-private structure; they are a bad choice for file formats, network protocols and hardware registers that another program must parse. Use explicit masks and shifts there.

## 8. Flexible array members

A struct may end with an array of unspecified length:

```c
struct packet {
	uint16_t length;
	uint8_t  payload[];
};
```

The member must be last and the struct must have at least one other named member. `sizeof(struct packet)` excludes the payload; allocate `sizeof(struct packet) + n` and check for overflow.

```c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

struct packet {
	uint16_t length;
	uint8_t  payload[];
};

static struct packet *packet_new(const uint8_t *data, size_t n)
{
	if (n > UINT16_MAX) return NULL;
	if (n > SIZE_MAX - sizeof(struct packet)) return NULL;
	struct packet *p = malloc(sizeof *p + n);
	if (!p) return NULL;
	p->length = (uint16_t)n;
	memcpy(p->payload, data, n);
	return p;
}
```

A flexible array is not a pointer: it has no separate allocation and cannot be reseated. Copying the struct with assignment copies only the fixed part.

## 9. A verified example: tagged readings and a packet

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

enum sensor_kind { SENSOR_TEMPERATURE, SENSOR_HUMIDITY };

struct reading {
	enum sensor_kind kind;
	union {
		double celsius;
		uint32_t relative_humidity;
	} value;
};

struct packet {
	uint16_t length;
	uint8_t payload[];
};

static void print_reading(const struct reading *r)
{
	switch (r->kind) {
	case SENSOR_TEMPERATURE:
		printf("temperature: %.2f C\n", r->value.celsius);
		break;
	case SENSOR_HUMIDITY:
		printf("humidity: %" PRIu32 " %%\n", r->value.relative_humidity);
		break;
	}
}

static struct packet *packet_new(const uint8_t *data, size_t n)
{
	if (n > UINT16_MAX || n > SIZE_MAX - sizeof(struct packet)) return NULL;
	struct packet *p = malloc(sizeof *p + n);
	if (!p) return NULL;
	p->length = (uint16_t)n;
	memcpy(p->payload, data, n);
	return p;
}

int main(void)
{
	struct reading a = { .kind = SENSOR_TEMPERATURE, .value.celsius = 21.5 };
	struct reading b = { .kind = SENSOR_HUMIDITY,
	                     .value.relative_humidity = 45 };

	print_reading(&a);
	print_reading(&b);

	const uint8_t bytes[] = { 0xde, 0xad, 0xbe, 0xef };
	struct packet *p = packet_new(bytes, sizeof bytes);
	if (!p) return 1;
	printf("packet length=%u first=%02x last=%02x\n",
	       p->length, p->payload[0], p->payload[p->length - 1]);
	free(p);
	return 0;
}
```

Compiled and run with `-fsanitize=address,undefined`; the output is:

```text
temperature: 21.50 C
humidity: 45 %
packet length=4 first=de last=ef
```

## 10. Pitfalls

- Assuming a struct has no padding; `sizeof` includes it and `memcmp` on structs can compare indeterminate bytes.
- Writing a struct to a file or socket without a defined byte order and fixed-width types.
- Copying a struct with owning pointers and freeing both copies.
- Reading an inactive union member and assuming the result is the other type.
- Using bit-fields for a wire format or a hardware register.
- Forgetting the extra allocation for a flexible array, or allowing `sizeof + n` to overflow.
- Casting a pointer to a struct to a pointer to its first member without checking the layout; use `offsetof`/`container_of` deliberately.

## Sources

- Brian W. Kernighan, Dennis M. Ritchie, *The C Programming Language*, 2nd ed., §6.1–6.9 (structures, unions, bit-fields, typedef).
- ISO/IEC 9899:2018 (C17), §6.2.8 (alignment), §6.5.2.3 (union member access), §6.7.2.1 (structure and union specifiers), §6.7.9 (initialization), §7.19 (`offsetof`).
- Verified with GCC 16.2.1, `-std=c17 -Wall -Wextra -Werror` and `-fsanitize=address,undefined`; the examples were compiled and run.

## Related

- [[pointers_and_arrays]] — pointer arithmetic and the memory these structs point at
- [[types_and_operators]] — integer widths and conversions used in layouts
- [[abi]] — why struct layout and alignment matter across compilers and architectures
- [[args_dispatcher]] — a table-driven C design built from arrays of structs
