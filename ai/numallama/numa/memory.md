---
aliases:
- numallama NUMA placement
- mbind weights
- per-node buffers
tags:
  - numa
  - arm
  - server
  - memory
  - inference
  - numallama
  - cheatsheet
---

# NUMA placement: weights, KV cache and per-node buffers
> every byte is bound to the socket that reads it, before it is first touched

A dual-socket Altra Max is two computers with a coherent link. Local DRAM is fast; the other socket's DRAM costs latency and consumes the inter-socket fabric. Linux places anonymous pages by first touch, but numallama cannot rely on that: the model file is read by one loader thread, and the KV cache is allocated by whichever thread happens to call `malloc()` first. The engine therefore decides placement explicitly with `mbind()` and splits every tensor so that the rows a node computes are the rows it stores.

This note covers memory placement. The threads that consume these buffers are in [[threads]]; the kernel layout that requires row splits in multiples of four is in [[kernels]].

## 1. Binding a range to a node

`bind_range()` binds whole pages inside `[a, a+len)` to one NUMA node. It is called before the pages are touched:

```c
static void bind_range(const void *a, size_t len, int node) {
  uintptr_t s0 = ((uintptr_t)a + 4095) & ~(uintptr_t)4095, e0 = ((uintptr_t)a + len) & ~(uintptr_t)4095;
  if (e0 <= s0) return;
  unsigned long mask[4] = {0};
  mask[node / 64] = 1UL << (node % 64);
  syscall(SYS_mbind, s0, e0 - s0, 2 /* MPOL_BIND */, mask, 256, 0);
}
```

`MPOL_BIND` tells the kernel: allocate the pages of this range only on the node in the mask. The mask is 256 bits wide, so the helper supports up to 256 nodes; the engine itself is compiled with `MAX_NODES 8`. The pointer is rounded inward to page boundaries, so a range never straddles a page that also belongs to a neighbour.

Because the binding happens before the pages exist, the node is decided by the policy, not by the CPU that happens to fault the page in. That is what allows a single loader thread to fill memory for all sockets.

## 2. How the weights get there

`read_checkpoint()` does not `mmap()` the file. It allocates anonymous memory aligned to 2 MiB, asks for huge pages, binds the row ranges, and only then reads the file into it:

```c
if (posix_memalign((void **)data, 2 * 1024 * 1024, *file_size) != 0) { ... }
#if defined(MADV_HUGEPAGE)
  madvise(*data, *file_size, MADV_HUGEPAGE);
#endif
void *weights_ptr = ((char *)*data) + header_size;
memory_map_weights(weights, config, weights_ptr, shared_classifier); // pointers only, nothing touched yet
if (NN > 1) place_weights(weights, config);                           // mbind before the read
fseek(file, 0, SEEK_SET);
fread(*data, 1, *file_size, file);
```

The ordering matters. `memory_map_weights()` only computes pointers; `place_weights()` binds each tensor's row range; `fread()` then faults the pages in under the binding. A file-backed mapping would put the weights in the page cache, where the first-touch policy is decided by the readahead path and the pages are shared with every other process. Anonymous memory also lets the loader request transparent huge pages: one 2 MiB page instead of 512 base pages, fewer TLB misses on a stream that is read linearly.

The weights are read by the main thread, which `main()` pins to the first chosen CPU before `build_transformer()`:

```c
nthreads = choose_cpus(nthreads);
if (P_cpus) pthread_setaffinity_np(pthread_self(), sizeof(one), &one);
build_transformer(&transformer, checkpoint_path, ctx);
```

## 3. Splitting a matrix by output rows

Every dense matrix is split by output rows, always in multiples of four:

```c
static inline void node_rows(int d, int k, int* lo, int* hi) {
  int bl = d / 4;
  *lo = 4 * (int)((long)bl * k / NN);
  *hi = (k == NN - 1) ? d : 4 * (int)((long)bl * (k + 1) / NN);
}
```

