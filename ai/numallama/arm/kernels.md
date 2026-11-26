---
aliases:
- numallama NEON kernels
- SDOT by lane
- int8 matmul on ARM
tags:
  - arm
  - aarch64
  - neon
  - simd
  - inference
  - quantization
  - numallama
  - cheatsheet
---

# ARM kernels: 4-row blocks and SDOT by lane
> one instruction fills four output rows, so the hot loop never reduces horizontally

Every quantized matrix in numallama is repacked at load into blocks of four rows. The layout is built for one instruction: Armv8.2-A `SDOT` in its **by-element** form. Four weight rows and four activation bytes meet in one instruction and land in four separate int32 lanes, so a single output row never needs a horizontal sum. The same packing serves the single-token kernel and the batched 4×8 kernel.

This note is about the instruction-level design. The file format and the calibration that produce the values are in [[quantization]]; how the rows are split between sockets is in [[memory]].

## 1. What `SDOT` computes

The base form takes two 16-byte vectors and adds four products per lane:

```
acc[i] += a[4i+0]·b[4i+0] + a[4i+1]·b[4i+1] + a[4i+2]·b[4i+2] + a[4i+3]·b[4i+3]
```

The **by element** form reads only four bytes of the second operand, selected by a lane index:

```
acc[i] += a[4i+0..3] · b[4·lane+0..3]        i = 0..3
```

That is 16 int8 multiplies and 16 additions per instruction. The ACLE intrinsic is:

```c
int32x4_t vdotq_laneq_s32(int32x4_t acc, int8x16_t a, int8x16_t b, const int lane);
```

It is available when the compiler defines `__ARM_FEATURE_DOTPROD` — the optional `dotprod` extension of Armv8.2-A, present on Neoverse N1 (Ampere Altra). The engine guards all such code with that macro and keeps a scalar path for everything else:

```c
#if defined(__ARM_FEATURE_DOTPROD)
    ...
#endif
    if (i < r1) matmul_rows_q8_scalar(out, xq, xs, w, n, i, r1);
```

Compilers lower the intrinsic to the by-element instruction; GCC 16 on the Neoverse N1 target emits it in exactly this shape:

```
sdot    v31.4s, v28.16b, v26.4b[0]
```

## 2. Four rows in four lanes

If a 16-byte weight vector is arranged as four rows by four columns:

```
bytes   0..3        4..7        8..11       12..15
        row0 k0..3  row1 k0..3  row2 k0..3  row3 k0..3
```

then lane 0 of the activation vector feeds `x[k0..k3]` to **row 0**, lane 1 to **row 1**, and so on. One instruction advances four output rows by four input columns. Four instructions over a 16-column block (lane 0..3) advance the same four rows by 16 columns — 64 MACs with no horizontal reduction and one 4-float store.

This is why the packing unit is four rows and why every row split in the engine (NUMA nodes, experts, work tickets) is a multiple of four.

## 3. The packed Q8 layout

On disk a Q8 tensor is plain row-major: int8 values, then one fp32 scale per group of `GS` values. After loading, `pack_q8()` repacks each matrix **in place**, per block of four rows and per group:

```
per group:  GS/4 chunks of 16 bytes
            chunk c = [row0 k=4c..4c+3 | row1 | row2 | row3]
scales:     [group][row0 row1 row2 row3]
```

The exact loop (excerpt from `pack_job`):

```c
for (int kk = 0; kk < GS / 4; kk++)
  for (int r = 0; r < 4; r++) memcpy(q + (size_t)g * GS * 4 + kk * 16 + r * 4,
                                     tq + (size_t)r * n + g * GS + kk * 4, 4);
for (int r = 0; r < 4; r++) sc[g * 4 + r] = ts[(size_t)r * ng + g];
```

The source is copied to a temporary first, because the destination overlaps the source. Rows stay at the same offsets — only the order inside a 4-row block changes — so `node_rows()` and `expert_view()` keep working after packing.

Packing is a hard requirement, not an option: `pack_q8()` refuses a matrix whose row count is not a multiple of four, and `init_pool()` refuses a model whose `dim`, `hidden_dim` or `head_dim` are not multiples of `GS`.

## 4. The single-token Q8 kernel

`matmul_rows_q8()` computes `out[i] = W[i,:] · x` for four rows at a time:

