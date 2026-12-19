# Qwen3 Support Report in `huggingface/candle` (`candle-transformers`)

Based on the checklist in [docs/6.md](file:///c:/Users/warat/Documents/project/claude-code/project/rust-candle/cloud-pc/docs/6.md), here are the findings from checking **Docs.rs** and **GitHub (`huggingface/candle`)**.

---

## 1. Docs.rs (`candle-transformers` Latest)

Both unquantized and quantized Qwen3 modules are published under `candle_transformers::models`:

* **Unquantized / Safetensors:**
  * `qwen3` ([docs.rs/.../models/qwen3/](https://docs.rs/candle-transformers/latest/candle_transformers/models/qwen3/))
  * `qwen3_moe`
  * `qwen3_vl`
* **Quantized / GGUF:**
  * `quantized_qwen3` ([docs.rs/.../models/quantized_qwen3/](https://docs.rs/candle-transformers/latest/candle_transformers/models/quantized_qwen3/))
  * `quantized_qwen3_moe`

---

## 2. GitHub (`huggingface/candle`)

### Model Implementations (`candle-transformers/src/models/`)
* `candle-transformers/src/models/qwen3.rs` and `qwen3_vl.rs` (along with quantized counterparts) are present in the main repository.

### Examples (`candle-examples/examples/`)
* Currently, the primary quantized Qwen example in `candle-examples/examples/` is `quantized-qwen2-instruct` (`main.rs`), which demonstrates GGUF loading and inference flags (`--release`, `--features metal`, `--features cuda`, `--prompt`).

### Relevant Issues & Known Limitations
* **Out-of-Memory (CUDA):** [Issue #2950](https://github.com/huggingface/candle/issues/2950) — `quantized_qwen3` `CUDA_ERROR_OUT_OF_MEMORY` regardless of model size.
* **Generation / Stop Condition:** [Issue #3167](https://github.com/huggingface/candle/issues/3167) — `Qwen 3-1.7b` generation loop / stop condition behavior.
* **Vision-Language (`qwen3_vl`):** [Issue #3133](https://github.com/huggingface/candle/issues/3133) — Requests and discussion around usage examples for `qwen3_vl`.
* **Newer Variants & Extensions:**
  * [Issue #3393](https://github.com/huggingface/candle/issues/3393) — Qwen3.5 support (GatedDeltaNet layers).
  * [Issue #3514](https://github.com/huggingface/candle/issues/3514) — Qwen3.5/3.6 35B-A3B port + fused performance kernels.
  * [Issue #3345](https://github.com/huggingface/candle/issues/3345) — Qwen3-ASR support.
  * [Issue #3323](https://github.com/huggingface/candle/issues/3323) — Qwen3-TTS support.

---

## 3. Summary
`candle-transformers` officially includes `qwen3`, `qwen3_moe`, `qwen3_vl`, `quantized_qwen3`, and `quantized_qwen3_moe` on Docs.rs and in `huggingface/candle`. When testing GGUF or small checkpoints (e.g., Qwen3-1.7B), watch out for stop-token handling (#3167) and CUDA memory behavior (#2950).
