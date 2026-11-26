---
aliases:
- numallama huggingface
- publish numallama model
- numallama model card
tags:
  - inference
  - huggingface
  - publishing
  - model-card
  - numallama
  - licensing
---

# Publishing to Hugging Face: what a numallama repository contains
> one repository per model: the quantized files, the tokenizer, the original license, and a card whose commands actually run

A converted file is only useful to someone else if they can find it, know which file to download, and run it without guessing. The project publishes one repository per model under `huggingface.co/miloserdev`, named `<Original>-numallama`. The conventions below are what the existing cards follow; the file itself is produced by the pipeline in [[convert]].

## 1. What is already published

| Repository | Files | License |
|---|---|---|
| [Qwen3-30B-A3B-Instruct-2507-numallama](https://huggingface.co/miloserdev/Qwen3-30B-A3B-Instruct-2507-numallama) | Q4 19 GB, Q8 32 GB | Apache 2.0 |
| [Qwen3.8-27B-numallama](https://huggingface.co/miloserdev/Qwen3.8-27B-numallama) | Q4 18 GB, Q8 29 GB | Apache 2.0 |
| [Qwen2.5-7B-Instruct-numallama](https://huggingface.co/miloserdev/Qwen2.5-7B-Instruct-numallama) | Q8 8 GB | Apache 2.0 |
| [Qwen2.5-3B-Instruct-numallama](https://huggingface.co/miloserdev/Qwen2.5-3B-Instruct-numallama) | Q4 2.1 GB, Q8 3.3 GB | Qwen Research (non-commercial) |
| [Llama-3.1-8B-Instruct-numallama](https://huggingface.co/miloserdev/Llama-3.1-8B-Instruct-numallama) | Q4 5.5 GB, Q8 8.5 GB | Llama 3.1 Community License |
| [Llama-3.2-3B-Instruct-numallama](https://huggingface.co/miloserdev/Llama-3.2-3B-Instruct-numallama) | Q4 2.2 GB, Q8 3.4 GB | Llama 3.2 Community License |
| [Llama-3.2-1B-Instruct-numallama](https://huggingface.co/miloserdev/Llama-3.2-1B-Instruct-numallama) | Q8 1.3 GB | Llama 3.2 Community License |

Abliterated versions (refusals removed by their authors, same license as the original) follow the same pattern: [Qwen3-30B-A3B-Instruct-2507](https://huggingface.co/miloserdev/Qwen3-30B-A3B-Instruct-2507-abliterated-numallama), [Qwen3.8-27B](https://huggingface.co/miloserdev/Qwen3.8-27B-abliterated-numallama), [Qwen2.5-7B-Instruct](https://huggingface.co/miloserdev/Qwen2.5-7B-Instruct-abliterated-numallama), [Llama-3.1-8B-Instruct](https://huggingface.co/miloserdev/Llama-3.1-8B-Instruct-abliterated-numallama), [Llama-3.2-3B-Instruct](https://huggingface.co/miloserdev/Llama-3.2-3B-Instruct-abliterated-numallama).

Each repository holds the Q4 and/or Q8 file, `tokenizer.bin`, the license of the original model and a card with the exact commands and the measured speed. The files are numallama's own format, **not GGUF**: they do not load in llama.cpp, Ollama, LM Studio or transformers. Every card says so in bold, because the first thing a llama.cpp user tries is to load them.

## 2. The layout of one repository

```
Qwen3-30B-A3B-Instruct-2507-numallama/
├── qwen3-30b-a3b-instruct-2507-q4.bin   19.4 GB
├── qwen3-30b-a3b-instruct-2507-q8.bin   32.4 GB
├── tokenizer.bin                         2.2 MB
├── LICENSE                                    ← the text of the original license
└── README.md                                  ← the model card
```

- **File names** are lowercase and hyphenated, with a `-q4` or `-q8` suffix. The model part is the repository name without `-numallama`. The card's commands must use exactly these names.
- **Both quantizations** are published when both were exported: Q4 is the fast and small one, Q8 the closer one. A repository with only one file is fine; the card just lists one row.
- **`tokenizer.bin`** for every family except Llama 3, whose tokenizer is built in. The published Llama repositories ship it anyway and pass `-z`, so the copy-pasted command works without knowing that detail.
- **`LICENSE`** is the license of the original model — Apache 2.0, the Qwen Research license, the Llama Community License — not the MIT license of the engine. The engine license covers the code, not the weights ([[numallama]]).
- **`README.md`** is the model card described below. The Hub renders it as the repository page.

Do not upload the Hugging Face checkpoint (`config.json`, the safetensors shards): the engine never reads them, and they double the repository size. The `.imx` importance file and the calibration text are intermediate artifacts and are not part of a release.

Repository names keep the original model's capitalization and hyphens: `<Original>-numallama`; an abliterated conversion is `<Original>-abliterated-numallama`. The suffix is the only thing a user has to recognize.

## 3. Before uploading

1. **Export both quants and the tokenizer** — §2–§7 of [[convert]] — and keep the calibration file you used.
2. **Verify** with `dump_logits` + `ref_logits.py` and the batch checks. Record the top-1 agreement and KL; the card does not have to show them, but you need to know the file is right ([[convert]] §8).
3. **Measure decode speed** on the machine you will name in the card footnote. One number per file, single chat, both sockets. The published cards use medians of a few runs; the benchmark methodology is in [[benchmarks]].
4. **Record the sizes** with `ls -lh` after the export; the Q4/Q8 sizes on the card are the actual file sizes.
5. **Read the original license.** It decides the `license` field, whether the weights may be redistributed at all, and what notice the card must carry.

## 4. The model card: metadata

The Hub reads a YAML block at the top of `README.md`. The published cards use this exact set:

```yaml
---
license: apache-2.0
base_model:
- Qwen/Qwen3-30B-A3B-Instruct-2507
base_model_relation: quantized
pipeline_tag: text-generation
library_name: numallama
tags:
- numallama
- cpu
- arm64
- aarch64
- numa
- text-generation
---
```

- `license` is the original's. For Meta models it is `llama3.1` or `llama3.2`; for Qwen3 and Qwen3.8 it is `apache-2.0`; for Qwen2.5-3B it is the Qwen Research license; GLM-5.3-Flash is MIT.
- `base_model` plus `base_model_relation: quantized` produce the "quantized from" link on the Hub and put the repository in the original's family.
- `pipeline_tag: text-generation` is correct even for GLM, whose original is image-text-to-text: only the text model is converted.
- `library_name: numallama` marks the runtime. It is a label, not a Python library, so no `AutoModel` will load the file.
- The six `tags` are the same on every card; they are how the family is found by tag search.

If the card is for a Llama model, add the `**Built with Llama**` notice to the body and keep `license: llama3.1` / `llama3.2` in the YAML.

## 5. The model card: body

The body has five blocks, in this order. The [Qwen3-30B card](https://huggingface.co/miloserdev/Qwen3-30B-A3B-Instruct-2507-numallama) is the reference example.

**Title and description.** The repository name as `#`, then one paragraph: the original model linked, what numallama is (a C engine for CPU servers, NUMA-aware across sockets), and what makes this model interesting (MoE, hybrid, dense). Follow it with the warning:

```markdown
> **These files are not GGUF.** They run only with numallama (they do not work
> with llama.cpp, Ollama, LM Studio or transformers).
```

**Files table.** One row per file, Q4 first, plus the tokenizer:

```markdown
| File | Weights | Size | Decode speed* |
|---|---|---:|---:|
| `qwen3-30b-a3b-instruct-2507-q4.bin` | Q4 | 19.4 GB | <tok/s> |
| `qwen3-30b-a3b-instruct-2507-q8.bin` | Q8 | 32.4 GB | <tok/s> |
| `tokenizer.bin` | tokenizer | 2.2 MB | |
```

Then two sentences on the formats — Q4 is asymmetric 4-bit, groups of 32 with fp16 scale and minimum, quantized with an importance matrix on English, Russian, Chinese and code text; Q8 is int8 with per-group scales — and the trade-off: Q4 is faster and smaller, Q8 is closer to the original. Footnote the speed:

```markdown
\* tokens/s for a single chat, measured on <machine>, both sockets.
Other machines will differ.
```

**Run block.** Clone, build, download, chat, server. This is the block users copy, so it must be exact:

```bash
git clone https://github.com/miloserdev/numallama && cd numallama && make
pip install huggingface_hub
hf download <user>/Qwen3-30B-A3B-Instruct-2507-numallama --local-dir models/Qwen3-30B-A3B-Instruct-2507-numallama

# chat in the terminal
./runq models/Qwen3-30B-A3B-Instruct-2507-numallama/qwen3-30b-a3b-instruct-2507-q4.bin \
    -z models/Qwen3-30B-A3B-Instruct-2507-numallama/tokenizer.bin -m chat

# or an OpenAI-compatible server on http://127.0.0.1:8080/v1
./runq models/Qwen3-30B-A3B-Instruct-2507-numallama/qwen3-30b-a3b-instruct-2507-q4.bin \
    -z models/Qwen3-30B-A3B-Instruct-2507-numallama/tokenizer.bin -m server -P 8080
```

Add a line about the target: Linux, optimized for ARM64 with NEON dot product (Ampere Altra, Graviton, other Neoverse cores); other CPUs run portable C. Point to the [numallama README](https://github.com/miloserdev/numallama#readme) for the full option list.

**License block.** The copyright line, a link to `LICENSE`, and for Llama the Acceptable Use Policy link. Finish with:

```markdown
Original model: [Qwen/Qwen3-30B-A3B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-30B-A3B-Instruct-2507).
Conversion: numallama.
```

The Llama card is the same structure with **Built with Llama** under the title and the Llama 3.x Community License text in the license block.

## 6. Upload

```bash
pip install -U huggingface_hub
hf auth login
hf upload <user>/Qwen3-30B-A3B-Instruct-2507-numallama ./publish .
```

- `hf` is the CLI of current `huggingface_hub`. If the command is not found, the installed release is older; upgrading provides it.
- `hf auth login` stores a token, either through the browser flow or with `--token $HF_TOKEN`.
- `hf upload <repo_id> <local_path> <path_in_repo>` uploads a folder. The third argument `.` places the files at the repository root. **The repository is created automatically if it does not exist** — no separate create step is required.
- Re-running the command uploads only the files that changed. `--delete="*"` additionally removes remote files that are absent locally; use it when replacing a broken file, not as a default, because it will also delete anything you added through the web UI.
- The CLI handles the large-file storage (Xet/LFS) itself. For 19–32 GB files it is the reliable path; the web UI is not.

If the repository should be private until the card is ready:

```bash
hf repos create <user>/Qwen3-30B-A3B-Instruct-2507-numallama --private
```

and upload into it; visibility is changed later in the repository settings.

`./publish` is the staging folder with exactly the five files from §2. Keeping it separate from the working directory makes it obvious what goes out: no calibration text, no imatrix, no original shards.

## 7. Verify from a clean directory

A card bug is almost always a path bug. Test the card the way a user will read it:

```bash
mkdir -p /tmp/numallama-check && cd /tmp/numallama-check
git clone https://github.com/miloserdev/numallama && cd numallama && make
pip install huggingface_hub
hf download <user>/Qwen3-30B-A3B-Instruct-2507-numallama \
    --local-dir models/Qwen3-30B-A3B-Instruct-2507-numallama
./runq models/Qwen3-30B-A3B-Instruct-2507-numallama/qwen3-30b-a3b-instruct-2507-q4.bin \
    -z models/Qwen3-30B-A3B-Instruct-2507-numallama/tokenizer.bin -m chat
```

Then check the repository page: the YAML renders (no `---` visible as text), the files tab shows the expected sizes, the bold "not GGUF" warning is above the fold, and every command in the card uses the file names that actually exist. If the card lists a speed, make sure the footnote says on which machine it was measured.

## 8. Licenses and attribution

| Original | Card `license` | What the card must carry |
|---|---|---|
| Llama 3.1 / 3.2 | `llama3.1` / `llama3.2` | "Built with Llama", the Community License text, the Acceptable Use Policy link |
| Qwen3, Qwen3.8 | `apache-2.0` | the Apache text, the original model link |
| Qwen2.5-3B | Qwen Research | the non-commercial terms, the original model link |
| Qwen2.5-7B | `apache-2.0` | the Apache text |
| GLM-5.3-Flash | `mit` | the MIT text |

- The engine is MIT; the weights keep the license of the checkpoint they came from. A conversion does not relicense anything.
- An abliterated model is the modifier's variant: keep the original license, say which model it is, and name the variant in the repository name. The published abliterated cards follow the same structure as the originals.
- If the original license does not allow redistribution, there is nothing to publish: keep the conversion script and the calibration recipe, not the weights.

## 9. Release checklist

| Check | Done when |
|---|---|
| files | Q4 and/or Q8, `tokenizer.bin`, `LICENSE`, `README.md` in one staging folder |
| correctness | `dump_logits` + reference agree; `check_batch` passes ([[convert]]) |
| sizes | every row of the Files table matches `ls -lh` |
| speed | measured on the machine named in the footnote |
| card | YAML parses; the "not GGUF" warning is present; commands use the real names |
| upload | `hf upload` finished; the Hub page renders and lists the files |
| clean test | download into an empty directory and run the card's chat command |

The result is a repository that answers the three questions a reader has — what is this, which file do I download, how do I run it — without leaving the page.

## Related

- [[numallama]] — the engine as a whole
- [[convert]] — producing the Q8/Q4 files, the tokenizer and the importance matrix
- [[models]] — what the five architectures contain and what is not exported
- [[quantization]] — what the Q4/Q8 labels on the card mean
- [[benchmarks]] — the measurement methodology behind the speed column
