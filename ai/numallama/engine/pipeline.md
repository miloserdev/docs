---
aliases:
- numallama forward pass
- numallama prefill
- speculative decoding
tags:
  - inference
  - transformer
  - prefill
  - speculation
  - numallama
  - architecture
---

# Pipeline: decode, prefill and speculative verification
> one token reads every weight; a block of tokens should read them once, not once per token

The engine has three forward paths that share the same weights but schedule work differently: a single-token decode, a block prefill of up to 512 tokens, and a multi-token decode of up to 16 tokens used to verify speculative drafts. All three are driven by the same persistent pool and the same per-node buffers; only the shape of the matrix multiply changes.

The kernels are in [[kernels]], the placement of the buffers in [[memory]], and the barriers and tickets in [[threads]].

## 1. One token: the calling protocol

`forward()` does not compute anything itself. It publishes the request and wakes the pool; thread 0 then runs the same worker function as everybody else:

```c
P.t = transformer;
P.token = token;
P.pos = pos;
P.seq++;
wake_workers();
forward_thread(0);
```

A worker loop picks the path from `P.mode`:

```c
if (P.mode == 4) sample_thread(tid);
else if (P.mode == 3) barrier_bench_thread(tid);
else if (P.mode == 1) forward_batch_thread(tid);
else if (P.mode == 2) forward_multi_thread(tid);
else forward_thread(tid);
```

`P.seq` is the token counter. It keys the work counters (`P.work[node][P.seq & 1]`), so phase `k` of token `n` and phase `k` of token `n+1` use different lines and a late thread of one phase cannot corrupt the next.

## 2. The layer loop

For a dense model, `forward_thread()` runs this sequence for every layer:

| Step | Work | Synchronization |
|---|---|---|
| rmsnorm + quantize | cooperatively, per node, into `NB[node].q/s` | node barrier |
| q, k, v | three ticket ranges (q, k, v) over the node's rows, one barrier after all three | node barrier (global if head locality is off) |
| qk-norm + RoPE | per head, `n_heads + n_kv_heads` tasks | node barrier |
| attention | `(kv group, context chunk, head subset)` items | node barrier |
| merge | per head, online-softmax partials | node barrier; global when merged heads are copied across sockets |
| `wo` | dynamic tickets over `dim` rows | global barrier |
| ffn norm | cooperative, per node | node barrier |
| `w1`/`w3` + SwiGLU | dense: two ranges; MoE: router, then experts | node barrier |
| `w2` | dynamic tickets over `dim` rows | global barrier |

The work counters are one array per node, per token parity, indexed `WORK_PHASES * l + phase` with `WORK_PHASES 7`; the classifier uses index `n_layers`:

```c
#define WORK_PHASES 7 // per layer: q, k, v, wo, w1/w3 (or experts), w2, MoE router (+1 classifier)
```

The cooperative normalization is the reason the phase table starts with a barrier. Each thread computes the sum of squares of its slice, publishes it into its own cache line, and the node sums the slices:

```c
nb->ss[tb->ltid * 16] = ss;
node_barrier(tb);
float tot = 0.0f;
for (int t = 0; t < tb->nthn; t++) tot += nb->ss[t * 16];
const float inv = 1.0f / sqrtf(tot / n + NORM_EPS);
```

No thread recomputes the whole norm and no thread reads the fp32 input of another node: the input is normalized and quantized **once per node**, and every matmul of that node reads the node-local `int8` copy. This is the change that made two sockets faster than one for prefill ([[memory]]).

## 3. Attention: chunks, online softmax, exact merge

Causal attention at position `pos` reads `pos+1` keys and values per head. One thread per head would leave most of the pool idle at short context and make one thread read the whole history at long context. The engine splits the context into chunks:

```c
const int C = (pos + 1) / 64 < 1 ? 1 : ((pos + 1) / 64 < P.C ? (pos + 1) / 64 : P.C);
```

One chunk per 64 positions, capped at `P.C`. `P.C` is chosen at model load so that even the smallest node has enough items to keep its threads busy:

```c
int min_t = P.nth, min_g = p->n_kv_heads;
for (int k = 0; k < NN; k++) {
    ...
    if (NODE_T0[k + 1] - NODE_T0[k] < min_t) min_t = NODE_T0[k + 1] - NODE_T0[k];
    if (g1 - g0 < min_g) min_g = g1 - g0;
}
if (min_g < 1) min_g = 1;
t->C = min_t / min_g > 1 ? min_t / min_g : 1;
```

