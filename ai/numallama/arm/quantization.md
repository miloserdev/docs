---
aliases:
- numallama quantization
- asymmetric Q4
- importance matrix
tags:
  - quantization
  - arm
  - inference
  - numallama
  - imatrix
  - cheatsheet
---

# Quantization: Q8, asymmetric Q4 and the importance matrix
> fewer bytes per weight is the only lever that speeds up a bandwidth-bound decode step

Decode at one token reads every weight once. The dominant cost is therefore the size of the model file, not the arithmetic: an 8B model is 32 GB in fp32, 8.5 GB in Q8 and 5.5 GB in Q4, and the measured decode rate moves almost inversely. numallama has two weight formats, one activation format, and a calibration pipeline that decides the rounding.

The kernels that consume these formats are described in [[kernels]]; how the tensors are placed in memory is in [[memory]].

## 1. Q8: the baseline

A Q8 tensor is stored per row as int8 values followed by one fp32 scale per group of `GS` values. `GS` is written in the model header (64 for every exported model here). The scale is the group's maximum absolute value divided by 127:

```c
float scale = wmax / 127.0f;
float inv = scale > 0.0f ? 1.0f / scale : 0.0f;
s[g] = scale;
for (int i = 0; i < GS; i++) { q[g * GS + i] = (int8_t) roundf(xg[i] * inv); }
```

`quantize_vec()` runs the same code on activations at every matmul input, after RMSNorm. Q8 costs 1 + 4/64 = 1.0625 bytes per weight.

Two tensors never leave Q8: the token embedding table and the classifier (`wcls`, often tied to the embeddings), because they are indexed by token and dominate quality at the edges. The KV cache is fp32 — it is written once per token and read many times, but its size is set by the context, not the model.

Embeddings are dequantized to fp32 once at load (`dequantize()`), because the residual stream starts in float. The classifier itself stays quantized and goes through the same int8 kernel as the other projections.

## 2. Q4: asymmetric groups of 32

The Q4 format (`q4_format 1` in the header) stores, per group of 32 values:

```
value = s · u + m        u ∈ 0..15, s and m in fp16
```

Per row, a group is 16 bytes: `byte k = u[k] | u[k+16] << 4`. Then come the 4 bytes of `s` and `m` as two fp16 numbers. That is 20 bytes per 32 weights — 5 bits per weight, and 1.7× smaller than Q8.

The whole file layout is described in the exporter:

```
Q8 tensors: int8 values, then fp32 scales per `gs` values.
Q4 tensors (q4_format 1): groups of 32 values u in 0..15 packed in 16 bytes
(byte k = u[k] in the low nibble, u[k+16] in the high nibble), then per group
[s, m] as two fp16 (value = s * u + m).
Embedding / classifier are always Q8.
```

Which matrices are Q4 is a bit mask in the header:

| Bit | Tensor |
|---|---|
| 0 | `wq` |
| 1 | `wk` |
| 2 | `wv` |
| 3 | `wo` |
| 4 | `w1` |
| 5 | `w2` |
| 6 | `w3` |
| 7 | `w_in` (hybrid linear layers) |
| 8 | `w_out` (hybrid linear layers) |

`export_hf_q8.py --q4` with no kinds selects all dense kinds except `wv`; `wv` is small and sensitive, and stays Q8. The MoE router (`wg`) is always Q8 — it is tiny and a bad routing decision costs more than the bytes. The default Q4 export of Qwen3-30B-A3B is 19.4 GB against 32 GB for Q8.

At load, `init_quantized_tensors(..., Q4_MASK & 1 ? 4 : 8)` picks the format per tensor; a file that still uses the old symmetric Q4 is refused:

```
old symmetric Q4 format, please re-export it with scripts/export_hf_q8.py --q4
```

## 3. The minimum is folded out of the loop

The naive inner loop would dequantize each weight (`s·u + m`) before multiplying. Instead the sum is rearranged:

```
Σ_k (s·u_k + m)·x_k = s·Σ_k u_k·x_k + m·Σ_k x_k
```

`Σ u·x` is exactly what `sdot` produces; `Σ x` depends only on the activation group and is computed once per token and group by `q4_xsums()`:

```c
for (int g = 0; g < n / 32; g++)
    xsum[g] = (float)(vaddlvq_s8(vld1q_s8(xq + g * 32)) + vaddlvq_s8(vld1q_s8(xq + g * 32 + 16))) * xs[g * 32 / GS];
```

The kernel then ends with two FMAs: one for the scale, one for the minimum, both with per-row vectors of four lanes. This keeps the hot loop at AND, shift, `sdot` and avoids turning 4-bit weights into floats.

## 4. How the exporter chooses `s` and `m`

`quantize_q4()` does not fit `s` and `m` with a closed formula. For every group it tries candidate grids

```
iscale = (15 + d) / (max - min),    d = -1.0, -0.9, ..., 1.0
u = clip(round((x - min) · iscale), 0, 15)
```

and for each grid solves `(s, m)` by weighted least squares, then keeps the grid with the smallest weighted error. The weights are:

```
w = importance[channel] · (|x| + rms(group))
```

The second factor is the same intuition as in llama.cpp's k-quants: a weight that is already large deserves more of the error budget. The first factor is the importance matrix, normalized per layer (and per expert for MoE).

The result is that Q4 keeps the channels that carry signal. On Llama 3.2 3B the mean KL to full precision is 0.013, against 0.015 for llama.cpp `Q4_K_M` and 0.025 for its `Q4_0` (details in [[benchmarks]]).

