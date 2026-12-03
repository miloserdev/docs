---
aliases:
- RTOS memory management
- embedded heap and memory pools
- MPU and MMU in embedded systems
tags:
  - os
  - rtos
  - memory
  - mpu
  - embedded
  - cheatsheet
---

# RTOS memory: static allocation, pools and protection
> embedded systems prefer static or fixed-block memory; when dynamic allocation is unavoidable, bound it, size the stacks, and use the MPU/MMU for isolation

## 1. The constraints

An embedded RTOS usually has:

- a small, fixed RAM budget;
- no swap and often no MMU (Cortex-M has an MPU instead);
- hard latency requirements, so a heap allocation must not take an unbounded time;
- long-running devices, so fragmentation must not grow forever.

The default answer is **static allocation**: all tasks, stacks, queues and buffers are reserved at compile time. Dynamic allocation is added only where the size or lifetime is genuinely unknown.

## 2. Stack sizing

Every task needs a stack large enough for:

- its own call chain and local variables;
- the context saved on a switch;
- the exception frame pushed by the hardware;
- the deepest interrupt nesting on that stack (if the RTOS runs handlers on the task stack).

Stack overflow is silent corruption in many systems. Techniques:

- fill the stack with a known pattern and measure the high-water mark;
- reserve a guard region and check it in the scheduler;
- add an MPU region that makes the guard inaccessible;
- bound recursion and large local arrays by design.

The worst-case stack is a design input, not something to guess after the first crash.

## 3. A fixed-block pool

A fixed-block pool avoids fragmentation and gives bounded allocation time:

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

#define POOL_BLOCKS 8
#define BLOCK_SIZE 64

static uint8_t pool[POOL_BLOCKS][BLOCK_SIZE];
static int used[POOL_BLOCKS];

void *pool_alloc(void)
{
	for (int i = 0; i < POOL_BLOCKS; i++) {
		if (!used[i]) {
			used[i] = 1;
			return pool[i];
		}
	}
	return NULL;
}

void pool_free(void *p)
{
	for (int i = 0; i < POOL_BLOCKS; i++) {
		if (p == pool[i]) {
			used[i] = 0;
			return;
		}
	}
}

int main(void)
{
	void *a = pool_alloc();
	void *b = pool_alloc();
	printf("a=%p b=%p free_block=%p\n", a, b, (void *)0);
	pool_free(a);
	printf("reused=%d\n", pool_alloc() == a);
	return 0;
}
```

Compiled and run with GCC 16.2; the exact addresses vary, the reuse check is stable. An RTOS would protect the `used` array with a short critical section or a scheduler lock.

## 4. Heap and fragmentation

A general `malloc`/`free` heap is convenient but:

- allocation time depends on the free-list search;
- fragmentation can make a large request fail despite enough total free memory;
- a task can leak memory indefinitely;
- concurrent access needs a lock, which may block a high-priority task.

Valvano's book shows a simple fixed-size heap and a classic `malloc`/`free` allocator to explain the mechanics: a free list, block headers, splitting and coalescing. For production firmware, a pool or a static allocator is usually safer.

## 5. Memory-mapped I/O

Peripheral registers are accessed through fixed addresses, not the heap. The compiler must not optimize away or reorder those accesses:

- use `volatile` for MMIO pointers;
- use the vendor's register definitions and accessors;
- insert barriers where the hardware requires ordering;
- never `free()` a pointer to a peripheral.

On Cortex-M the memory map defines code, SRAM, peripherals and device regions; the MPU can mark a region device/non-cacheable or read-only.

## 6. MPU versus MMU

- **MPU** (Cortex-M) — a small number of regions with base, size, access permissions and execute-never. It isolates tasks and protects the kernel, but does not translate addresses or demand-page.
- **MMU** (Cortex-A, and the ARM MMU chapters in Wang's book) — page tables translate virtual to physical addresses and provide per-page permissions, caching and demand paging. It supports separate user address spaces and file mapping.

An MPU region is typically power-of-two sized and aligned; overlapping regions and priority rules matter. An MMU adds TLB maintenance, page-fault handling and a much larger software surface.

## 7. Choosing an allocation strategy

```mermaid
flowchart TD
  need["allocation"] --> boot{"known at boot?"}
  boot -->|yes| static["static allocation"]
  boot -->|no| size{"fixed size?"}
  size -->|yes| pool["fixed-block pool"]
  size -->|no| heap["bounded heap with policy"]
```

| Need | Strategy |
|---|---|
| fixed set of tasks/queues | static allocation |
| many same-size objects | fixed-block pool |
| variable-size, bounded lifetime | pool of size classes |
| large, rare, known at boot | allocate once during init |
| general dynamic allocation | heap with a strict policy and monitoring |

The safest embedded design allocates everything at boot, then runs with no dynamic allocation. If dynamic allocation is required, bound the pools and make failure a handled path, not an assertion in an ISR.

## 8. Pitfalls

- A task stack that is too small for the deepest interrupt nesting.
- Calling `malloc` from an ISR or while holding a lock that the allocator needs.
- Leaking a block in an error path; the pool eventually runs dry.
- Assuming `free` coalesces; a simple allocator may fragment.
- Forgetting `volatile` on MMIO; the compiler removes or reorders accesses.
- MPU region size/alignment errors; the region does not cover what you think.
- Sharing a pool between tasks without a critical section.
- Using an MMU page table without TLB maintenance after a change.
- Treating a failed allocation as impossible; the device must degrade safely.

## Sources

- Jonathan W. Valvano, *Embedded Systems: Real-Time Operating Systems for ARM Cortex-M Microcontrollers*, 4th ed. (2017): chapter 1.3 (Cortex-M stack and modes), chapter 1.7 (heap, fixed-size heap, `malloc`/`free`), chapter 3.3 (task stacks).
- K.C. Wang, *Embedded and Real-Time Operating Systems*, Springer 2017: chapter 6 (ARM MMU, translation), chapter 7 (user-mode processes, two-level paging), chapter 8.6 (EOS memory management).
- The fixed-block pool example was compiled and run with GCC 16.2; the MMU/MPU description is a conceptual summary.

## Related

- [[rtos_tasks]] — the task stacks and TCBs that consume RAM
- [[rtos_scheduling]] — allocation latency versus deadline budgets
- [[memory_management]] — Linux zones, buddy/slab and GFP allocation
- [[mtx_memory]] — segmentation, paging and demand paging in a teaching OS
- [[xv6_page_tables]] — a simple two-level page-table implementation
- [[freertos]] — heap capabilities, stack sizing and leak tracking without an MMU