The multiple-of-four rule is not cosmetic: the packed layout and every fast kernel operate on blocks of four rows, so a split that cut a block in half would need a different kernel at the boundary. With it, `node_rows()` and the packed layout agree by construction.

For Llama 3.1 8B on two sockets (`dim 4096`, `hidden_dim 14336`, `kv_dim 1024`):

| Matrix | Node 0 rows | Node 1 rows |
|---|---|---|
| `wq`, `wo` (4096 rows) | 0..2047 | 2048..4095 |
| `w1`, `w3` (14336 rows) | 0..7167 | 7168..14335 |
| `wk`, `wv` (1024 rows) | 0..511 | 512..1023 |

Each row range is bound to its node in both the quantized values and the scales:

```c
static void place_tensor(QuantizedTensor *t, int n, int rows, int cols) {
  size_t bpr = t->bits == 4 ? cols / 2 : cols, spr = t->bits == 4 ? cols / 32 : cols / GS;
  for (int i = 0; i < n; i++)
    for (int k = 0; k < NN; k++) {
      int lo, hi;
      node_rows(rows, k, &lo, &hi);
      bind_range(t[i].q + lo * bpr, (hi - lo) * bpr, NODE_ID[k]);
      bind_range(t[i].s + lo * spr, (hi - lo) * spr * sizeof(float), NODE_ID[k]);
    }
}
```

For a MoE model the same idea is applied per expert: each expert block is split by rows like a dense matrix, so the eight experts selected by a token place the same load on every node.

```c
static void place_experts(QuantizedTensor *t, int n, int experts, int rows_per_expert, int cols) {
  ...
  node_rows(rows_per_expert, k, &lo, &hi);
  size_t r0 = (size_t)e * rows_per_expert + lo;
  bind_range(t[i].q + r0 * bpr, (hi - lo) * bpr, NODE_ID[k]);
  ...
}
```

Embeddings and the classifier are also placed by rows, although the classifier is read once per token for the whole vocabulary — it is the one matrix where the split is a bandwidth decision, not a locality one.

## 4. The KV cache lives with the heads that read it

Attention for a KV head runs on the node that owns the head, and the cache is laid out `(layer, kv_head, seq_len, head_size)`, so each head is one contiguous stream. After `malloc_run_state()` allocates the cache, `build_transformer()` binds each node's heads:

```c
for (int l = 0; l < p->n_attn; l++)
  for (int k = 0; k < NN; k++) {
    node_groups(p->n_kv_heads, k, &g0, &g1);
    size_t off = ((size_t)l * p->n_kv_heads + g0) * head_bytes;
    bind_range((char *)t->state.key_cache + off, (g1 - g0) * head_bytes, NODE_ID[k]);
    bind_range((char *)t->state.value_cache + off, (g1 - g0) * head_bytes, NODE_ID[k]);
  }
```

`node_groups()` splits the KV heads proportionally:

```c
static inline void node_groups(int n_kv, int k, int* lo, int* hi) {
  *lo = n_kv * k / NN;
  *hi = n_kv * (k + 1) / NN;
}
```

Causal attention reads the whole history of a head every token. With the head's cache on the same socket, those reads never cross the link. The merge then writes only the heads of that node into the second slot of every node's activation buffer (the first slot may still be read by the other node as its q/k/v input):

```c
int8_t* hq = NB[tb->node].q + P_qmax + (size_t)h * head_size;
float* hsc = NB[tb->node].s + P_qmax / GS + h * head_size / GS;
quantize_vec(hq, hsc, xb, head_size);
if (hl)
  for (int k = 0; k < NN; k++)
    if (k != tb->node) { memcpy(...); memcpy(...); }
```

## 5. Head locality

When the row split falls exactly on KV-group boundaries, a node's q/k/v rows are exactly the query heads of its KV groups. The engine checks this at runtime:

```c
for (int k = 0; k < NN; k++) {
    node_groups(p->n_kv_heads, k, &a, &b);
    node_rows(q_dim, k, &lo, &hi);
    if (lo != a * kv_mul * head_size || hi != b * kv_mul * head_size) hl = 0;
    node_rows(kv_dim, k, &lo, &hi);
    if (lo != a * head_size || hi != b * head_size) hl = 0;
}
```

For Llama 3.1 8B the numbers line up: 8 KV heads, 4 query heads per KV head, so node 0 owns KV heads 0..3, query heads 0..15 (2048 rows), and `node_rows(4096, 0)` is exactly `[0, 2048)`. When `hl` holds, q/k/v, qk-norm and attention synchronize only within the node, and the merge copies four heads to the other socket. When it does not, the engine falls back to a global barrier after q/k/v and merges all heads on every node.

## 6. Per-node scratch, router and counters

The same `bind_range` is applied to every small structure that one node's threads touch often:

| Buffer | Purpose |
|---|---|
| `NB[k].q`, `NB[k].s`, `NB[k].ss` | quantized input vector of the node's matmuls and the per-thread sums of squares |
| `NB[k].sy` | the node's barrier page (`struct NodeSync`), one cache line per thread |
| `NB[k].router` | MoE router logits computed by the node |
| `NB[k].gq`, `NB[k].gs` | MoE multi-token step: quantized `(expert, token)` inputs |
| `P.work[k][par]` | work counters of the node's threads |
| `BN[k].xq`, `BN[k].xs` | prefill: the node's quantized block inputs |
| `BN[k].gxq`, `BN[k].gxs`, `BN[k].gq`, `BN[k].gqs` | prefill MoE gather buffers |

The router weights themselves are replicated: `weights->wg_node[k]` points to a per-node copy of the small `n_experts × dim` matrix, so every node routes on its own without reading the other socket's memory. This turns a global barrier into a node barrier in every MoE layer.

The prefill block inputs are also replicated per node, and that is not a detail:

> every socket normalizes / quantizes the block inputs into its own memory … 2 sockets were slower than 1 because the inputs were streamed across the socket link

A shared `(B, dim)` input block read by 96 threads on each socket would cross the link once per thread. Per-node copies cost one normalization pass per node and keep every read local. The same reasoning applies to the per-node work counters: a remote atomic per row block was measurably slower than a node-local counter, even though the atomic itself is cheap.

## 7. What still crosses the socket

After placement, the traffic between sockets is small and predictable:

- **Quantized activation vectors** — one copy per node of each matmul input (not one per thread).
- **Merged attention heads** — only when head locality holds: four heads per layer, copied once.
- **Barrier flags** — one cache line per node leader per barrier.
- **The final logits** — the classifier is split by rows, so the vocabulary is reduced across nodes once per token.

Everything else — weights, KV cache, scratch, router — is read and written by the node that owns it.

## 8. Checking and controlling placement

The topology the engine autodetects is the one the kernel exposes:

```
numactl -H
lscpu | grep -i numa
cat /sys/devices/system/node/node0/cpulist
```

The engine prints what it chose at start-up:

```
[threads: 192 on 2 NUMA nodes: node0 x96 node1 x96]
```

To force one socket, use `-N 1`; to disable placement entirely, set `RUNQ_PIN=0` (the engine then behaves as a single-node build). A model that is larger than one socket's memory can still be run on two sockets; a model that fits should be compared both ways, because a bad split can be slower than no split.

## Related

- [[numallama]] — the engine as a whole
- [[threads]] — CPU selection, barriers, work distribution
- [[kernels]] — why rows are split in multiples of four
- [[pipeline]] — where the KV cache and activations are used
- [[arm_servers]] — CMN-700, SRAT/SLIT and what NUMA distances mean
- [[benchmarks]] — one-socket vs two-socket measurements
