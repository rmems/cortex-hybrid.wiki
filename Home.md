# cortex-tensor

![Banner](images/banner.jpg)


[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/cortex-tensor?branch=main)
**Backend-neutral ANN stage layer and deterministic `Vec<f32>` reference backend for hybrid ANN/SNN systems.**

**Version:** 0.1.0 | **Edition:** 2024 | **MSRV:** 1.99.0 | **License:** MIT OR Apache-2.0

`cortex-tensor` exposes ANN stage contracts (`AnnStage`, `AnnExecutor`) plus an in-tree reference backend (row-major `Tensor`, transformer blocks, dense MoE). Checkpoint parsing stays in `engram-parser`; orchestration stays in `hybrid-fusion`.

## Design Goals

- **Reference backend, not a product framework** — `Tensor` is contiguous row-major `Vec<f32>`; stage contracts do not name it
- **No mandatory ML frameworks** — no Candle, Burn, `tch`, or `ort` in default features
- **No GPU kernels here** — specialized hybrid GPU work belongs in `myelin-accelerator`
- **Optional SNN adapters** — `neuromod` and `axon-encoder` features behind `snn` contracts
- **Optional Candle executor** — `candle` feature → `adapter::CandleExecutor` (CPU f32; #118). Burn still tracked on issue 58

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, matmul, transformer, router, stage |
| [Project Structure](Project-Structure) | Layout and modules |
| [Architecture](Architecture) | Layers, ownership, stage flow |
| [Stage](Stage) | `AnnStage` / `AnnExecutor` / `ReferenceExecutor` / `CandleExecutor` |
| [Tensor](Tensor) | `Tensor` type and element ops |
| [Tensor Ops](Tensor-Ops) | matmul, norms, mask, embedding, finite policy |
| [Transformer](Transformer) | Attention, block, `TransformerLM` |
| [MoE Router](MoE-Router) | `MoeRouter`, routing modes |
| [SNN](SNN) | `SnnBackend`, adapters, `SpikingMoeRouter` |
| [GGUF Bridge](GGUF-Bridge) | Checkpoint, dequant, quant types |
| [Model Families](Model-Families) | **Retired** — `ModelFamily` removed (#62) |
| [Parser Boundary](Parser-Boundary) | engram-parser (GGUF + `safetensors` feature) |
| [Errors](Errors) | `CortexError` / `HybridError` |
| [Sentry](Sentry) | **Retired** — optional Sentry feature removed |
| [CI and Quality](CI-and-Quality) | GHA, Codecov, Snyk |
| [Testing](Testing) | Unit, goldens, stage, SNN |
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

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0091748` (main)*
