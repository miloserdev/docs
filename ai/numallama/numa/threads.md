---
aliases:
- numallama thread pool
- flag-tree barrier
- CPU selection
tags:
  - numa
  - arm
  - threading
  - synchronization
  - inference
  - numallama
  - cheatsheet
---

# Threads: CPU selection, barriers and work distribution
> one persistent pool per node, flag-tree barriers and tickets — the machine is never allowed to wait on a single cache line

Decode at one token is a sequence of about twelve barriers per layer. Each barrier costs a microsecond, each badly balanced phase costs tens, and a thread that reads remote memory costs both. numallama therefore treats the thread pool as part of the memory design: threads are chosen from idle CPUs on the node that owns their weights, they synchronize through node-local flag trees, and they take work in tickets from a node-local counter instead of being assigned a fixed slice.

The buffers these threads read are described in [[memory]]; the kernels they run are in [[kernels]].

## 1. Who runs where

A `ThreadBuf` is one thread's private state. It is cache-line padded at the front, and it records the thread's node, its index inside the node, and the node's thread count:

```c
typedef struct {
    _Alignas(128) float* xb; // private normalized input / attention output (padded: no false sharing)
    int8_t* q;     // private quantized activations
    float* s;      // scale factors for q
    ...
    int node;      // NUMA node index (0..NN-1) of this thread
    int ltid, nthn; // index within the node, threads of the node
    int ep;        // barrier epoch of this thread
    ...
} ThreadBuf;
```

`init_pool()` fills them from the node boundaries:

```c
int k = 0;
while (k < NN - 1 && i >= NODE_T0[k + 1]) k++;
P.tb[i].node = k;
P.tb[i].ltid = i - NODE_T0[k];
P.tb[i].nthn = NODE_T0[k + 1] - NODE_T0[k];
```

`NODE_T0[]` is a prefix sum of the per-node thread counts, so the pool is one contiguous array of threads partitioned into NN contiguous groups. A thread's `ltid` is its rank inside that group — the barrier tree and the ticket schedule are both built on it.

## 2. Choosing the CPUs

The engine does not assume that the machine is idle, and it does not use `nproc`. `choose_cpus()` measures:

```c
read_cpu_idle(i0, CPU_SETSIZE);
struct timespec ts = {0, 100 * 1000 * 1000};
nanosleep(&ts, NULL);
int n = read_cpu_idle(i1, CPU_SETSIZE);
...
long long period = 1;
for (int c = 0; c < n; c++) if (i1[c] - i0[c] > period) period = i1[c] - i0[c]; // ticks of a fully idle CPU
int idle_cnt[64] = {0};
for (int c = 0; c < n; c++)
    if (CPU_ISSET(c, &allowed) && (i1[c] - i0[c]) * 10 >= period * 9) idle_cnt[node_of[c]]++;
```

Two `/proc/stat` samples 100 ms apart. `period` is the delta of the busiest-idle CPU and serves as the length of the interval in idle ticks; a CPU counts as idle if it spent at least 90% of the interval idle. CPUs are grouped into nodes by reading `/sys/devices/system/node/nodeN/cpulist`.

Nodes are then sorted by their idle CPU count, most idle first, and the first `NN` are used. With `-N` the count is forced; without it, a node is accepted only if it has at least 16 idle CPUs, while the first node is always accepted:

```c
int want = NODES_REQ > 0 ? NODES_REQ : n_nodes;
if (want > MAX_NODES) want = MAX_NODES;
...
for (int k = 0; k < n_nodes && NN < want; k++)
    if (idle_cnt[order[k]] >= (NODES_REQ > 0 ? 1 : 16) || NN == 0) NODE_ID[NN++] = order[k];
```

Thread counts follow the same rule:

```c
if (nth <= 0) {
    threads[k] = idle_cnt[NODE_ID[k]] - 4;
    if (threads[k] > 96) threads[k] = 96;
    if (threads[k] < 1) threads[k] = 1;
} else {
    threads[k] = nth / NN + (k < nth % NN);
}
```

With `-T 0` (the default) each node gets its idle CPUs minus four — the four are left for the OS, the loader and the sampler — capped at 96. The cap is not arbitrary: one socket has 128 cores, and past ~96 streaming threads the memory system is saturated while barrier cost keeps growing. An explicit `-T n` is split evenly between the nodes and overrides the cap.

If the requested thread count exceeds the idle CPUs of a node, the engine warns instead of silently oversubscribing:

```
[warning: only 62 idle CPUs on NUMA node 1 for 96 threads; expect slowdowns]
```

