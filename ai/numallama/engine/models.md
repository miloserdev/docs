---
aliases:
- numallama model families
- numallama model format
- Qwen3-MoE in numallama
tags:
  - inference
  - transformer
  - moe
  - qwen
  - llama
  - numallama
  - architecture
---

# Models: one engine, five architectures
> the header describes the model; the forward path is chosen at run time, not compiled per family

numallama reads one binary format and dispatches on an `arch` field into five different forward paths. The formats differ in where the KV cache goes, whether the residual stream is a single vector or four, and whether the FFN is dense or a mixture of experts. Everything else — quantization, NUMA placement, tickets, barriers — is shared.

The forward paths are in [[pipeline]], the quantization formats in [[quantization]].

## 1. The header

A model file starts with a 256-byte version-2 header:

```c
// magic number (uint32), has to be 0x616b3432, i.e. "ak42" in ASCII
// version number (uint32), has to be 2
int header_size = 256; // the header size for version 2 in bytes
...
fread(config, 7 * sizeof(int), 1, file);
```

The first seven ints are `dim`, `hidden_dim`, `n_layers`, `n_heads`, `n_kv_heads`, `vocab_size`, `seq_len`. After them come:

| Field | Type | Meaning |
|---|---|---|
| `shared_classifier` | uint8 | the classifier is the embedding table (tied weights) |
| `group_size` | int | quantization group `GS` (64 for every model here) |
| `rope` | 5 fields | `theta`, `factor`, `low`, `high`, `orig` — llama3 rope scaling |
| `ext` | 6 fields | `arch`, `eps`, `qkv_bias`, `special_start`, `bos`, `eos` |
| `q4mask` | int | which matrices are Q4 ([[quantization]]) |
| `ext2[6]` | int | `head_dim`, `n_experts`, `n_active`, `moe_hidden`, `qk_norm`, `norm_topk` |
| `q4_format` | int | 1 = asymmetric groups of 32; 0 = old symmetric format |
| `hyb[8]` | int | `full_interval`, linear `k`/`v` heads, `dk`, `dv`, conv kernel, attn gate, rotary dims |
| `gh[24]` | int | the GLM block (dimensions, masks, scalars) |

The fields after `ext` are optional in the sense that a short read leaves zeros, and a zero `eps` means "defaults". That is how files written by the original `export.py` still load: they contain only the first block and the classifier flag.

Two derived values matter everywhere:

```c
config->head_dim = ext2[0] > 0 ? ext2[0] : config->dim / config->n_heads;
config->q_dim = config->n_heads * config->head_dim;
config->kv_dim = config->n_kv_heads * config->head_dim;
```

For Llama, `head_dim = dim / n_heads` and `q_dim = dim`. For Qwen3, `head_dim` is a field of its own (128 in the 30B-A3B), and `q_dim` can differ from `dim` — which is why every kernel takes `n` (the row width) as an argument rather than assuming `dim`.

### The architecture field

```c
enum { ARCH_LLAMA3 = 0, ARCH_QWEN2 = 1, ARCH_QWEN3 = 2, ARCH_QWEN35 = 3, ARCH_GLM5 = 4 };
```

`arch` selects three things: the chat template (Llama 3 or ChatML), the tokenizer, and the forward path. `RECURRENT(p)` — true for hybrid and GLM — is the other big switch: it marks models whose state can only advance, which disables multi-token verification and out-of-order positions.

## 2. Llama 3.x

The baseline: pre-norm transformer, RMSNorm, SwiGLU FFN, GQA, rotate-half RoPE, tied classifier. Llama 3.1 and 3.2 add the three-band RoPE scaling, enabled by `rope.factor > 0`:

```c
double low_wavelen = ROPE_ORIG_CTX / ROPE_LOW_FREQ;
double high_wavelen = ROPE_ORIG_CTX / ROPE_HIGH_FREQ;
double wavelen = 2.0 * M_PI / freq;
if (wavelen > low_wavelen) {
    freq = freq / ROPE_FACTOR;
} else if (wavelen >= high_wavelen) {
    double smooth = (ROPE_ORIG_CTX / wavelen - ROPE_LOW_FREQ) / (ROPE_HIGH_FREQ - ROPE_LOW_FREQ);
    freq = (1.0 - smooth) * freq / ROPE_FACTOR + smooth * freq;
}
```

High-frequency dimensions keep their frequency, low-frequency ones are divided by the factor, and the band between is interpolated. The tokenizer is built in: no `-z` file is needed for Llama 3.

## 3. Qwen2.5

Adds a bias to the q/k/v projections (`QKV_BIAS`, `bq`/`bk`/`bv`) and uses ChatML plus the Qwen tokenizer (`-z`). The bias is applied inside the q/k/v tickets, on the node that owns the rows:

```c
matmul_rows(s->q, nq, ns, w->wq + l, dim, r0, r1);
if (w->bq) for (int i = r0; i < r1; i++) s->q[i] += w->bq[(size_t)l * q_dim + i];
```

Qwen2.5 activations have channels with much larger magnitudes than the rest; the export can apply SmoothQuant to move that range into the weights ([[quantization]]).