`s` and `m` are cast to fp16 before the integers are recomputed, so the stored values are exactly the ones the kernel will use — not a higher-precision fit that the file cannot represent.

## 5. The importance matrix

The engine can measure its own model: `-m imatrix` runs the calibration text through the batched path and accumulates the **mean x² of every matmul input channel**:

- `att_in` — input of q/k/v, per layer, `dim` channels;
- `wo_in` — input of `wo`, per layer, `q_dim` channels (hybrid models: `max(q_dim, lin_nv·lin_dv)`);
- `ffn_in` — input of `w1`/`w3`, per layer, `dim` channels; for MoE, one row per expert;
- `w2_in` — input of `w2`, per layer, hidden channels; for MoE, one row per expert.

The command is the same model that will be quantized, in Q8:

```
./runq qwen3_30b_q80.bin -z qwen3_tokenizer.bin \
    -m imatrix -i data/calibration.txt -o qwen3_30b.imx
```

The file is a small binary: seven int32 header fields (magic `0x31584D4E`, layers, `dim`, `wo` width, hidden, experts, `moe_hidden`), an int64 token count, the four float planes, and for MoE the per-expert token counts. About 19k tokens take ~30 s. Experts that saw no calibration token inherit the mean of the experts that did.

`--imatrix` also accepts the `.npz` written by `scripts/calibrate.py`: it carries both `sq` (mean x², what Q4 rounding uses) and `max` (max |x|, what SmoothQuant uses). The engine's `-m imatrix` is the faster route when only Q4 is planned, because it measures through the batched path; the npz is needed when SmoothQuant maxima are also required.

`data/calibration.txt` is roughly one third English, one third Russian, and the rest Chinese and code. The `-m imatrix` run does not train anything; it only measures which channels matter. A model used mostly in another language should get a few thousand tokens of that language appended. The commands around this step — Q8 export, tokenizer, statistics, Q4 — are in [[convert]].

## 6. SmoothQuant for Qwen

Qwen2.5 activations contain channels with much larger magnitudes than the rest. `--smooth` moves that dynamic range into the weights before quantization. The per-channel factor is

```
s = clip(xmax^a / max(wmax, 1e-5)^(1-a), 1e-2, 1e4)
```

with `a = 0.5` in the published recipe. The activations are divided by `s` (`x' = x / s`) and the consuming weight columns multiplied by `s` (`W' = W·s`), so the matmul is unchanged mathematically. The factors are folded into the producers: the preceding RMSNorm weights, the q/k/v columns, the `v` output channels shared by GQA, `w3`, and the `wo` input columns.

The recipe needs max-|x| statistics, so it uses the calibration script rather than the imatrix mode:

```
python3 scripts/calibrate.py /path/to/Qwen2.5-7B-Instruct calib.txt qwen7b.npz
python3 scripts/export_hf_q8.py /path/to/Qwen2.5-7B-Instruct qwen7b_q80.bin \
    --imatrix qwen7b.npz --smooth 0.5
```

## 7. What it buys

Llama 3.2 3B, mean KL divergence to full precision on the same four 512-token chunks (second half of each chunk scored):

| Weights | Mean KL | Top-1 agreement |
|---|---|---|
| llama.cpp Q8_0 | 0.0004 | 99.5% |
| numallama Q8 | 0.0006 | 99.0% |
| **numallama Q4** (asymmetric g32, imatrix, `wv` Q8; 2.22 GB) | **0.013** | **96.1%** |
| llama.cpp Q4_K_M | 0.015 | 95.8% |
| llama.cpp Q4_0 | 0.025 | 94.6% |
| numallama old Q4 (symmetric g32, no imatrix) | 0.038 | 92.8% |

Where the 4-bit error went, in the same fake-quantized fp32 setup:

| Change | KL |
|---|---|
| asymmetric g32 alone | 0.031 |
| + importance matrix | 0.014 |
| + `wv` in Q8 | 0.012 |
| + `w2` in Q8 in one third of the layers | 0.010 (~5.4 bit/weight) |
| + all `w2` in Q8 | 0.008 (~5.9 bit/weight) |

`w2` is the most sensitive matrix: it is the only projection whose input is the SwiGLU output, and its errors are added directly to the residual stream. A full Q4 export keeps it in Q4; if quality matters more than the saved bytes, put it back in Q8 along with the other kinds:

```
python3 scripts/export_hf_q8.py /path/to/model model_q4.bin --q4 wq,wk,wo,w1,w3
```

## 8. Constraints the format imposes

- `GS` must divide `dim`, `hidden_dim` and `head_dim`; `init_pool()` refuses the model otherwise ("re-export the model").
- Q4 requires `GS % 32 == 0`; the kernels' fast path also requires rows in multiples of four.
- A Q4 tensor is addressed in blocks of four rows; `n / 32 ≤ Q4_MAXG` (2048) caps a row at 65,536 values.
- Q8 and Q4 files are numallama's own format, not GGUF. They do not load in llama.cpp, Ollama or transformers.

## Related

- [[numallama]] — the engine as a whole
- [[kernels]] — how these formats are consumed by `sdot`
- [[pipeline]] — where activations are quantized in the forward pass
- [[models]] — which model families need which masks (`w_in`, `w_out`, `wg`)
- [[convert]] — the exporter recipes and the order of the steps
- [[benchmarks]] — full measurement tables
