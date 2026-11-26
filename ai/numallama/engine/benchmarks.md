---
aliases:
- numallama benchmarks
- numallama performance
- numallama optimization log
tags:
  - benchmarks
  - performance
  - arm
  - numa
  - inference
  - numallama
---

# Benchmarks: what the optimizations were worth
> every number here is a measurement on one machine, not a guarantee

The engine was tuned against one dual-socket ARM server and compared with llama.cpp on the same box. This note collects the tables, the commit-by-commit log behind them, and the things that were tried and dropped. The mechanisms are explained in [[kernels]], [[threads]], [[memory]] and [[pipeline]].

## 1. The machine

| Component | Configuration |
|---|---|
| CPU | 2 × Ampere Altra Max M128-30 (2 × 128 Neoverse N1 cores, 3.0 GHz) |
| NUMA | 2 nodes, one per socket |
| Memory | 8 channels DDR4-3200 per socket, ~180 GB/s per socket measured, ~360 GB/s both, 1 TB |
| OS | Linux, idle apart from the benchmark |

Decode is token generation at short context (`tg`); prefill is a 512-token prompt (`pp512`); both in tokens per second. Values are medians of 2–3 runs.

These numbers cannot be reproduced on different hardware — the point of the tables is the *ratio* between steps, and the absolute rate is what one specific machine reached.

## 2. numallama vs llama.cpp

llama.cpp from master (2026-11-17) with `GGML_NATIVE=ON` (`neoverse-n1+dotprod`), OpenMP. One socket: `numactl -N0 -m0`, 96 threads. Two sockets: best of `--numa distribute` and `numactl --interleave=all` over 96/112/128/192 threads, page cache dropped before each run.

| Model | llama.cpp 1 socket | numallama 1 socket | numallama 2 sockets | llama.cpp best 2 sockets |
|---|---|---|---|---|
| Llama 3.2 3B Q8 | 36 / 512 | 48 / 1125 | **76** / **1172** | 4.6 / 249 |
| Llama 3.2 3B Q4 (llama.cpp Q4_0) | 64 / 803 | 69 / **865** | **99** / **985** | 21 / 394 |
| Llama 3.2 3B Q4_K_M (llama.cpp) | 64 / 568 | — | — | — |
| Llama 3.1 8B Q8 | 19 / 274 | 21 / 437 | **39** / **680** | 3.6 / 140 |
| Llama 3.1 8B Q4 (llama.cpp Q4_K_M) | 29 / 246 | 34 / **397** | **59** / **542** | 0.8 / 132 |

(decode / prefill 512 tokens)

Two observations from the same table:

- **One socket is already competitive**, and on prefill it is up to 2.2× ahead of llama.cpp at the same thread count — the packed 4-row layout and the batched kernel ([[kernels]]).
- **Two sockets are where the design pays off.** llama.cpp collapses to 4.6 tok/s on 3B Q8 when the second socket is added; numallama goes from 48 to 76. The cause is in [[memory]]: llama.cpp does not split the weights by node, so every thread eventually reads remote memory, and its per-op barriers serialize as soon as the thread count exceeds the idle cores.

Quality (Llama 3.2 3B), mean KL divergence to full precision on the same four 512-token chunks, second half of each chunk scored, as `llama-perplexity --kl-divergence`:

| Weights | Mean KL | Top-1 agreement |
|---|---|---|
| llama.cpp Q8_0 | 0.0004 | 99.5% |
| numallama Q8 | 0.0006 | 99.0% |
| **numallama Q4** (asymmetric g32, imatrix, `wv` Q8; 2.22 GB) | **0.013** | **96.1%** |
| llama.cpp Q4_K_M | 0.015 | 95.8% |
| llama.cpp Q4_0 | 0.025 | 94.6% |
| numallama old Q4 (symmetric g32, no imatrix) | 0.038 | 92.8% |

Where the 4-bit error went (fp32 forward with fake-quantized weights, two chunks):

| Change | KL |
|---|---|
| asymmetric g32 alone | 0.031 |
| + importance matrix | 0.014 |
| + `wv` in Q8 | 0.012 |
| + `w2` in Q8 in one third of the layers | 0.010 (~5.4 bit/weight) |
| + all `w2` in Q8 | 0.008 (~5.9 bit/weight) |

The format and the calibration are in [[quantization]].

## 3. Mixture of experts: Qwen3-30B-A3B

128 experts × 768, 8 active per token (~3.3B active of 30.5B), 48 layers, abliterated instruct model.

| | 1 socket | 2 sockets |
|---|---|---|
| Q8 (32 GB): decode | 47 | **71** |
| Q8: prefill 512 (batched, grouped by expert) | — | 523 (token by token: 69) |
| **Q4** (19.4 GB, imatrix): decode | **67** | **91** |
| Q4: prefill 512 | — | 505 |

Q4 vs Q8 on the same 43 tokens: top-1 agreement 93%, KL 0.018. Logits vs an fp32 numpy reference: top-1 97.7%, mean KL 0.0075.