Within a node, CPUs are sorted by idle time, most idle first; ties keep CPU order, so threads land on neighbouring cores and share L2/L3 slices:

```c
for (int i = 1; i < nc; i++) {
    int c = cand[i], j = i - 1;
    while (j >= 0 && (i1[cand[j]] - i0[cand[j]]) < (i1[c] - i0[c])) { cand[j + 1] = cand[j]; j--; }
    cand[j + 1] = c;
}
```

### Hard pin, then soft pin

Each worker is first pinned to exactly one CPU, which migrates it there immediately. Then, unless `RUNQ_PIN=1`, the pin is widened to the whole node:

```c
pthread_setaffinity_np(pthread_self(), sizeof(one), &one);
const char* mode = getenv("RUNQ_PIN");
if (!(mode && !strcmp(mode, "1"))) {
    int k = 0;
    while (k < NN - 1 && tid >= NODE_T0[k + 1]) k++;
    pthread_setaffinity_np(pthread_self(), sizeof(P_node_mask[k]), &P_node_mask[k]); // soft: release the pin within the node
}
```

A hard one-CPU pin is a good starting point but a bad steady state: if one core is preempted by the OS, the whole barrier waits for it, and the scheduler cannot move the work to an idle sibling. The soft pin gives the scheduler freedom inside the node — where memory is local — and removes it across nodes. `RUNQ_PIN=0` disables placement entirely and forces `NN = 1`; `RUNQ_PIN=1` keeps the hard per-CPU pins.

The main thread is pinned the same way before `build_transformer()`, so the model file is read by a thread that is already on the first node.

## 3. Idle workers sleep on a futex

Workers must be cheap when the model is not generating. `wait_for_work()` spins on a generation counter, relaxed, and checks the clock only every 1024 spins. After 2 ms without work it goes to sleep:

```c
#define IDLE_SPIN_NS 2000000LL
...
if ((spins & 1023) == 1023) {
    long long t = now_ns();
    if (t0 == 0) t0 = t;
    else if (t - t0 > IDLE_SPIN_NS) {
        atomic_fetch_add(&P.sleepers, 1); // seq_cst: ordered against the waker's increment of `go`
        if (atomic_load(&P.go) == seen) syscall(SYS_futex, &P.go, FUTEX_WAIT_PRIVATE, seen, NULL, NULL, 0);
        atomic_fetch_sub(&P.sleepers, 1);
        t0 = 0;
    }
}
```

and the waker:

```c
static inline void wake_workers(void) {
    atomic_fetch_add(&P.go, 1); // seq_cst
    if (atomic_load(&P.sleepers) > 0) syscall(SYS_futex, &P.go, FUTEX_WAKE_PRIVATE, INT32_MAX, NULL, NULL, 0);
}
```

The 2 ms window is chosen for interactive chat: consecutive tokens of one reply arrive within about a millisecond, so the pool stays hot during generation; an idle session stops burning a hundred cores after two milliseconds. The `sleepers` counter is the reason the futex syscall is skipped entirely on the fast path.

## 4. Barriers: a flag tree, not a counter

The obvious barrier — every thread does `atomic_fetch_add` on one counter — serializes 96 atomic read-modify-writes on a single cache line. At a microsecond per barrier and twelve barriers per layer, that is the dominant synchronization cost.

numallama uses a tree of flags with no atomic RMW at all:

```c
#define BAR_GROUP 16
struct BarGroup { _Alignas(64) atomic_int c; };
struct NodeSync {
    _Alignas(64) atomic_int rel;     // release epoch the node's threads spin on
    _Alignas(64) int xep;            // cross-node epoch (node leader only)
    struct BarGroup arr[512];        // per-thread arrival epochs (one line each)
    struct BarGroup garr[64];        // per-group arrival epochs
    struct BarGroup grel[64];        // per-group release epochs (set by the group leader)
};
```

Every thread publishes its epoch into **its own** cache line, every group leader polls 15 lines in parallel, and the node leader publishes one release line:

```c
const int lt = tb->ltid, e = ++tb->ep;
if (lt % BAR_GROUP != 0) {
    atomic_store_explicit(&sy->arr[lt].c, e, memory_order_release);
} else {
    const int end = lt + BAR_GROUP < tb->nthn ? lt + BAR_GROUP : tb->nthn;
    for (int j = lt + 1; j < end; j++)
        while (atomic_load_explicit(&sy->arr[j].c, memory_order_acquire) != e) { pf_step(tb); cpu_relax(); }
    if (lt != 0) {
        atomic_store_explicit(&sy->garr[lt / BAR_GROUP].c, e, memory_order_release);
        while (atomic_load_explicit(&sy->rel, memory_order_acquire) != e) { pf_step(tb); cpu_relax(); }
        atomic_store_explicit(&sy->grel[lt / BAR_GROUP].c, e, memory_order_release);
        tb->npf = 0;
        return;
    } else {
        ...
    }
}
while (atomic_load_explicit(&sy->grel[lt / BAR_GROUP].c, memory_order_acquire) != e) { pf_step(tb); cpu_relax(); }
tb->npf = 0;
```

The shape for 96 threads per node:

```
threads 1..15   -> arr[1..15]    \
threads 17..31  -> arr[17..31]    > group leaders poll 15 lines each
...                               /
group leaders   -> garr[1..5]  -> node leader (ltid 0)
node leader     -> rel          -> all group leaders
group leaders   -> grel[g]      -> their 15 members
```

Every line in the tree is written by exactly one thread and read by at most 16; all spinning is on **node-local** memory. The crossing to the other socket happens once per barrier, in the node leader only:

```c
if (global) {
    int xe = ++sy->xep;
    atomic_store_explicit(&P.xflag[tb->node].c, xe, memory_order_release);
    for (int k = 0; k < NN; k++)
        if (k != tb->node)
            while (atomic_load_explicit(&P.xflag[k].c, memory_order_acquire) - xe < 0) { pf_step(tb); cpu_relax(); }
}
```

The comparison is a signed difference, not equality: a node that is ahead should not wait for an exact epoch that the other node has already passed. `xflag[]` is the only cross-socket line a barrier touches.

Locking in the measured effect (`RUNQ_BARBENCH=1`, `make prof` build):

| Barrier | Before | After |
|---|---|---|
| within a node | 2.0 µs | **1.1 µs** |
| across sockets | 7.4 µs | **1.7 µs** |

Decode on 2 sockets went from 55 to 71 tok/s on Qwen3-30B-A3B and from 35 to 39 on Llama 3.1 8B across the whole synchronization rework (details in [[benchmarks]]).

### Node barrier vs global barrier

Two release paths share the same tree:

- `node_barrier(tb)` calls `node_arrive_release(tb, 0)` — the node leader releases its node without touching `xflag`.
- `barrier(tb)` passes `global = NN > 1`.

When head locality holds ([[memory]]), q/k/v, qk-norm and attention use node barriers only; the global barrier remains where data genuinely crosses sockets — after the attention merge, around the dense projections and at the classifier.

`barrier()` is a no-op for a single thread, and `node_barrier()` for a single thread per node.

## 5. Work: tickets, not slices

A fixed slice per thread would make every phase as slow as the slowest thread. On a mesh, memory bandwidth depends on where a core sits, so the slowest thread is not a constant. The engine therefore hands out row blocks from a per-node counter:

```c
static inline int ticket_range(int t, int n, int nthn, int* b0, int* b1) {
    int chunk = (n / (nthn * 4) + 3) & ~3;
    if (chunk < 16) chunk = 16; // shorter row runs stream worse (prefetcher ramp-up per row)
    int nbig = (n - n / 4) / chunk;
    int b, e;
    if (t < nbig) { b = t * chunk; e = b + chunk; }
    else { b = nbig * chunk + (t - nbig) * 4; e = b + 4; }
    if (b >= n) return 0;
    *b0 = b;
    *b1 = e < n ? e : n;
    return 1;
}
```

Three decisions are packed into six lines:

- **About four chunks per thread.** `n / (nthn * 4)` gives every thread roughly four tickets, rounded up to a multiple of four rows; a thread that runs slow simply takes fewer.
- **A minimum of 16 rows.** Shorter runs stream worse: the hardware prefetcher needs a few lines to ramp up, and a 4-row ticket on a cold region reads at a fraction of peak. Under full memory load a thread streams only ~2 GB/s, so a 16-row chunk already takes ~15 µs.
- **The last quarter in 4-row tickets.** Big chunks cover the first three quarters; the tail is fine-grained, so the phase ends with short pieces instead of one thread finishing a long chunk while everybody waits.

The ticket number is `nthn + fetch_add(...)`: tickets 0..nthn-1 are reserved for the static first pass. That is the second decision:

```c
long long key = ((long long)P.seq << 20) | k;
int t;
if (tb->phase != key) { tb->phase = key; t = tb->ltid; }
else t = tb->nthn + atomic_fetch_add_explicit(ctr, 1, memory_order_relaxed);
return ticket_range(t, n, tb->nthn, b0, b1);
```