```c
for (; i + 4 <= r1; i += 4) {
    const int8_t* wb = w->q + (size_t)i * n;
    const float* sb = w->s + (size_t)i * ng;
    float32x4_t acc = vdupq_n_f32(0.0f);
    for (int g = 0; g < ng; g++) {
        const int8_t* wg = wb + (size_t)g * GS * 4;
        int32x4_t a = vdupq_n_s32(0), b = a;
        for (int k = 0; k < GS; k += 16) {
            int8x16_t xv = vld1q_s8(xq + g * GS + k);
            a = vdotq_laneq_s32(a, vld1q_s8(wg + k * 4), xv, 0);
            b = vdotq_laneq_s32(b, vld1q_s8(wg + k * 4 + 16), xv, 1);
            a = vdotq_laneq_s32(a, vld1q_s8(wg + k * 4 + 32), xv, 2);
            b = vdotq_laneq_s32(b, vld1q_s8(wg + k * 4 + 48), xv, 3);
        }
        acc = vfmaq_f32(acc, vcvtq_f32_s32(vaddq_s32(a, b)), vmulq_n_f32(vld1q_f32(sb + g * 4), xs[g]));
    }
    vst1q_f32(out + i, acc);
}
```

Four details:

- **One activation load per 16 columns.** `xv` is loaded once and used by four `sdot`s; the four weight loads at `wg + k*4 + {0,16,32,48}` are the block's 64 bytes that cover columns `k..k+15`.
- **Two accumulators.** `a` and `b` alternate so the four dependent `sdot`s split into two chains; integer add at the end. The dependency chain, not the multiply throughput, is the limit at one token.
- **Scales.** `sb + g*4` is the four per-row scales of the group; multiplying by `xs[g]` folds the activation scale in. The int32 lanes are converted to float and fused into `acc`.
- **Prefetch.** The loop also issues `__builtin_prefetch(wg + 4096 + …)` for four lines, but only while the target stays inside the matrix — a bounded software prefetch for the next groups.

At one token this is a stream of weight bytes; the kernel does not make decode faster than the memory system allows (the commit that introduced the layout measured decode unchanged). Its real value is the same layout feeding the batched kernel.

## 5. Q4: nibbles and a folded minimum

Q4 uses asymmetric groups of 32: `value = s·u + m`, with `u` in 0..15 and `s`, `m` in fp16. Four rows of one group are 64 bytes: chunk `j` holds bytes `4j..4j+3` of the four rows, and those bytes contain two columns each:

```
chunk j, row r:  byte b = u[k = 4j+b] | u[k = 16+4j+b] << 4
```

The kernel needs two `sdot`s per chunk — low nibbles against `x[k=4j..]`, high nibbles against `x[k=16+4j..]`:

```c
#define Q4_CHUNK(J) v = vld1q_u8(wg + J * 16); \
    a = vdotq_laneq_s32(a, vreinterpretq_s8_u8(vandq_u8(v, m15)), xa, J); \
    b = vdotq_laneq_s32(b, vreinterpretq_s8_u8(vshrq_n_u8(v, 4)), xb, J);
Q4_CHUNK(0) Q4_CHUNK(1) Q4_CHUNK(2) Q4_CHUNK(3)
```

The minimum is not multiplied in the loop. It is folded out with the group sum of the activations:

```
Σ_k (s·u_k + m)·x_k = s·Σ_k u_k·x_k + m·Σ_k x_k
```

`q4_xsums()` computes `Σ x` per group once per token (two `vaddlvq_s8` over 32 bytes), and the kernel ends with:

```c
acc = vfmaq_f32(acc, vcvtq_f32_s32(vaddq_s32(a, b)), vmulq_n_f32(vcvt_f32_f16(vget_low_f16(sm)), xs[g * 32 / GS]));
acc = vfmaq_n_f32(acc, vcvt_high_f32_f16(sm), xsum[g]);
```

`sm` is the group's eight fp16 values `[s0 s1 s2 s3 | m0 m1 m2 m3]`; the low half is the scales, the high half the minima. The inner loop is therefore AND, shift, two `sdot`s — no multiplies beyond the final scale application.

## 6. Batched kernels: 4 rows × 8 tokens

Prefill turns the GEMV into a GEMM. Reusing a weight vector for 8 tokens needs the activations transposed, and the engine uses the layout of Arm KleidiAI's `qsi8d32p4x4`:

```
quad = 4 tokens, group of 32 values, 8 vectors of 16 bytes
vector j < 4:  bytes 4j..4j+3 of token 0 | token 1 | token 2 | token 3
vector 4 + j:  the same for k = 16..31
```

Now lane `t` of a vector is token `t`, and one load feeds four `sdot`s — one per token — with the same weight vector. The 4×4 transpose is done with `vtrn1q_s32`/`vtrn2q_s64` in `xpack_quad8()`:

```c
for (int k = 0; k < n; k += 16) {
    int32x4_t v[4];
    for (int t = 0; t < 4; t++) v[t] = vreinterpretq_s32_s8(vld1q_s8(xq + (size_t)t * n + k));
    const int32x4_t t0 = vtrn1q_s32(v[0], v[1]), t1 = vtrn2q_s32(v[0], v[1]);
    const int32x4_t t2 = vtrn1q_s32(v[2], v[3]), t3 = vtrn2q_s32(v[2], v[3]);
    ...
}
```

The tile kernel keeps eight float accumulators — four rows for each of eight tokens — and reuses the four weight vectors of a 16-column slice across two quads:

```c
#define Q8_STEP(J, WJ) { const int8x16_t X = vld1q_s8(x + J * 16); \
    aq[0] = vdotq_laneq_s32(aq[0], WJ, X, 0); aq[1] = vdotq_laneq_s32(aq[1], WJ, X, 1); \
    aq[2] = vdotq_laneq_s32(aq[2], WJ, X, 2); aq[3] = vdotq_laneq_s32(aq[3], WJ, X, 3); }
Q8_STEP(0, W0) Q8_STEP(1, W1) Q8_STEP(2, W2) Q8_STEP(3, W3)
```

For Q4 the same tile pre-extracts the eight nibble vectors of a group once (`W[8]`), then runs over the quads — the AND/shift work is amortized over eight tokens.

Two scheduling choices matter as much as the instructions:

- **token tiles outside, rows inside.** A thread loops `t` over its token tiles in the outer loop and over its 4-row blocks in the inner loop, so its weight rows stay in L2 across all tokens of the tile, while the packed inputs fit in L1.
- **B not a multiple of 8 or 4 falls back.** The batched kernel handles `B % 8` with one-quad tiles and the remainder with the single-token kernel; rows not divisible by four go to the scalar tail.

## 7. What the ARM path does not use

Verified against the source and the compiler:

| Feature | Used | Note |
|---|---|---|
| NEON 128-bit | yes | all quantized kernels |
| `SDOT` (dotprod) | yes | guarded by `__ARM_FEATURE_DOTPROD` |
| SVE / SVE2 | no | Neoverse N1 has none; would need a second packing |
| `i8mm` (int8 matrix multiply) | no | not on N1 |
| `bf16` arithmetic | no | scales are fp32/fp16, math is int8/FP32 |
| SME | no | not on a server core of this generation |

The check is reproducible with a cross compiler:

```
echo | aarch64-linux-gnu-gcc -mcpu=neoverse-n1 -dM -E - | grep __ARM_FEATURE_DOTPROD
#define __ARM_FEATURE_DOTPROD 1
```

The absence of SVE is a deliberate trade: decode is bandwidth-bound, a second code path would double the packing and validation surface, and the 4-row `sdot` kernel already reaches the memory system's limit on the target. The design keeps 128-bit NEON as the only vector width.

The build uses `-mcpu=native` (`Makefile`), so a native build on Altra picks up `dotprod`; cross builds specify the core explicitly:

```
make CFLAGS='-Ofast -mcpu=neoverse-n1 -pthread -Wall'
```

## 8. Reproducing the generated code

Compile the engine to assembly for the target and count the instruction:

```
aarch64-linux-gnu-gcc -Ofast -mcpu=neoverse-n1 -pthread -S src/runq.c -o runq.s
grep -c sdot runq.s
```

GCC 16.2.0 emits 156 `sdot` instructions for the current source; the first ones are the by-element form shown in section 1. The count changes with compiler version and inlining, but every one of them should carry a `4b[...]` lane operand — a plain `sdot v.4s, v.16b, v.16b` would mean the packing was defeated.

The prefill effect of the layout, measured on the 512-token block (from the commit history, 2 sockets):

| Step | 3B Q8 | 8B Q8 | Qwen3-30B-A3B |
|---|---|---|---|
| before the packed layout | 492 | 214 | 215 |
| packed Q8 + 4×8 `sdot` kernel | 611 | 382 | 249 |
| + per-node quantized inputs, static q/k/v range | **1172** | **680** | **523** |

## Related

- [[numallama]] — the engine as a whole
- [[quantization]] — Q8/Q4 formats, imatrix, the exporter
- [[pipeline]] — where these kernels sit in a forward pass
- [[threads]] — how rows are handed to threads and prefetched
- [[benchmarks]] — full measurements
- [[arm_pipeline]] — the Neoverse N1 core and its NEON/SVE resources
