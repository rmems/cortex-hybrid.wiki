# cortex-tensor

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/cortex-tensor?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Pure-Rust tensor, transformer, and Mixture-of-Experts building blocks.**

**Version:** 0.1.0 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

`cortex-tensor` is a minimal, framework-free numerical kernel for transformer LMs and MoE routing. Extracted from `corinth-canal` and stripped of GPU/CUDA/Julia/SNN orchestration so it can stand alone as reusable open-source math.

## Design Goals

- **Zero GPU coupling** — no `cust`, no pinned-host registration, no CUDA features
- **Zero ML frameworks** — no `candle`, `tch`, or `ort`; tensors are row-major `Vec<f32>`
- **Small deps** — `serde`, `serde_json`, `thiserror`, `rand`, `rayon`, `memmap2`, `half` (+ optional `sentry`)
- **Inference-ready MoE** — GGUF bridge with family-aware adapters (OLMoE, Qwen3-MoE, Gemma-4, DeepSeek-2, Llama-MoE)

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, matmul, transformer, router |
| [Project Structure](Project-Structure) | Layout and modules |
| [Architecture](Architecture) | Layers, ownership, non-goals |
| [Tensor](Tensor) | `Tensor` type and element ops |
| [Tensor Ops](Tensor-Ops) | matmul, norms, mask, embedding |
| [Transformer](Transformer) | Attention, block, `TransformerLM` |
| [MoE Router](MoE-Router) | `OlmoeRouter`, routing modes |
| [GGUF Bridge](GGUF-Bridge) | Checkpoint, dequant, quant types |
| [Model Families](Model-Families) | Adapters and synapse sources |
| [Parser Boundary](Parser-Boundary) | engram-parser (GGUF + `safetensors` feature) |
| [Errors](Errors) | `CortexError` / `HybridError` |
| [Sentry](Sentry) | Optional monitoring feature |
| [CI and Quality](CI-and-Quality) | GHA, Azure, Codecov, Qodana, Snyk |
| [Testing](Testing) | Unit tests and env hooks |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Quick Commands

```bash
cargo build
cargo test
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 14, 2026*
*Updated by: Cursor agent*
*Package tip reference: `38b9efb` (main) + #32 retarget*