The MoE is the case where batching matters most: token-by-token prefill reads every selected expert once per token (69 tok/s), grouping the block by expert reads each expert once per block (523).

## 4. Hybrid: Qwen3.8-27B

64 layers: 48 Gated DeltaNet (16 k / 48 v heads × 128, conv 4) + 16 gated full attention (24 / 4 heads × 256, RoPE on 64 dims), hidden 17408, vocab 248k. Recurrent state ~150 MB, independent of context ([[models]]).

| | Q8 (28.6 GB) | Q4 (18.0 GB, imatrix) |
|---|---|---|
| decode, 1 socket | — | 10 |
| decode, 2 sockets | 11.4 | **17.2** |
| prefill 512, 2 sockets | 195 | 172 |

Q8 vs an fp32 numpy reference (`tests/ref_qwen35.py`, 26 tokens): top-1 100%, KL 0.0005; batched prefill last token KL 0.0012. Q4 vs Q8: top-1 96%, KL 0.006.

A dense 27B reads all weights per token, hence ~5× slower than the 30B-A3B MoE, but it answers better. Speculation is off: the recurrent state cannot drop rejected drafts.

## 5. Synchronization rework

Decode, 2 sockets, tok/s:

| Step | Qwen3-30B-A3B | 3B Q8 | 8B Q8 | 8B Q4 |
|---|---|---|---|---|
| before | 55 | 67 | 35 | 51 |
| node-local barriers, head locality, per-node router, guided schedule, parallel sampling | 69 | 76 | 39 | 56 |
| flag-tree barriers + barrier-time prefetch | **71** | 76 | 39 | **58** |

Barrier latency (`RUNQ_BARBENCH=1`): within a node 2.0 → 1.1 µs; across sockets 7.4 → 1.7 µs. Sampling (temperature + top-p over 152k tokens) moved onto the pool: 1.3 ms → 0.09 ms per token.

The remaining waiting is ~30% of decode, and it is load skew at ~12 barriers per layer, not barrier latency. The barrier is already ~1 µs; the imbalance is what costs.

## 6. Prefill rework

512 tokens, 2 sockets, tok/s. The staged breakdown from the project's benchmark log:

| Step | 3B Q8 | 8B Q8 | Qwen3-30B-A3B |
|---|---|---|---|
| before | 492 | 214 | 215 |
| packed Q8 layout + `sdot`-by-lane 4×8 kernel | 611 | 382 | 249 |
| MoE: dynamic expert chunks, parallel gather | | | 328 |
| q + k + v as one balanced static range | 729 | 425 | 333 |
| per-node quantized block inputs | **1172** | **680** | **523** |

The commit-level numbers behind the last two rows:

- `9e3f064` (packed layout, per-node inputs, static q/k/v, dynamic expert chunks): 3B Q8 492 → 1172, 8B Q8 214 → 680, MoE 215 → 523 — logits identical.
- `cde8c81` (packed-activation kernels, balanced batched matmuls, cost-split attention): 3B Q8 1120 → 1208, 3B Q4 970 → 1078, 8B Q8 619 → 678, 8B Q4 533 → 617.
- `95acbae` (blocks of 512 instead of 128): 8B `w2` 134 → 113 ms, barrier waits 168 → 97 ms, prefill ~700 → ~800. At 1024-token prompts: 3B Q8 1198 → 1261, MoE Q4 565 → 597, 27B Q4 160 → 177.

## 7. Speculative decoding

Qwen3-30B-A3B, 2 sockets, greedy, prompt lookup (`-k 8`):

| Task | plain | speculative | drafts accepted |
|---|---|---|---|
| fix typos in a Russian paragraph | 70 | **144–152** | 104/117 |
| print a file read with `cat` (context 1.6k) | 48–51 | **100** | 454/581 |
| free-form story | 68 | 67 | 15/75 |

Llama 3.1 8B Q8, 2 sockets, greedy:

| Task | plain | prompt lookup (`-k 8`) | + draft Llama 3.2 1B (`-d`) |
|---|---|---|---|
| fix typos in a paragraph | 32.9 | **69.1** | — |
| summarize a tool output (Qwen2.5 7B) | 30.8 | **54.1** | — |
| free-form story | 31.1 | 31.9 | **46.5** |

Cost of one multi-token step relative to a single-token step:

| B | 8B Q8 | MoE 30B-A3B |
|---|---|---|
| 2 | 1.03× | 1.2–1.4× |
| 4 | 1.04× | 1.8–1.9× |
| 8 | 1.11× | 2.5–3.3× |
| 16 | 1.37× | — |

For a dense model the verification step is almost free; a MoE pays per token because each token brings its own experts. That is why the MoE draft length adapts and why free text does not regress despite rejected drafts ([[pipeline]]).

## 8. Profile

Llama 3.2 3B Q8, one socket, 96 threads, `make prof`:

- decode is memory-bound: ~155–180 GB/s of weights per socket;
- IPC ~0.7, ~78% of cycles are backend stalls;
- one core alone reaches ~8.5 GB/s (368 ms/token, 99.5% in matmul).

