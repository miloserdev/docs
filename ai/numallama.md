---
aliases:
- numallama engine
- numallama architecture
- NUMA CPU inference engine
tags:
  - inference
  - arm
  - aarch64
  - numa
  - c
  - llm
  - numallama
---

# NUMALLAMA: an inference engine shaped by a two-socket server
> no GPU and no dependencies — every structure in the engine answers one of five hardware costs

**NUMALLAMA** is a C inference engine for large language models on CPU. It runs Llama 3.x, Qwen2.5, Qwen3 / Qwen3-MoE, the hybrid Qwen3.5 / Qwen3.8 dense models and the text model of GLM-5.3-Flash, on Linux, with pthreads and libm as the only runtime. The binary is still called `runq`: the project began as a fork of [jameswdelancey/llama3.c](https://github.com/jameswdelancey/llama3.c), itself derived from Karpathy's [llama2.c](https://github.com/karpathy/llama2.c), and the name of that int8 runtime stayed.

**Source:** [github.com/miloserdev/numallama](https://github.com/miloserdev/numallama)

The engine has its own model format — not GGUF — and its own quantized kernels. That is not NIH for its own sake: the layout of the weights in memory is what makes the matrix kernels fast, and the split of those weights between sockets is what makes the second socket useful.

## 1. The measurement that started it

On a dual-socket Ampere Altra Max (2 × 128 Neoverse N1, 3.0 GHz, 1 TB, ~180 GB/s per socket), llama.cpp with 96 threads on one socket reaches 36 tok/s on Llama 3.2 3B Q8. With both sockets, in the best of its NUMA modes, it falls to 4.6 tok/s. Adding hardware made it eight times slower.

Two independent reasons:

- **The weights are not split.** llama.cpp threads read whichever pages they need; on two sockets a fraction of every weight read crosses the coherent link, and the fabric becomes the bottleneck.
- **The barriers are global and frequent.** Every matrix op ends with a barrier across all threads. Past the number of idle cores, the wait dominates.

NUMALLAMA starts from the opposite assumption: the machine is not one 256-core CPU, it is two 128-core computers with a link. With that assumption the same Llama 3.2 3B Q8 runs at 48 tok/s on one socket and 76 on two.

## 2. The five costs

Every optimization in the repository reduces one of five costs. They are independent, and they multiply.

| Cost | Lever | What the engine does | Note |
|---|---|---|---|
| bytes read from DRAM | 8 or 4 bits per weight | Q8; asymmetric Q4 calibrated by an importance matrix; Q8 exceptions for the sensitive matrices | [[quantization]] |
| instructions per byte | one `sdot` fills four rows | weights repacked into 4-row blocks at load; `sdot` by lane; packed 4×8 activations for prefill | [[kernels]] |
| distance to memory | every byte on the socket that reads it | `mbind` before first touch; row, head and expert splits; per-node buffers | [[memory]] |
| time spent waiting | barriers that do not serialize | persistent pool, flag-tree barriers, guided tickets, barrier-time prefetch, futex | [[threads]] |
| weight reads per token | process tokens in blocks | 512-token prefill, 16-token verification, exact speculative decoding | [[pipeline]] |

Fewer bytes makes the kernel cheaper; fewer instructions make each byte go further; local memory makes each read cheaper; less waiting keeps the cores fed; amortized reads remove the read altogether for the extra tokens. The rest of this page walks the engine in the order data moves through it.

## 3. Shape of the code

The engine is one translation unit. `runq.c` includes four headers at fixed points, so every module sees the same `Config`, `TransformerWeights`, `Transformer` and pool globals; no module has private state and there is no linking step beyond `-lm`.

| File | Lines | Responsibility |
|---|---|---|
| `src/runq.c` | 5716 | tensors, loader, NUMA placement, thread pool, decode / prefill / multi-token paths, sampling, CLI |
| `src/glm.h` | 694 | GLM-5.3-Flash weights, state and one-token path |
| `src/glm_batch.h` | 703 | GLM batched prefill |
| `src/server.h` | 906 | OpenAI-compatible HTTP server, streaming, sessions |
| `src/tools.h` | 506 | JSON parser, `tools.json`, sandboxed tool execution for the CLI chat |

`runq.c` includes them at line 24 (`tools.h`), 1784 (`glm.h`), 2989 (`glm_batch.h`) and 5514 (`server.h`) — the later files use helpers defined above them.

Runtime state has four levels:

- `Transformer` — config, weights, KV cache or recurrent state; one per loaded model.
- `ThreadBuf` — per thread: quantized copy of the input, scratch activations, RoPE values, node and local thread id.
- `NodeBuf` — per NUMA node: quantized activation buffers and scales, cooperative-norm slots, barrier page, work counters, a copy of the MoE router.
- `P` — the pool: mode, token, position, sequence counter, thread table.

Execution is SPMD: there is no scheduler thread and no task queue. `forward()` publishes a token and a position, bumps a generation counter, and every worker — including thread 0 — walks the same layer loop. Parallelism lives inside each phase, as row ranges, attention items or vocabulary rows.

The worker loop dispatches on `P.mode`: single-token decode (`forward_thread`), block prefill (`forward_batch_thread`), multi-token verification (`forward_multi_thread`), sampling (`sample_thread`) or a barrier microbenchmark. The CLI mode (`-m generate|chat|server|imatrix`) decides what drives that loop.

## 4. From file to first token

A model file is a 256-byte version-2 header followed by the tensors. The header starts with the magic `0x616b3432` ("ak42") and the seven ints of the llama2.c format (`dim`, `hidden_dim`, `n_layers`, `n_heads`, `n_kv_heads`, `vocab_size`, `seq_len`), then adds the fields this engine needs: `head_dim`, the MoE shape, the architecture id, RoPE scaling bands, the Q4 mask and format, the hybrid block and the GLM block. Every block after the 7-int prefix is optional: a short read leaves zeros, and zero means "derive it" or "use the default". That is how files written by the original exporter still load.

Loading is a single pass with a strict order:

1. `choose_cpus()` runs **before** the model is read: it samples `/proc/stat` twice 100 ms apart, picks the idle CPUs and fixes the node layout. The loader thread is pinned to the first chosen CPU, so the pages it faults in are local to a node that will compute on them.
2. `read_checkpoint()` allocates anonymous memory aligned to 2 MiB and asks for transparent huge pages. It does **not** `mmap()` the file: page-cache pages are placed by the readahead path and shared with every process, while anonymous pages can be bound before they exist.
3. `memory_map_weights()` computes tensor pointers without touching memory; `place_weights()` binds each tensor's row range with `mbind(MPOL_BIND)`; only then does `fread()` fill the buffer and fault the pages in under the binding.
4. The token embedding table is dequantized to fp32 once; the classifier stays Q8 and may share the embedding. `pack_q8()` then repacks every Q8 matrix in place into the 4-row layout.
5. For a MoE model the router is copied once per node, so routing needs no cross-socket read.
6. The KV cache (fp32, `-c` tokens, default 8192) or the recurrent state is allocated and bound, and the sanity checks run: the group size must divide `dim` and `hidden_dim`, `head_dim` must be a multiple of the group size, the GQA ratio and expert count must fit the compiled limits.

## 5. One token, phase by phase

`forward()` writes `P.token`, `P.pos`, increments `P.seq`, wakes the pool and calls `forward_thread(0)`. `P.seq` keys the per-node work counters, so phase `k` of token `n` and phase `k` of token `n+1` use different cache lines.

For a dense model the layer loop is:

| Step | Work | Synchronization |
|---|---|---|
| rmsnorm + quantize | cooperatively per node, into `NB[node].q/s` | node barrier |
| q, k, v | three ticket ranges over output rows; one barrier after all three | node barrier (global if head locality is off) |
| qk-norm + RoPE | per head, `n_heads + n_kv_heads` tasks | node barrier |
| attention | `(kv head, context chunk, query-head subset)` items | node barrier |
| merge | online-softmax partials, per head | global barrier when merged heads are copied to the other node |
| `wo` | dynamic tickets over `dim` rows | global barrier |
| ffn norm | cooperative per node | node barrier |
| `w1`/`w3` + SwiGLU | dense: two row ranges; MoE: router, then experts | node barrier |
| `w2` | dynamic tickets over `dim` rows | global barrier |

Three structural choices are worth naming.

**Cooperative normalization.** Each thread sums the squares of its slice into its own cache line; after the node barrier the node sums the slices. The input is normalized and quantized once per node, and every matmul of that node reads the node-local int8 copy. This is what made two-socket prefill faster than one ([[memory]]).

**Attention as 3-D items.** One thread per head would idle most of the pool at short context and make one thread read the whole history at long context. The context is split into chunks of 64 positions, capped by a chunk count chosen at load so that the smallest node has one item per thread. The `kv_mul` query heads that share a KV head are processed together, and for GQA the group is additionally split into query-head subsets. Each item produces a partial softmax `(max, sum, acc)`; the merge is the exact online-softmax combination, not an approximation.

**Tickets, not a static split.** Within most phases a thread claims the next block of rows from a per-node counter. The first ticket is static, so the thread that arrives first takes a known range; the rest are handed out by `fetch_add`. Rows are counted in blocks of four, and the last quarter of the range is handed out in single 4-row tickets, because that is where the load skew is. While waiting at a barrier the thread prefetches the first rows of the next phase.

A layer has around a dozen barriers. After the rework the barrier itself costs ~1 µs inside a node and ~1.7 µs across sockets; the remaining waiting is load skew, not barrier latency ([[threads]], [[benchmarks]]).

Sampling runs on the same pool: argmax or top-p over the vocabulary is split by rows, so the per-token cost of sampling a 152k vocabulary fell from 1.3 ms to 0.09 ms.

## 6. Two memory domains

The split is defined by three functions and one rule: never cut a 4-row block.

- **Dense matrices** are split by output rows, in multiples of four: with `bl = ⌊d/4⌋`, node `k` gets rows `[4·⌊bl·k/NN⌋, 4·⌊bl·(k+1)/NN⌋)`, and the last node ends at `d`.
- **The KV cache** is split by KV head: `node_groups(n_kv, k)`. Attention for a head runs on the node that owns it, and the cache layout is `(layer, kv_head, seq_len, head_size)`, so each head is one contiguous stream.
- **MoE experts** are split by rows inside every expert, so the eight experts a token selects place the same load on both nodes.
- **Everything else** — activation buffers, barrier page, work counters, router — is allocated per node and bound before first touch.

For two sockets and a matrix of `d` rows, the picture is:

```
socket 0                                  socket 1
weights: rows [0, d/2)                    weights: rows [d/2, d)
KV:      heads 0 .. nkv/2-1               KV:      heads nkv/2 .. nkv-1
threads: 0 .. nth/2-1                     threads: nth/2 .. nth-1
buffers: xq/xs, barrier page, counters    buffers: xq/xs, barrier page, counters
                 \____ only activations cross at wo / w2 ____/
```

Row boundaries are rounded down to a multiple of four; the last node takes the remainder.

What crosses the link is O(`dim`) per layer, not O(weights). The two matrices whose output every thread consumes — `wo` and `w2` — end in a cross-socket barrier; the merge does too when head locality copies merged heads to the other node. Everything else is node-local.

On the benchmark box this is the difference between 48 and 76 tok/s (3B Q8), 69 and 99 (3B Q4), 21 and 39 (8B Q8), 34 and 59 (8B Q4). On llama.cpp the same second socket makes 3B Q8 eight times slower. The mechanism, the `mbind` code and the per-tensor tables are in [[memory]].

## 7. The kernel the layout is built for

Armv8.2-A has `SDOT`, and numallama uses its **by-element** form: four weight rows and four activation bytes meet in one instruction and land in four separate int32 lanes. The weights are repacked at load so that 16 bytes are `row0 k0..3 | row1 k0..3 | row2 k0..3 | row3 k0..3`; lane 0 of the activation vector then feeds row 0, lane 1 row 1, and so on. Four instructions over a 16-column block advance four rows by 16 columns with no horizontal reduction.

That is why the packing unit, every node split, every expert split and every ticket is a multiple of four. Q8 uses groups of 64 with one fp32 scale per row per group. Q4 is asymmetric with groups of 32 and fp16 scale and minimum; the minimum is folded into the dot product via `Σ(s·u + m)·x = s·Σu·x + m·Σx`, so the kernel still works on int8 lanes.

Prefill turns the GEMV into a GEMM. Reusing a weight vector for 8 tokens needs the activations transposed, and the engine uses the layout of Arm KleidiAI's `qsi8d32p4x4`: 4 rows × 8 tokens per tile. The single-token kernel and the batched kernel share the same packed weights.

There is no SVE, SVE2, `i8mm`, bf16 or SME code. Neoverse N1 has none of them, decode is bandwidth-bound, and a second packing would double the validation surface. The design keeps 128-bit NEON as the only vector width ([[kernels]]).

## 8. Three ways to run the same weights

| Path | Tokens per step | What changes |
|---|---|---|
| decode | 1 | GEMV per weight matrix; attention split into `(kv head, chunk, head subset)` items |
| prefill | up to 512 (`BATCH_MAX`) | GEMM: each 4-row block is applied to an 8-token tile; q/k/v use a static fused range |
| multi-token | up to 16 (`SPEC_MAX_TOK`) | verification of speculative drafts; writes logits for every position |

**Prefill** is where the weight reads are amortized. `matmul_batch_node()` numbers items `(4-row block, 8-token tile)` row-block major and gives every thread an equal contiguous share, so a thread's weight rows stay in L2 across a tile. `w1` and `w3` consume the same input rows and are computed in one call with a SwiGLU callback. The attention of a block is split by cost, not by item count. For a MoE the tokens are grouped by expert: each selected expert is read once per block instead of once per token, which is what took Qwen3-30B-A3B prefill from 69 to 523 tok/s. A block of 512 was chosen over 128 because a larger block amortizes the read better without letting the attention of the block dominate.

**Speculation** is exact: the output distribution is unchanged. Prompt lookup drafts up to `-k` tokens (default 8) by matching the tail of the dialog against earlier n-grams; an optional draft model (`-d`) proposes up to 6 tokens and stops when its own confidence `1/z` falls below 0.4. Every draft token is verified by one multi-token step. The sampler accepts a draft with probability `p_d` and otherwise samples from the residual distribution with `p_d` removed, so the result is distributed exactly as if the model had sampled token by token. For a dense model the verification step costs 1.03–1.37× a single token for 2–16 tokens; a MoE pays per token because each token brings its own experts, so its draft length adapts and cools down after rejections.

Hybrid and GLM models fall back to token-by-token: `RECURRENT(p)` is true for both, and a recurrent state cannot roll back a rejected draft.

The server is a thin layer over the same loop: `POST /v1/chat/completions` with SSE streaming, `tools` / `tool_calls`, `reasoning_content` for Qwen3.5/3.8, and a KV cache kept between requests with the longest common prefix reused. One request at a time — a request already uses every core, so the others wait in the listen queue. The CLI chat adds a sandboxed `ls`/`cat`/`grep`/`find` via `-f config/tools.json`, running without a shell.

## 9. Five architectures, one dispatch

All families share quantization, placement, tickets and barriers; the header's `arch` field selects the forward path, the chat template and the tokenizer.

| `arch` | Family | Attention | FFN | Notes |
|---|---|---|---|---|
| 0 | Llama 3.x | GQA, rotate-half RoPE, llama3 scaling for 3.1/3.2 | SwiGLU | tokenizer built in |
| 1 | Qwen2.5 | GQA with q/k/v bias | SwiGLU | ChatML, `-z`, SmoothQuant on export |
| 2 | Qwen3 / Qwen3-MoE | GQA, `head_dim` independent of `dim/n_heads`, per-head q/k RMSNorm | dense or 128 experts / 8 active | int8 router, ChatML |
| 3 | Qwen3.5 / Qwen3.8 | Gated DeltaNet, every 4th layer gated full attention | SwiGLU | recurrent state ~151 MB, no KV for 48 of 64 layers, no speculation |
| 4 | GLM-5.3-Flash | 34 KDA + 11 MLA, DSA indexer above 2048 tokens | 3 dense + 288 experts / 8 active + shared | mHC 4 streams, text model, ~200 GB file |

The recurrent families are the structural break: Qwen3.5/3.8 keeps a `dk × dv` state per linear head instead of a growing KV cache, which is why its state is constant in context size but read and written every token. GLM goes further — four residual streams, a latent MLA cache replicated per node, and sparse attention over pools of four. The header fields, the per-family forward paths and the state arithmetic are in [[models]].

## 10. What the optimizations were worth

The machine is the dual-socket Altra Max described above. Decode is token generation at short context; prefill is a 512-token prompt. Medians of 2–3 runs; the same numbers cannot be reproduced on other hardware, only the ratios.

| Model | Quant | Decode tok/s | Prefill 512 tok/s |
|---|---|---|---|
| Llama 3.2 3B | Q8 | 76 | 1172 |
| Llama 3.2 3B | Q4 | 99 | 985 |
| Llama 3.1 8B | Q8 | 39 | 680 |
| Llama 3.1 8B | Q4 | 59 | 542 |
| Qwen3-30B-A3B | Q8 | 71 | 523 |
| Qwen3-30B-A3B | Q4 | 91 | 505 |
| Qwen3.8-27B | Q4 | 17.2 | 172 |

Against llama.cpp on one socket: 48 vs 36 tok/s decode and 1125 vs 512 tok/s prefill on 3B Q8; on two sockets llama.cpp collapses to 4.6 tok/s where numallama reaches 76.

Other measurements that separate the levers:

- **Quality.** Q4 with the importance matrix reaches KL 0.013 to full precision on Llama 3.2 3B, below llama.cpp Q4_K_M (0.015); the old symmetric Q4 without calibration was 0.038.
- **Prefill steps.** 3B Q8 492 → 1172 tok/s, 8B Q8 214 → 680, MoE 215 → 523 across the packed layout, the batched kernel, per-node inputs and the 512-token block.
- **Synchronization.** Node barrier 2.0 → 1.1 µs, cross-socket 7.4 → 1.7 µs; MoE decode 55 → 71 tok/s, 8B Q4 51 → 58.
- **Speculation.** Typo fixing with prompt lookup: 70 → 144–152 tok/s; free-form text 68 → 67, i.e. no gain but no regression.
- **Profile.** One socket, 3B Q8: ~0.7 IPC, ~78% backend stalls, one core alone ~8.5 GB/s. Decode is memory-bound, and the per-phase profile is what found the remaining wins.

The full tables, the commit-by-commit log and the changes that were tried and dropped are in [[benchmarks]].

## 11. Building and running

Requirements: Linux, gcc or clang, Python 3 with numpy only for conversion, and RAM for the model plus a few GB.

```bash
make                 # -> ./runq, -Ofast -mcpu=native -pthread
make prof            # -> ./runq_prof, per-phase timing report at exit
make tests           # -> tests/{dump_logits,encode,check_batch,check_multi,check_draft}
```

A ready-made model skips the conversion:

```bash
pip install huggingface_hub
hf download miloserdev/Qwen3-30B-A3B-Instruct-2507-numallama --local-dir models/qwen3-30b
./runq models/qwen3-30b/qwen3-30b-a3b-instruct-2507-q4.bin -z models/qwen3-30b/tokenizer.bin -m chat
```

Converting from safetensors yourself:

```bash
hf download Qwen/Qwen3-30B-A3B-Instruct-2507 --local-dir hf/qwen3-30b
python3 scripts/export_hf_q8.py hf/qwen3-30b qwen3_30b_q80.bin
python3 scripts/export_tokenizer.py hf/qwen3-30b qwen3_tokenizer.bin   # not needed for Llama 3

# optional Q4: collect importance statistics from the Q8 model, then re-export
./runq qwen3_30b_q80.bin -z qwen3_tokenizer.bin -m imatrix -i data/calibration.txt -o qwen3_30b.imx
python3 scripts/export_hf_q8.py hf/qwen3-30b qwen3_30b_q4.bin --q4 --imatrix qwen3_30b.imx
```

The full pipeline — tokenizer export, the importance matrix, Q4 kinds, SmoothQuant, the streaming GLM export and the verification tests — is in [[convert]]. What a published repository contains, from file names to the model card and `hf upload`, is in [[huggingface]].

The server:

```bash
./runq qwen3_30b_q4.bin -z qwen3_tokenizer.bin -m server -P 8080 -c 32768 -t 0.7
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="none")
r = client.chat.completions.create(
    model="any",
    messages=[{"role": "user", "content": "Explain NUMA in two sentences."}],
)
print(r.choices[0].message.content)
```

The knobs that matter for performance:

| Flag | Meaning |
|---|---|
| `-T n` | threads; `0` = auto (idle CPUs minus 4 per node, capped at 96) |
| `-N n` | sockets to use; `0` = all, `1` = one socket |
| `-c n` | context window in tokens (KV cache size), default 8192 |
| `-k n` | prompt-lookup draft length, default 8, `0` disables |
| `-d file` | draft model for speculative decoding in chat |
| `-t`, `-p`, `-s` | temperature, top-p, seed |
| `-r 1` | Qwen3.5/3.8 reasoning (`reasoning_content` in the API) |
| `-H`, `-P`, `-A`, `-W` | server host, port, API key, sessions directory |

`RUNQ_PIN=1` keeps every thread pinned to one CPU; `RUNQ_PIN=0` disables placement entirely and is useful as a control — if the two-socket run is not slower with `0`, the split is not working. `RUNQ_BARBENCH=1` measures the barriers alone.

The commands above are the README's, checked against the Makefile and `error_usage()` in `src/runq.c`.

## 12. Limits

- Linux only; ARM64 with NEON and dotprod is the tuned target. Other CPUs build through portable C fallbacks that are not tuned or regularly tested.
- No GPU and no offloading: the CPU and its memory system are the whole machine.
- One request at a time; no continuous batching or multi-user serving. Additional requests wait in the listen queue.
- Text only. Vision/audio towers and MTP heads are not used.
- Five architectures; a new family needs a header block, an exporter and a forward path. The engine does not interpret a generic graph.
- The file format is numallama's own; it does not work with llama.cpp, Ollama or transformers.
- Hybrid and GLM models cannot speculate, because their recurrent state cannot be rolled back.

## 13. Repository map

```
src/runq.c        5716  core engine: loader, placement, pool, forward paths, sampling, CLI
src/glm.h          694  GLM-5.3-Flash one-token path
src/glm_batch.h    703  GLM batched prefill
src/server.h       906  OpenAI-compatible HTTP server
src/tools.h        506  JSON parser and sandboxed tools for the CLI chat
scripts/                export_hf_q8.py, export_tokenizer.py, calibrate.py,
                        export_glm5next.py, requant_glm5next.py
tests/                  C checks (check_batch, check_multi, check_draft, dump_logits,
                        encode) and Python references (ref_logits.py, ref_qwen35.py,
                        ref_glm5next.py, tok_ref.py, server_test.py)
data/                   calibration.txt, tokenizer.bin
config/tools.json       tool sandbox for -f
legacy/                 the upstream llama2.c / llama3.c files
docs/BENCHMARKS.md      the full measurement log
```

## Related

- [[quantization]] — Q8/Q4 formats, the importance matrix, the exporter
- [[kernels]] — 4-row packing, `sdot` by lane, the 4×8 prefill kernel
- [[memory]] — `mbind`, row/head/expert splits, per-node buffers
- [[threads]] — CPU selection, barriers, tickets, prefetch
- [[pipeline]] — decode, prefill, multi-token and speculation in detail
- [[models]] — the header, the five architectures, state arithmetic
- [[convert]] — safetensors → Q8/Q4, tokenizer, imatrix, SmoothQuant, GLM
- [[huggingface]] — what a Hub repository contains and how it is uploaded
- [[benchmarks]] — full tables and the optimization log
- [[arm_servers]] — CMN-700, SRAT/SLIT and what NUMA distances mean
