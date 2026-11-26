---
aliases:
- numallama convert model
- export safetensors to numallama
- numallama imatrix
tags:
  - inference
  - conversion
  - quantization
  - huggingface
  - numallama
  - cli
---

# Converting a checkpoint: from safetensors to a numallama file
> one numpy script, one tokenizer pass, and an importance matrix the engine measures on itself

numallama does not read Hugging Face checkpoints. The exporters read the safetensors shards directly with numpy — no torch, no `safetensors` package, no GPU — and write the engine's own version-2 file. The order matters: Q8 first, then the tokenizer, then the importance matrix measured on the Q8 model, then Q4. GLM is the exception: its checkpoint does not fit on disk next to the output, so the export streams shard by shard.

The resulting header and per-family layout are described in [[models]]; the Q8/Q4 formats in [[quantization]]. This page is the operational side: what to run, in what order, and how to check the result before publishing it ([[huggingface]]).

## 1. What the exporters accept

| Family | `model_type` in `config.json` | Exporter | `arch` |
|---|---|---|---|
| Llama 3.x | `llama` | `scripts/export_hf_q8.py` | 0 |
| Qwen2.5 | `qwen2` | `scripts/export_hf_q8.py` | 1 |
| Qwen3, Qwen3-MoE | `qwen3`, `qwen3_moe` | `scripts/export_hf_q8.py` | 2 |
| Qwen3.5 / Qwen3.8 | `qwen3_5` | `scripts/export_hf_q8.py` (own branch) | 3 |
| GLM-5.3-Flash | `glm5_next` | `scripts/export_glm5next.py` | 4 |

The input is a directory with:

- `config.json` — always; the exporter takes every dimension, the rope settings, the bias flags and the layer types from it;
- one or more `*.safetensors` shards — F32, F16 or BF16 for the HF families, FP8 with `_scale_inv` blocks for GLM;
- `tokenizer.json` — only for the tokenizer step (§3), not for the weights;
- `model.safetensors.index.json` — required by the GLM planner to verify that every expected tensor exists.

The shard loader concatenates every `*.safetensors` in sorted order, so a split checkpoint and a single-file one take the same path. A new size or a fine-tune of a listed family needs **no code change**: the contract is tensor names plus `config.json`. A new architecture does — §10.

Vision and audio towers, and the MTP heads of Qwen3.5/3.8 and GLM, are not exported; only the text model runs ([[models]]).

## 2. Step 1: the Q8 file

```bash
make                                     # -> ./runq
pip install numpy huggingface_hub
hf download Qwen/Qwen3-30B-A3B-Instruct-2507 --local-dir hf/qwen3-30b
python3 scripts/export_hf_q8.py hf/qwen3-30b qwen3_30b_q80.bin
```

The positional arguments are `<hf dir> <out.bin> [gs]`. `gs` is the Q8 group size, 64 by default; the script halves it until it divides both `dim` and `hidden_dim` and prints `BACKOFF: group size -> 32` when it does. For a MoE, `hidden_dim` is replaced by `moe_hidden`, because that is the row width of `w2`.

Two transformations happen on the way out:

- **q/k rows are re-permuted.** HF stores the rotary pairs in the rotate-half layout; the engine rotates adjacent pairs. `hf_to_meta_qk()` undoes the permutation, and the same happens to the q/k biases and the per-head qk-norm weights. Copying those tensors by hand gives a model that loads and produces garbage.
- **MoE experts are stacked.** `w1`, `w2` and `w3` of a Qwen3-MoE become one tensor each, with expert `e` occupying a contiguous block of rows (`expert_view()` in [[models]]).

The script prints the maximum quantization error and the file size:

```
dim=2048 hidden=768 layers=48 heads=32 kv_heads=4 vocab=151936 seq_len=262144 ...
max quantization error 0.00231; wrote 32.41 GB
```

Expected sizes, from the published repositories:

| Model | Q8 | Q4 |
|---|---:|---:|
| Llama 3.2 1B | 1.3 GB | — |
| Llama 3.2 3B | 3.4 GB | 2.2 GB |
| Llama 3.1 8B | 8.5 GB | 5.5 GB |
| Qwen2.5 3B | 3.3 GB | 2.1 GB |
| Qwen2.5 7B | 8 GB | — |
| Qwen3-30B-A3B | 32 GB | 19 GB |
| Qwen3.8-27B | 29 GB | 18 GB |

`EXPORT_PROCS` caps the worker pool (default 64). The Q4 stage of a stacked MoE holds the whole expert tensor of a kind in one worker — roughly 10 GB for Qwen3-30B — so lower it on a machine with less RAM.

## 3. Step 2: the tokenizer

```bash
python3 scripts/export_tokenizer.py hf/qwen3-30b qwen3_tokenizer.bin
```

The script reads `tokenizer.json` and `config.json` (the vocabulary size, falling back to `text_config.vocab_size` for hybrid configs) and writes the engine's `tokenizer.bin`:

```
int max_token_length
per id: float score, int len, bytes      # score = BPE rank, which equals the id
```

Ids missing from the vocabulary get `<|unused_i|>` placeholders, duplicate byte strings get `<|dup_i|>`, so every id the classifier can emit has a string. The format is byte-level: the bytes are the UTF-8 of the decoded token, not the vocabulary key.

- **Llama 3.x** is built in (`data/tokenizer.bin`); `-z` is optional and the published Llama cards still pass it because the repository ships the file.
- **Qwen2.5, Qwen3, Qwen3.5/3.8** need the exported file and `-z` at run time. Without it the engine falls back to the Llama tokenizer, and the model loads but answers with the wrong token ids.

## 4. Step 3: the importance matrix and Q4

Q4 is quantized against the importance of each input channel, measured by the engine on the Q8 file:

```bash
./runq qwen3_30b_q80.bin -z qwen3_tokenizer.bin \
    -m imatrix -i data/calibration.txt -o qwen3_30b.imx

python3 scripts/export_hf_q8.py hf/qwen3-30b qwen3_30b_q4.bin \
    --q4 --imatrix qwen3_30b.imx
```

`-m imatrix` requires both `-i` and `-o`; it feeds the text in chunks of up to 512 tokens, each from position 0, through the batched path, and accumulates the mean `x²` of every matmul input:

- `att_in` — input of q/k/v, per layer, `dim` channels;
- `wo_in` — input of `wo`, `q_dim` channels;
- `ffn_in` — input of `w1`/`w3`, `dim` channels, one row per expert for MoE;
- `w2_in` — input of `w2`, one row per expert for MoE.

The `.imx` file is the engine's own: magic `0x31584D4E` ("NMX1"), seven int32 dimensions, an int64 token count, four float planes and per-expert token counts. About 19k tokens take ~30 s on the benchmark box; `data/calibration.txt` is ~23k tokens.

`data/calibration.txt` is roughly one third English, one third Russian, and the rest Chinese and code (C, Python, shell), so a Q4 model keeps its quality in all of them. `-i` accepts any text file; a model used mostly in another language or domain should get a few thousand tokens of it appended. The run measures, it does not train.

Two rules for the statistics:

- collect them on a model exported **without** `--smooth`; the exporter converts the means to the smoothed scale itself;
- `--imatrix` also accepts the `.npz` from `calibrate.py`: it carries both `sq` (mean `x²`, used by Q4) and `max` (max |x|, used by SmoothQuant), so one calibration covers both steps ([[quantization]]).

`--q4` without a list selects every dense kind except `wv`; with a list it selects exactly those:

```bash
python3 scripts/export_hf_q8.py hf/model model_q4.bin --q4 wq,wk,wo,w1,w3
```

`wv` is small and sensitive and stays Q8 by default; `w2` is the most sensitive matrix and the first one to put back into Q8 if quality matters more than size ([[quantization]]). For Qwen3.5/3.8 the selectable kinds also include `li` and `lo`, the linear-attention input and output projections.

## 5. Qwen2.5: SmoothQuant