For two nodes of 96 threads and 8 KV heads split 4/4, `C = 24`: 24 chunks per head, 96 items per node, one per thread.

A work item is `(kv group, chunk, subset of the query heads)`. The `kv_mul` query heads that share a KV head are processed together, so K and V are read once per item, and when there are few KV heads (GQA) the group is additionally split into `HS` subsets:

```c
int HS = 1;
while (HS < kv_mul && (g1 - g0) * C * HS * 2 <= tb->nthn && kv_mul % (HS * 2) == 0) HS *= 2;
```

Each item computes a partial softmax over its chunk: the maximum score `m`, the sum `sum`, and the weighted values `acc`, stored in `P.part` as `head_size + 2` floats per `(head, chunk)`:

```c
pr[0] = m[r];
pr[1] = sum[r];
```

The merge is exact — it is the standard online-softmax combination, not an approximation:

```
M   = max over chunks with sum_c > 0 of m_c
den = Σ_c exp(m_c - M) · sum_c
out = (Σ_c exp(m_c - M) · acc_c) / den
```

```c
float M = -FLT_MAX;
for (int c = 0; c < C; c++) {
    const float* pr = ph + (size_t)c * (head_size + 2);
    if (pr[1] > 0.0f && pr[0] > M) M = pr[0];
}
float den = 0.0f;
...
for (int c = 0; c < C; c++) {
    const float* pr = ph + (size_t)c * (head_size + 2);
    if (pr[1] <= 0.0f) continue;
    float f = expf(pr[0] - M);
    den += f * pr[1];
    for (int i = 0; i < head_size; i++) { xb[i] += f * pr[2 + i]; }
}
float inv = 1.0f / den;
for (int i = 0; i < head_size; i++) { xb[i] *= inv; }
```

The merged heads are quantized into the **second slot** of every node's activation buffer. The first slot may still be read by the other node as its q/k/v input, so writing there would race with it:

```c
int8_t* hq = NB[tb->node].q + P_qmax + (size_t)h * head_size;
float* hsc = NB[tb->node].s + P_qmax / GS + h * head_size / GS;
quantize_vec(hq, hsc, xb, head_size);
if (hl)
  for (int k = 0; k < NN; k++)
    if (k != tb->node) { memcpy(...); memcpy(...); }
```

When head locality holds, a node merges only its own heads and copies them to the other node; otherwise every node merges all heads and the barrier is global. The condition is checked at run time in [[memory]].

## 4. Prefill: a block of tokens

`forward_batch()` processes up to `BATCH_MAX` tokens per step:

```c
#ifndef BATCH_MAX
#define BATCH_MAX 512
#endif
...
for (int done = 0; done < n;) {
    int B = n - done < BATCH_MAX ? n - done : BATCH_MAX;
    if (B == 1) {
        logits = forward(transformer, tokens[done], pos0 + done);
    } else {
        P.mode = 1;
        BT.B = B;
        BT.pos0 = pos0 + done;
        BT.tok = tokens + done;
        wake_workers();
        forward_batch_thread(0);
        ...
    }
    done += B;
}
```

512 is a bandwidth decision: a block re-reads all weights once, so a larger block amortizes the read better; 512 tokens of a 30B MoE need a large gather buffer, and past a few hundred tokens the attention cost of the block itself starts to dominate the gain.

### Static q/k/v range

The projections are not taken as tickets. Each thread gets one contiguous static range of the fused `q | k | v` row space, so its token inputs stay in L1 for its whole range:

```c
const int nq = qhi - qlo, nk = khi - klo, tot = (nq + 2 * nk) / 4;
x0 = 4 * (int)((long)tot * tb->ltid / tb->nthn);
x1 = 4 * (int)((long)tot * (tb->ltid + 1) / tb->nthn);
if (tb->ltid == tb->nthn - 1) x1 = nq + 2 * nk;
```

Dynamic 16-row chunks were tried for the batched matmuls and dropped: every chunk re-reads the inputs of all tokens, and 8B prefill fell from 382 to 301 tok/s. Tiles are the outer loop, rows the inner one, so a thread's weight rows stay in L2 across the tokens of a tile.

