# cortex-hybrid

![A smooth plane of tensor tiles adjoining a patterned field of discrete spikes across a clean interface](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/cortex-tensor?branch=main)
**Backend-neutral ANN stage layer and deterministic `Vec<f32>` reference backend for hybrid ANN/SNN systems.**

**Published:** [0.2.0 on crates.io](https://crates.io/crates/cortex-hybrid/0.2.0) | **Main manifest:** 0.3.0 | **Edition:** 2024 | **MSRV:** 1.97.1 | **License:** MIT OR Apache-2.0

`cortex-hybrid` exposes ANN stage contracts (`AnnStage`, `AnnExecutor`) plus an in-tree reference backend (row-major `Tensor`, transformer blocks, dense MoE). Checkpoint parsing stays in published **engram-parser 0.3.0** (consume [#47](https://github.com/rmems/cortex-hybrid/issues/47) / [#119](https://github.com/rmems/cortex-hybrid/pull/119)); orchestration stays in `hybrid-fusion`.

## Design Goals

- **Reference backend, not a product framework** — `Tensor` is contiguous row-major `Vec<f32>`; stage contracts do not name it
- **No mandatory ML frameworks** — no Candle, Burn, `tch`, or `ort` in default features
- **No GPU kernels here** — specialized hybrid GPU work belongs in `myelin-accelerator`
- **Optional SNN adapters** — `neuromod` and `axon-encoder` features behind `snn` contracts
- **External adapter contract** — `ExternalAdapterMarker` / `AdapterCapabilities` / `HiddenStateBuffer` / `NegotiationDocument` report capabilities without naming an engine (#58 / #74)
- **Optional Candle executor** — `candle` feature → `adapter::CandleExecutor` (CPU f32; #118). `burn` feature is a policy stub with no `burn` dependency (#74)
- **Checkpoint binding only** — GGUF/Safetensors open through engram-parser; no in-tree parser, mmap, or packed dequant in this crate

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, matmul, transformer, router, stage |
| [Project Structure](Project-Structure) | Layout and modules |
| [Architecture](Architecture) | Layers, ownership, stage + load flow |
| [Stage](Stage) | `AnnStage` / `AnnExecutor` / `ReferenceExecutor` / adapter contract / `CandleExecutor` / `BurnAdapter` |
| [Tensor](Tensor) | `Tensor` type and element ops |
| [Tensor Ops](Tensor-Ops) | matmul, norms, mask, embedding, finite policy |
| [Transformer](Transformer) | Attention, block, `TransformerLM` |
| [MoE Router](MoE-Router) | `MoeRouter`, routing modes |
| [SNN](SNN) | `SnnBackend`, adapters, `SpikingMoeRouter` |
| [GGUF Bridge](GGUF-Bridge) | Checkpoint binding over engram-parser |
| [Model Families](Model-Families) | **Retired** — `ModelFamily` removed (#62) |
| [Parser Boundary](Parser-Boundary) | engram-parser 0.3.0 consume (#47 / #119) |
| [Errors](Errors) | `CortexError` / `HybridError` |
| [Sentry](Sentry) | **Retired** — optional Sentry feature removed |
| [CI and Quality](CI-and-Quality) | GHA, Codecov, clippy and rustdoc gates |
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

*Last updated: October 25, 2026*
*Package tip reference: `7718db3` (main)*

## Refresh references

- Wiki updates by Codex (OpenAI).
- [Source revision checked](https://github.com/rmems/cortex-hybrid/tree/aa402d4694926d06893e19b451203ce2f8d16da2).
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/cortex-tensor?branch=main) under the former repository name.
- [Typed stage errors and CPU interchange on main](Stage#typed-stage-errors-on-main).