Qwen2.5 activations have outlier channels. SmoothQuant moves that dynamic range into the weights before quantization, using max-|x| statistics from a separate fp32 numpy pass:

```bash
python3 scripts/calibrate.py /path/to/Qwen2.5-7B-Instruct data/calibration.txt qwen7b.npz
python3 scripts/export_hf_q8.py /path/to/Qwen2.5-7B-Instruct qwen7b_q80.bin \
    --imatrix qwen7b.npz --smooth 0.5
```

`calibrate.py <hf dir> <text> <out.npz> [max_tokens]` runs a reference forward for Llama 3.x / Qwen2.5 (no torch) and stores `sq` and `max` per channel; the default window is 2048 tokens. `--smooth` asserts that statistics were given, uses the maxima, and folds the factors into the RMSNorm weights, the q/k/v columns, the GQA-shared `v` channels, `w3` and the `wo` inputs. `0.5` is the published alpha. The math and the per-tensor folding are in [[quantization]].

The published Qwen2.5-7B repository is Q8; a Q4 export of a smoothed model uses the same `.npz` with `--q4`, and the exporter rescales the channel means by `1/s²` so they refer to the smoothed activations.

## 6. Qwen3.5 / Qwen3.8: the hybrid path

```bash
python3 scripts/export_hf_q8.py /path/to/Qwen3.8-27B qwen38_27b_q80.bin
python3 scripts/export_tokenizer.py /path/to/Qwen3.8-27B qwen38_tokenizer.bin
./runq qwen38_27b_q80.bin -z qwen38_tokenizer.bin \
    -m imatrix -i data/calibration.txt -o qwen38_27b.imx
python3 scripts/export_hf_q8.py /path/to/Qwen3.8-27B qwen38_27b_q4.bin \
    --q4 --imatrix qwen38_27b.imx
```

The exporter reads `text_config`, checks that the layer types follow `full_attention_interval` and stops with `irregular layer types` if they do not, and writes the hybrid header block: interval, linear k/v heads, key/value head dims, conv kernel, attention gate and the partial-RoPE width. The layout adds the conv, `dt_bias`, `A = -exp(A_log)` and the gated-norm weight in fp32, then `w_in` (the fused `[qkv | z | b | a]` projection) and `w_out` in the quantized section. All zero-centered RMSNorm weights are stored as `1 + w`. Vision and MTP are skipped; the recurrent state is ~151 MB for the 27B ([[models]]).

## 7. GLM-5.3-Flash: a streaming export

The `zai-org/GLM-5.3-Flash` checkpoint is ~330 GB of FP8/BF16 shards; a Q8/Q4 numallama file is ~200 GB. The exporter never holds both: it lays the output out up front and writes each shard in place.

```bash
# 1. the plan: header, offsets, sparse preallocation; reads config + the shard index only
python3 scripts/export_glm5next.py plan hf/glm53 glm53_q8.bin

# 2. convert shards as they arrive; each converted shard is deleted
#    (run the download into the same directory in another terminal)
python3 scripts/export_glm5next.py watch glm53_q8.bin hf/glm53

# 3. did every tensor get written?
python3 scripts/export_glm5next.py check glm53_q8.bin
```

- `plan <hf dir> <out.bin> [--q4 kinds]` writes the 256-byte header, preallocates the file and dumps `<out>.plan.json`. It fails early if the checkpoint's index is missing a tensor the layout expects.
- `watch <out.bin> <shard dir>` converts the next `*.safetensors` it sees, marks it `.done`, deletes it, and logs each tensor to `<out>.log`; an interrupted export resumes because finished tensors are skipped. It expects the 62-shard layout of GLM-5.3-Flash — for a checkpoint split differently, use `shard` on each file.
- `shard <out.bin> <shard.safetensors>` converts one file by hand.
- `--ref <dir>` also writes the original tensors of layers 0..3, the embeddings, the final norm and `lm_head` unchanged, for the truncated reference test.
- Default Q4 kinds are the routed experts (`ex1,ex3,ex2`); the router, embedding and `lm_head` stay Q8. A direct Q4 export is `plan ... --q4 ex1,ex3,ex2`.