### Batched matmul with a fused second matrix

`matmul_batch_node()` is the workhorse for `wo`, `w2`, `w1|w3` and the projections. Work items are `(4-row block, 8-token tile)`, numbered row-block major, and every thread takes an equal contiguous share:

```c
const int NR = (hi - lo) / 4, NT = (B + 7) / 8, ngx = n / GS;
const long tot = (long)NR * NT, l0 = tot * tb->ltid / tb->nthn, l1 = tot * (tb->ltid + 1) / tb->nthn;
```

The comment above the function records why the item is not just a 4-row block: with 4-row granularity alone, some threads got 20 rows of `w2` and the others waited for the slowest at the barrier.

`w1` and `w3` consume the same input rows, so they are computed in one call, one matrix at a time, followed by a callback that applies SwiGLU in place:

```c
matmul_batch_node(BT.hb, hidden_dim, XQ, XS, B, w->w1 + l, dim, hidden_dim,
                  tb, w->w3 + l, BT.hb2, post_swiglu, &gc);
```

The callback runs per piece, so the SwiGLU output is written while it is still in cache.

### Attention in prefill

The item space grows with both the block and the context, so the split is by **cost**, not by item count. A `(token, head)` pair costs `pos0 + b + 1` positions; `att_item_at()` maps a cumulative cost to the first pair that reaches it. Chunks are `Tt / 32`, capped so that every thread of the node gets an item and so that the partial buffer `BT.mpart_n` is not exceeded; a short context additionally splits the tokens of the block (`TS`).

The partials are merged per `(token, head)` by the node, then quantized for `wo` — the same online-softmax math as decode, with `B` tokens instead of one.

### Mixture of experts in prefill

The router logits are computed for all `B` tokens in one batched matmul. One thread then routes every token and builds per-expert lists:

```c
for (int e = 0; e < E; e++) cnt[e + 1] += cnt[e]; // prefix sums: expert e owns slots [cnt[e], cnt[e+1])
```

From here the block is processed **grouped by expert**: `w1`/`w3` of an expert are read once and applied to all its tokens, the weighted SwiGLU is computed, the result is quantized, and `w2` adds into the residual stream. Chunks are 16 rows of the expert, taken from a node-local counter:

```c
const int cpe = (half + 15) / 16; // chunks per expert
for (;;) {
    int tk = atomic_fetch_add_explicit(&BT.moe_ctr[tb->node].v, 1, memory_order_relaxed);
    if (tk >= U * cpe) break;
    int u = tk / cpe, e = BT.moe_ue[u], c = tk % cpe;
    ...
}
```

A chunk's cost is proportional to the expert's token count, which varies by an order of magnitude between experts, so a static split would be badly unbalanced. The dynamic chunks and the parallel gather are what took 30B-A3B prefill from 249 to 328 tok/s; grouping by expert instead of processing token by token is what took it from 69 to 523.

Only the last token's logits are computed during prefill. `forward_all()` instead computes all of them, which is what speculative verification needs.

## 5. Multi-token decode

`forward_all()` runs `n <= SPEC_MAX_TOK` tokens at positions `pos0..` and returns an `(n, vocab)` matrix of logits, row `i` being the distribution after token `i`:

```c
#define SPEC_MAX_TOK 16 // tokens per multi-token decode step (speculative verification)
```

It reuses the prefill machinery — the same `BT` buffers and `matmul_rows_batch` — but with the structure of a decode step: the KV cache is written for all `n` positions, attention splits the context into chunks with online-softmax partials, and every weight row is applied to all `n` tokens while it is in registers/L2. The result is that a verification step costs about one weight read:

| B | 8B Q8, 2 sockets | MoE 30B-A3B |
|---|---|---|
| 2 | 1.03× a single step | 1.2–1.4× |
| 4 | 1.04× | 1.8–1.9× |
| 8 | 1.11× | 2.5–3.3× |
| 16 | 1.37× | — |

For a dense model the extra tokens are almost free — the weights dominate and they are read once. For a MoE each token brings its own experts, so the verification step multiplies the expert work; that is why the draft length adapts (section 6).

`RECURRENT()` models fall back to token-by-token: the recurrent state of a hybrid model can only advance, and a rejected draft would have to be rolled back.