## 4. Qwen3 and Qwen3-MoE

Two changes to attention and one to the FFN:

- **`head_dim` independent of `dim / n_heads`.** Qwen3-30B-A3B has 32 query heads of 128 values with `dim 2048`, so `q_dim = 4096` — twice `dim`, not equal to it.
- **Per-head q/k RMSNorm before RoPE** (`qk_norm`). The norm needs whole heads, so it runs after the q/k/v barrier as a separate task and writes k into the cache:

```c
static inline void head_norm_rope(float* v, const float* w, int hs, const float* rc, const float* rs) {
    float ss = 0.0f;
    for (int i = 0; i < hs; i++) ss += v[i] * v[i];
    float inv = 1.0f / sqrt(ss / hs + NORM_EPS);
    for (int i = 0; i < hs; i++) v[i] = w[i] * (v[i] * inv);
    for (int i = 0; i < hs; i += 2) { ... }
}
```

- **Mixture of experts.** The router is a small `n_experts × dim` matrix, always Q8 ([[quantization]]); routing is softmax, top-k, optional renormalization:

```c
for (int e = 0; e < E; e++) { // insertion into the sorted top-k
    float pr = expf(logits[e] - m) / z;
    int j = k - 1;
    if (pr <= wt[j]) continue;
    while (j > 0 && wt[j - 1] < pr) { wt[j] = wt[j - 1]; sel[j] = sel[j - 1]; j--; }
    wt[j] = pr;
    sel[j] = e;
}
```

The experts are stacked in one tensor: `w1`/`w3` are `(n_experts * moe_hidden, dim)` and `w2` is `(n_experts * dim, moe_hidden)`. `expert_view()` turns expert `e` into a tensor of its own:

```c
static inline QuantizedTensor expert_view(const QuantizedTensor* t, int e, int rows, int cols) {
    size_t bpr = t->bits == 4 ? cols / 2 : cols, spr = t->bits == 4 ? cols / 32 : cols / GS;
    QuantizedTensor v = {t->q + (size_t)e * rows * bpr, t->s + (size_t)e * rows * spr, t->bits};
    return v;
}
```

Because `expert_view()` is just pointer arithmetic on rows, the NUMA split applies per expert: every expert is cut in the middle, node 0 owns its first half and node 1 its second ([[memory]]). A token's eight experts therefore load both sockets evenly.

At decode the router is replicated per node (`wg_node[]`), so routing needs a node barrier instead of a global one. At prefill the 512-token block is **grouped by expert**: each expert's weights are read once and applied to all its tokens, with dynamic 16-row chunks over the used experts ([[pipeline]]).

The reference model is Qwen3-30B-A3B-Instruct-2507: 48 layers, 128 experts of 768, 8 active, ~3.3B active parameters out of 30.5B, 32 GB Q8 / 19.4 GB Q4.

## 5. Qwen3.5 / Qwen3.8: hybrid linear attention

These models alternate two layer types:

- **Gated DeltaNet** — linear attention with a fixed-size recurrent state and no KV cache.
- **Gated full attention** — every `full_interval`-th layer, with partial RoPE and a sigmoid output gate.

The split is a header field, and the layer index decides which path runs:

```c
static inline int hyb_full(const Config* p, int l) { return (l + 1) % p->full_interval == 0; }
static inline int hyb_fidx(const Config* p, int l) { return (l + 1) / p->full_interval - 1; } // full layer index
static inline int hyb_lidx(const Config* p, int l) { return l - (l + 1) / p->full_interval; }  // linear layer index
```

### The gated delta rule

The state of a linear head is a `dk × dv` matrix `S`. One token updates it and produces an output:

```c
for (int c = c0; c < c0 + HYB_ROWS && c < dv; c++) {
    float* row = S + (size_t)(c - c0) * dk;
    float kvm = 0.0f;
    for (int i = 0; i < dk; i++) { row[i] *= decay; kvm += row[i] * kk[i]; }
    const float d = (v[c] - kvm) * beta;
    float o = 0.0f;
    for (int i = 0; i < dk; i++) { row[i] += kk[i] * d; o += row[i] * qq[i]; }
    out[(size_t)h * dv + c] = o;
}
```

Read as three steps: decay the state (`row *= decay`), compute the prediction error against the current value (`d = (v - Sᵀk)·β`), write the correction (`row += k·d`) and read the output (`o = Sᵀq`). `q` and `k` are L2-normalized first:

```c
const float qn = 1.0f / sqrtf(sq + 1e-6f) / sqrtf((float)dk), kn = 1.0f / sqrtf(sk + 1e-6f);
```

The state is stored **transposed** — row `c` of the slice is column `c` of `S`, `dk` contiguous floats — so every update is a contiguous stream. The work item is `(head, 32 rows)` (`HYB_ROWS 32`), which keeps each slice in L2.

### What the state costs

The state is `(n_layers - n_attn) · lin_nv · lin_dv · lin_dk` floats, independent of the context:

```
Qwen3.8-27B: 48 · 48 · 128 · 128 · 4 B = 151 MB
```

That is why the model needs no KV cache for 48 of its 64 layers and why prefill and decode behave differently from a dense model: the state is read and written every token, but it never grows.

The fused input projection `w_in` produces everything one token needs in one matmul: `[q | k | v]` before the short causal conv, then `z` (the output gate), `b` (beta) and `a` (the decay pre-activation). The row count is a header field:

```c
config->conv_dim = 2 * hyb[1] * hyb[3] + hyb[2] * hyb[4];
config->lin_in = config->conv_dim + hyb[2] * hyb[4] + 2 * hyb[2];
```

The conv is depthwise and causal with kernel `conv_k` (4), applied per channel with a rolling state of `K-1` values; the decay becomes `exp(-exp(A_log) · softplus(a + dt_bias))` per channel.

### Batching caveat

The matmuls of a hybrid model run over the whole prefill block, but the conv and the delta rule run **per token** in order — the recurrence is sequential by construction. `RECURRENT()` also disables speculation: a rejected draft would have to roll the state back, and it cannot.

## 6. GLM-5.3-Flash

The fourth architecture is the text model of `Glm5NextForConditionalGeneration`, implemented in `src/glm.h` + `src/glm_batch.h`. It is structurally the most distant from Llama:

| Component | Structure |
|---|---|
| residual | **mHC**: `hc_mult` (4) streams of `dim`; a block collapses them with `pre`, spreads its output with `post`, and mixes the old streams with a doubly stochastic `comb` |
| attention | 34 **KDA** layers (gated delta rule with per-channel decay, short causal convs on q/k/v, gated RMSNorm) + 11 **MLA** layers (every 4th), without RoPE |
| MLA cache | `kv_lora_rank` values per token, absorbed attention; the latent cache is **replicated per NUMA node** |
| sparse attention | **DSA indexer** picks the top-k pools of 4 tokens once the context exceeds top-k; below that it is plain causal attention |
| FFN | 3 dense layers, then MoE: 288 experts, 8 active, sigmoid router with a selection bias, one shared expert, SwiGLU with clamped inputs |

The mHC projection is small but serial, so decode caps its thread count at 32; the indexer scores pools on all threads:

```c
// the mHC projection (24 x hc*D fp32) is split among at most 32 threads: every thread then reduces
```

KDA reuses the hybrid fields of the config (`lin_nk`, `lin_dk`, `conv_k`, ...), which is why `config->n_attn` is recomputed from the attention mask for GLM:

```c
config->lin_nk = config->lin_nv = config->g_H;
config->lin_dk = config->lin_dv = config->g_dh;
config->conv_k = config->g_K;
config->conv_dim = 3 * config->g_H * config->g_dh;
```

`scripts/export_glm5next.py` writes the file and `scripts/requant_glm5next.py` turns chosen Q8 tensor kinds into Q4 without re-exporting from safetensors. The full conversion order, from the safetensors directory to a running model, is in [[convert]].

## 7. What each family needs

| | Llama 3.x | Qwen2.5 | Qwen3 | Qwen3-MoE | Qwen3.5/3.8 | GLM-5.3 |
|---|---|---|---|---|---|---|
| `arch` | 0 | 1 | 2 | 2 | 3 | 4 |
| attention | GQA + RoPE | GQA + RoPE | GQA + qk-norm | GQA + qk-norm | 3:1 Gated DeltaNet + gated full | KDA + MLA/DSA |
| q/k/v bias | no | yes | no | no | no | q/kv bias tensors |
| FFN | SwiGLU | SwiGLU | SwiGLU | 128 experts, 8 active | SwiGLU | 288 experts, 8 active |
| KV cache | fp32, per head | fp32, per head | fp32, per head | fp32, per head | only full layers | MLA latent, per node |
| chat template | Llama 3 | ChatML | ChatML | ChatML | ChatML | GLM |
| tokenizer | built in | `-z` | `-z` | `-z` | `-z` | `-z` |
| speculation | yes | yes | yes | adaptive | **no** (recurrent) | **no** (recurrent) |
| special files | — | — | — | — | `w_in`, `w_out`, `wgate`, conv | `glm.h`, `glm_batch.h` |

## 8. What is not supported

- **Vision and audio towers.** Qwen3.8-VL and GLM multimodal checkpoints would need their encoders; only the text model runs.
- **MTP / next-token prediction heads.** The Qwen3.5/3.8 and GLM MTP heads are not used.
- **GGUF.** The file format is numallama's own; the exporters write it directly from safetensors.
- **Arbitrary architectures.** A new family needs a header block, an export script and a forward path; the engine does not interpret a generic graph.

## Related

- [[numallama]] — the engine as a whole
- [[pipeline]] — decode, prefill, multi-token and speculation paths
- [[quantization]] — Q8/Q4 masks, imatrix, SmoothQuant
- [[memory]] — how the KV cache and the experts are split between sockets
- [[convert]] — the exporters and the order of the conversion steps
- [[huggingface]] — publishing a converted model
- [[benchmarks]] — per-family measurements