Each thread's **first** ticket of a phase is its `ltid`, so its rows are known before the phase starts and can be prefetched while the thread is still spinning at the previous barrier (`pf_first`). Only the second and later tickets contend on the counter.

Counters live in the node's memory, one `WorkCounter` (a padded atomic int) per phase per layer, double-buffered by token parity:

```c
struct WorkCounter { _Alignas(64) atomic_int v; }* work[MAX_NODES][2]; // per node, per token parity
```

A remote atomic per row block was measurably slower than a node-local counter, even though one atomic is cheap: at ~12 barriers per layer the atomic is taken hundreds of times per token, and every take would cross the link.

The counter set is reset by `ltid 0` at the start of the token into the buffer of the next parity, so no barrier is needed for the reset.

## 6. Prefetching through the wait

A barrier is dead time for the memory system unless the thread has something to fetch. `pf_first()` queues the rows of the static first ticket, and `pf_step()` — called inside every spin loop — walks the queue four cache lines at a time:

```c
static inline void pf_step(ThreadBuf* tb) {
    if (tb->npf == 0) return;
    int i = tb->npf - 1;
    for (int j = 0; j < 4 && tb->pflen[i] > 0; j++) {
#if defined(__aarch64__)
        __asm__ __volatile__("prfm pldl2keep, [%0]" : : "r"(tb->pf[i]));
#else
        __builtin_prefetch(tb->pf[i], 0, 2);
#endif
        tb->pf[i] += 64;
        tb->pflen[i] -= 64;
    }
    if (tb->pflen[i] <= 0) tb->npf--;
}
```

`pldl2keep` brings the line into L2 and hints that it should be kept, which is exactly the lifetime needed: the rows are consumed right after the barrier. The queue is drained by design when the barrier releases (`tb->npf = 0`), so a prefetch never outlives the phase that requested it.

The next layer's first rows are queued at the previous layer's last barrier:

```c
if (l == 0) pf_first(tb, w->wq, dim, q_dim, 0); // later layers: queued at the previous layer's last barrier
node_norm_quant(tb, xin, w->rms_att_weight + l * dim, dim);
```

The isolated gain is modest — the MoE decode step in the benchmark table goes from 70 to 71 tok/s — but it converts barrier time into memory time that would otherwise happen after the barrier, and it costs nothing on the critical path.

## 7. Measuring

Two switches expose the machinery:

```
RUNQ_BARBENCH=1 ./runq model_q8.bin -z tokenizer.bin -m chat
# [barrier bench] 192 threads: global 1.71 us, node 1.08 us

make prof
./runq model_q8.bin -z tokenizer.bin -m chat
# per-phase, per-node breakdown on exit
```

`RUNQ_BARBENCH` runs 20,000 global and 20,000 node barriers after a 2,000-barrier warm-up and prints microseconds per barrier; it measures the primitives alone, with no model work between them. `make prof` adds `-DPROFILE` and a `PROF(tid, PH_*)` call around every phase — `PH_NORM`, `PH_QKV`, `PH_ATT`, `PH_MERGE`, `PH_WO`, `PH_FNORM`, `PH_W13`, `PH_W2`, `PH_CLS`, `PH_BARRIER`, `PH_NBARRIER`, `PH_IDLE` — accumulated per thread and reported per node.

The profile answers the question that matters: after the rework, ~30% of decode time is still spent waiting, but it is **load skew at ~12 barriers per layer**, not barrier latency. Prefetch and dynamic tickets reduce the skew; a faster barrier does not.

| Knob | Effect |
|---|---|
| `-T n` | fixed thread count, split evenly between nodes; overrides the idle-based choice |
| `-N n` | use exactly n NUMA nodes (weights are split between them) |
| `RUNQ_PIN=0` | no placement at all: one node, no pinning |
| `RUNQ_PIN=1` | keep the hard one-CPU pin instead of the soft node mask |
| `RUNQ_BARBENCH=1` | measure the barriers and exit the measurement path |
| `make prof` | compile in per-phase, per-node profiling |

## Related

- [[numallama]] — the engine as a whole
- [[memory]] — how weights, KV cache and per-node buffers are placed
- [[kernels]] — the 4-row blocks that tickets are counted in
- [[pipeline]] — the phases these barriers separate
- [[arm_servers]] — the mesh and NUMA distances that make CPU choice matter
- [[benchmarks]] — before/after numbers for the synchronization rework