## 6. Speculative decoding is exact

The output distribution is unchanged. `sample_draft()` takes the draft token `d` with its probability in the sampler's truncated distribution, and otherwise samples from the same distribution **with `d` removed**:

```c
float pd = 0.0f; // probability of d in the (truncated, renormalized) distribution
for (int i = 0; i <= last; i++) if (pi[i].index == d) { pd = pi[i].prob / cum; break; }
if (random_f32(&sampler->rng_state) < pd) return d;
// rejected: sample from the distribution without d
float rest = cum - pd * cum;
```

That is the standard speculative-sampling correction: accepting with probability `min(1, p/q)` and sampling the residual `max(p-q, 0)` is algebraically the same as this accept-or-resample-from-`p`-without-`d` form. Greedy sampling (`temperature == 0`) reduces to `argmax`, and the draft is accepted only if it equals the argmax.

Two draft sources:

- **Prompt lookup** (`-k`, default 8): find the most recent earlier occurrence of the last 4, then 3, then 2 tokens and propose what followed it. This is extremely effective for editing, quoting and tool output, where the continuation already appeared in the prompt.
- **Draft model** (`-d`): a small model with the same tokenizer decodes greedily and stops early when unsure:

```c
out[k++] = a;
tok = a;
if (1.0f / z < 0.4f) break; // the draft model is unsure: further tokens would mostly be rejected
```

`z` is the sum of `exp(logit - max)`, so `1/z` is the effective number of plausible tokens.

The verification is one `forward_all()` over `[next, d1..dk]`; row `i` verifies draft `i+1`. On a rejection the sampler's replacement token becomes `pending` for the next iteration, and the KV cache positions after the accepted prefix are simply overwritten.

For MoE the draft length adapts:

```c
if (acc == k) spec_len = spec_len * 2 < SPEC_K ? spec_len * 2 : SPEC_K;
else spec_len = acc + 1 > 2 ? acc + 1 : 2;
if (acc == 0) { spec_cool = spec_cool ? (spec_cool * 2 < 32 ? spec_cool * 2 : 32) : 2; spec_wait = spec_cool; }
else spec_cool = 0;
```

Full acceptance doubles the draft, a partial acceptance shrinks it to what was accepted, and a fully rejected draft pauses lookups for 2, 4, ... 32 tokens. Free-form text therefore loses almost nothing (68 → 67 tok/s) while repetitive work doubles (70 → 144–152 tok/s).

## 7. Sampling and the reply loop

Sampling runs on the pool. `par_argmax` and `par_nucleus` split the vocabulary and merge, which took sampling (temperature + top-p) of a 152k vocabulary from 1.3 ms to 0.09 ms per token — enough to matter when a decode step is a few milliseconds.

The reply loop (`chat_reply`) owns the conversation state: it samples a token, checks the end token, feeds the tokenizer, drafts, verifies, appends accepted tokens and stops on the sink (length limit, stop string, client gone). The CLI and the HTTP server share it; only the sink differs (`src/server.h`).

## 8. What differs per model family

`forward_thread()` dispatches before the dense path:

```c
if (P.t->config.glm) { forward_glm_thread(tid); return; }
if (P.t->config.hybrid) { forward_hybrid_thread(tid); return; }
```

- **Hybrid** (Qwen3.5/3.8): Gated DeltaNet layers keep a fixed recurrent state instead of a KV cache; every `full_interval`-th layer is gated full attention. Prefill runs the matmuls over the block but the recurrence per token. Speculation is off — the state cannot roll back.
- **GLM-5.3-Flash**: its own decode and batch paths in `src/glm.h` and `src/glm_batch.h`, with mHC residual streams, KDA layers, MLA + DSA indexer and a 288-expert MoE. The scheduler concepts (per-node tickets, node barriers, per-node latent cache) are the same.

The model-family details are in [[models]].

## Related

- [[numallama]] — the engine as a whole
- [[models]] — header fields, architecture differences, file layout
- [[kernels]] — the 4-row and 4×8 kernels these paths call
- [[threads]] — barriers, tickets and the pool that runs these phases
- [[memory]] — where activations, KV cache and partials live
- [[benchmarks]] — prefill, speculation and barrier measurements
