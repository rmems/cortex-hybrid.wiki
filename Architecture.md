# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## What this crate is

A **CPU-first numerical + MoE routing kernel**:

```text
Tensor / ops ──► Transformer blocks / LM
              ──► MoE router (GGUF bridge + gate scores + top-k)
```

## Owns

| Area | Detail |
|------|--------|
| Tensor math | Row-major f32, matmul, norms, mask, embedding |
| Transformer | Attention, residual block, decoder LM |
| MoE routing | Gate scores, softmax, top-k, L2, resample, sim modes |
| Family adapters | OLMoE, Qwen3-MoE, Gemma4, DeepSeek2, Llama-MoE |
| Dequant to f32 | Q8_0, Q5_K, F16 (supported set) |
| Consumer GGUF bridge | mmap access + embedding extraction (transitional) |

## Does not own

| Area | Owner / note |
|------|----------------|
| Canonical GGUF v3 parse + expert raw extract | [`engram-parser`](https://github.com/rmems/engram-parser) (#8) |
| Safetensors manifests / MoE discovery | [`engram-parser`](https://github.com/rmems/engram-parser) feature `safetensors` (#9, #32) |
| CUDA / GPU execution | Never — consume `Tensor` elsewhere |
| Autograd | Non-goal |
| Tokenization | Pair with external tokenizer |
| SNN dynamics | [`neuromod`](https://github.com/rmems/neuromod) |
| ANN→SNN orchestration | [`hybrid-fusion`](https://github.com/rmems/hybrid-fusion) |

## Forbidden deps

GPU backends (`cust`), frameworks (`candle`, `tch`, `ort`), domain orchestration crates, and any **dependency on** `rmems/corinth-canal`. Extraction is a **one-way copy**.

## Provenance

Surgically extracted from a larger hybrid codebase (`corinth-canal` / historical SpikeLMo lineage), then cleaned to pure Rust.

## Related

- [Parser Boundary](Parser-Boundary)
- [Ecosystem](Ecosystem)

---

*Last updated: September 14, 2026*
*Updated by: Cursor agent*
*Package tip reference: `38b9efb` (main) + #32 retarget*