The per-phase, per-node breakdown is the tool that found the wins: `w2` was half bound by weight reads (splitting its threads by token made it 134 → 205 ms, which is why blocks grew to 512), and the barrier waits were a separate phase from the matmuls.

## 9. Tried and dropped

| Change | Result |
|---|---|
| smaller work chunks, byte-capped chunks | shorter row runs stream worse; the prefetcher never reaches full rate |
| finer attention chunks (16 positions) | more partials and merges, no gain |
| dynamic 16-row chunks for the batched matmuls | every chunk re-reads all token inputs: 8B prefill 382 → 301 |
| Megatron-style column split of `wo`/`w2` | two cross-socket barriers per layer instead of four: +1% on MoE, 0 on 8B, +10 GB and +5 s load |
| `w2` threads split into token groups | 134 → 205 ms: it was bound by weight reads, not by the activation tile |
| all 256 threads producing mHC partials (GLM) | every thread read 256 lines from other cores, half across the socket, 90 times per token |
| one thread scoring all indexer pools (GLM) | ~4 ms per MLA layer, ~40 ms per token; now every thread scores a slice |

## 10. The optimization log

The engine was written in one week, and the commit messages are the lab notebook. `git log --format='%h %ad %s' --date=short` reproduces the order:

| Date | Commit | What it changed | Measured effect |
|---|---|---|---|
| 11-18 | `f6973d9` | first NUMA-aware multithreaded Q8/Q4 engine | baseline |
| 11-18 | `beabceb` | node-local barriers, head locality, per-node router, guided tickets, parallel sampling | 55→69 MoE, 67→76 3B Q8, 35→39 8B Q8, 51→56 8B Q4 |
| 11-18 | `3691beb` | flag-tree barriers, static first ticket + barrier-time prefetch | 69→71 MoE; barrier 2.0→1.1 µs node, 7.4→1.7 µs cross |
| 11-18 | `3f74bd8` | multi-token step, cost-split attention, speculation | typo fixing 70→144–152, echo 48→100, free text 68→67 |
| 11-18 | `9e3f064` | packed Q8, `sdot`-by-lane, per-node inputs | prefill 492→1172 / 214→680 / 215→523 |
| 11-18 | `6d18f52` | asymmetric Q4 + importance matrix | KL 0.038→0.013; Q4 3B prefill 865 on 1 socket; MoE Q4 67/91 |
| 11-18 | `a4b520e` | Qwen3.5/3.8 hybrid | 11.4 Q8 / 17.2 Q4 tok/s, ~170–195 prefill |
| 11-18 | `1448e2f` | OpenAI-compatible server | prefix reuse, one request at a time |
| 11-20 | `cde8c81` | packed-activation 4×8 kernels, balanced batched matmuls, cost-split attention | prefill +8…+16% |
| 11-20 | `95acbae` | prefill blocks of 512 | 8B `w2` 134→113 ms, barriers 168→97 ms |
| 11-21 | `04887f5` | GLM-5.3-Flash (320B MoE, ~18B active, ~200 GB) | new architecture |
| 11-21 | `c67fc33` | indexer pools scored on all threads | ~40 ms/token removed above 2048 context |
| 11-21 | `90c47dd` | mHC projection on 32 threads | 24×16384 reduction reads 32 lines instead of 256 |
| 11-22 | `a284358` | per-node copy of the MLA latent cache | node-local attention reads |
| 11-22 | `0133a86` | restorable server sessions | journal + state dumps |

## 11. Reproducing a measurement

The build and the tools are reproducible; the numbers are not, unless the machine matches.

```
make                                   # -> ./runq
make prof                              # per-phase, per-node profile

./runq model_q8.bin -z tokenizer.bin -m generate -i "..." -n 128 -t 0
# stderr: achieved tok/s

./runq model_q8.bin -z tokenizer.bin -m chat
# stderr after each reply:
# [prompt 512 tok 1172.0 tok/s | reply 128 tok 76.0 tok/s | context ...]

RUNQ_BARBENCH=1 ./runq model_q8.bin -z tokenizer.bin -m chat
# [barrier bench] 192 threads: global 1.71 us, node 1.08 us
```

One socket vs two:

```
./runq model_q8.bin -z tokenizer.bin -m chat -N 1 -T 96
./runq model_q8.bin -z tokenizer.bin -m chat          # auto: both sockets
```

For a repeatable comparison, drop the page cache, pin the process, run each configuration at least twice and take the median, and keep the model file out of the measured window (`-m chat` starts the timer after the prompt is loaded and tokenized). `RUNQ_PIN=0` deliberately disables placement and is useful as a control — it should be slower on two sockets, and if it is not, the split is not working.

## Related

- [[numallama]] — the engine as a whole
- [[threads]] — the barriers and tickets behind the synchronization rows
- [[kernels]] — the packed kernels behind the prefill rows
- [[quantization]] — the Q4 format behind the quality table
- [[memory]] — why the second socket helps here and hurts in llama.cpp