Once the Q8 file exists, more kinds can be re-quantized without the original checkpoint:

```bash
python3 scripts/requant_glm5next.py glm53_q8.bin glm53_q4.bin lin_in,lin_out,q_b,o_proj,sh13,sh2
```

The script needs `<in>.plan.json`, dequantizes the Q8 values and quantizes them again with the asymmetric format; Q8's rounding error is ~1/16 of Q4's, so the result is close to a direct export.

The weights exporter does not write a tokenizer. The engine still needs a `tokenizer.bin` in the format from §3 and `-z` at run time; `export_tokenizer.py` handles a byte-level BPE `tokenizer.json` with `model.vocab` + `merges`, and any tokenizer made by hand should be checked with `tests/encode` (§8) before it is used for a calibration run.

## 8. Verifying the file

```bash
make tests
tests/dump_logits qwen3_30b_q80.bin qwen3_tokenizer.bin 64 logits.bin "The quick brown fox jumps over the lazy dog" > ids.txt
python3 tests/ref_logits.py hf/qwen3-30b ids.txt logits.bin
```

`dump_logits` runs the engine token by token and writes float32 logits for every position; `ref_logits.py` recomputes them in fp32 numpy and prints top-1 agreement, mean/max KL and correlation. It covers Llama 3.x, Qwen2.5 and Qwen3 (qk-norm and MoE included). It loads the checkpoint in float32, so the 3B model is the practical target; the published Qwen3-30B Q8 measures top-1 97.7% and mean KL 0.0075 against the reference, Qwen3.8-27B Q8 top-1 100% and KL 0.0005. The hybrid reference is `tests/ref_qwen35.py`; GLM uses `tests/ref_glm5next.py` with a `--ref` directory, transformers and `GLM_LAYERS=n` on the engine side.

The tokenizer has its own check:

```bash
tests/encode data/tokenizer.bin 128256 0 < corpus.txt > c.txt
TOKJSON=/path/to/tokenizer.json python3 tests/tok_ref.py < corpus.txt > p.txt && diff c.txt p.txt
```

For Qwen, pass the exported tokenizer, its `vocab_size` and `1`, and set `NDIG=1` for the reference. The encoder and the reference must produce identical ids; a mismatch means the wrong pretokenizer or a truncated vocabulary.

The batched paths have their own checks, which compare them against plain decoding:

```bash
tests/check_batch model.bin 64 300      # batched prefill vs token-by-token
tests/check_multi model.bin             # multi-token verification step
tests/check_draft main.bin draft.bin    # draft-model speculative loop
```

## 9. Running the converted model

The mode is a flag, not a separate binary:

| Mode | Command | What it does |
|---|---|---|
| `chat` | `./runq model.bin -m chat` | terminal chat, native template, prints speed and context use |
| `server` | `./runq model.bin -m server -P 8080` | OpenAI-compatible `/v1/chat/completions` |
| `generate` | `./runq model.bin -n 256 -i "..."` | plain completion |
| `imatrix` | `./runq model.bin -m imatrix -i text -o out.imx` | importance statistics |

```bash
# Llama 3: the tokenizer is built in
./runq llama31_8b_q80.bin -m chat -t 0.7

# Qwen: -z is mandatory; -f enables the sandboxed tools
./runq qwen3_30b_q4.bin -z qwen3_tokenizer.bin -m chat -f config/tools.json -t 0.6

# server on all sockets
./runq qwen3_30b_q4.bin -z qwen3_tokenizer.bin -m server -P 8080 -c 32768 -t 0.7

# Qwen3.5 / 3.8: -r 1 shows the thinking block
./runq qwen38_27b_q4.bin -z qwen38_tokenizer.bin -m chat -r 1

# plain generation
./runq llama31_8b_q80.bin -t 0 -n 256 -i "Once upon a time"
```

The flags that matter on a first run:

| Flag | Meaning | Default |
|---|---|---|
| `-z file` | tokenizer | `data/tokenizer.bin` (Llama) |
| `-c n` | context window, i.e. KV cache size | 8192 |
| `-T n` | threads; `0` = all idle CPUs of the used nodes | 0 |
| `-N n` | NUMA nodes to use; weights are split between them | 0 = all |
| `-t`, `-p`, `-s` | temperature, top-p, seed | 1.0, 0.9, time |
| `-k n` | prompt-lookup draft length | 8; `0` = off |
| `-d file` | draft model for speculative decoding | — |
| `-f file` | tools file for chat | — |
| `-r 0\|1` | Qwen3.5/3.8 reasoning | 0 |
| `-n n` | generation steps | 4096 |
| `-i text`, `-y text` | prompt; system prompt | — |
| `-H`, `-P`, `-A`, `-W` | server host, port, API key, sessions directory | 127.0.0.1, 8080, —, `workspace/sessions` |

Context is the memory knob: the KV cache is fp32 and grows with `-c`. A 30B Q4 file (19 GB) plus a 32k cache plus per-node buffers needs a machine with room for all of it; `-N 1` halves the working set and is the quickest way to check whether the second socket is helping.

What goes wrong most often:

| Symptom | Cause | Fix |
|---|---|---|
| fluent-looking garbage | missing `-z` on a Qwen/GLM model | export the tokenizer from the same checkpoint |
| `KeyError: '...'` in the exporter | `model_type` not in the table | §10 |
| `BACKOFF: group size -> 32` | 64 does not divide `dim` or `hidden` | normal, no action |
| `old symmetric Q4 format, please re-export ...` | Q4 file from before the asymmetric format | re-export with `--q4` |
| `group size N must divide dim ...; re-export the model` | header `gs` does not fit the shapes | export with default `gs` |
| `irregular layer types` | hybrid checkpoint with non-uniform layers | not supported |
| two sockets slower than one | placement or a missing split | compare with `-N 1`, check `RUNQ_PIN` ([[threads]]) |
| OOM at load | file + KV cache + per-node buffers | lower `-c`, try `-N 1` |

## 10. When the family is not supported

`export_hf_q8.py` maps `model_type` through a fixed dictionary (`llama`, `qwen2`, `qwen3`, `qwen3_moe`; `qwen3_5` has its own branch) and GLM has a separate script. An unknown family needs three pieces of code:

1. **a header block** — the fields the engine cannot derive, written into the 256-byte header or one of its extension arrays ([[models]]);
2. **an exporter branch** — tensor names and permutations, mapped onto the engine layout;
3. **a forward path** — a new `arch` id and the per-layer math, or a variant of an existing family.

Start from the closest family: Qwen3.5 reuses the hybrid fields, GLM reuses the recurrent-state machinery, and the loader treats missing header fields as zero, which is how the oldest files still load. There is no generic graph interpreter; without a forward path the file will load and refuse to run.

## 11. The pipeline in one table

| Step | Command | Output |
|---|---|---|
| build | `make` | `./runq` |
| tokenizer | `scripts/export_tokenizer.py <hf dir> <out>` | `*_tokenizer.bin` (Llama: skip) |
| Q8 | `scripts/export_hf_q8.py <hf dir> <out>` | `*_q80.bin` |
| statistics | `./runq <q8> -z <tok> -m imatrix -i <text> -o <out>` | `*.imx` |
| Q4 | `scripts/export_hf_q8.py <hf dir> <out> --q4 --imatrix <imx>` | `*_q4.bin` |
| verify | `make tests`, `dump_logits` + `ref_logits.py` | top-1, KL |
| run | `./runq <bin> -z <tok> -m chat\|server` | |
| publish | see [[huggingface]] | a Hub repository |

## Related

- [[numallama]] — the engine as a whole
- [[models]] — the v2 header, the five architectures and their layouts
- [[quantization]] — Q8/Q4 formats, the importance matrix, SmoothQuant
- [[pipeline]] — what happens to the file after it loads
- [[huggingface]] — naming, model card and upload of a converted model
- [[benchmarks]] — what the published models measure
