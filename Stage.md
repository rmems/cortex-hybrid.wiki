# ANN Stage Layer

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/stage.rs` — backend-neutral ANN stage-execution contracts (RM-1822, #69) and the dense CPU reference executor. Optional Candle executor: `src/adapter/` (RM-1828, #118).

Public re-exports from the crate root: `AnnStage`, `AnnTopology`, `AnnExecutor`, `ReferenceExecutor`, `StageId`, `StageKind`. With `features = ["candle"]`, `cortex_tensor::adapter` exports `CandleExecutor`, `CandleTensor`, bind weight structs, and `import_hidden_state` / `export_hidden_state`.

## Vocabulary

| Type | Role |
|------|------|
| `StageId` | Validated dotted-path newtype (`[a-z0-9_]+` segments) |
| `StageKind` | What a stage computes: `Embedding`, `Attention`, `Normalization` (`NormKind`), `Mlp` (`MlpKind`), `MoeRouter`, `MoeExpert`, `Add`, `Readout`, `Custom` |
| `StageKindTag` | Fieldless capability tag (separate dense/gated MLP and layer/RMS norm tags) |
| `StageSource` | Input wiring: `External` named ingress or earlier `Stage` |
| `AnnStage` | One stage: id + kind + sources (no tensor data, no serde) |
| `AnnTopology` | Validated, topologically ordered graph of stages; supports `sub_span` |
| `AnnCapabilities` | Which stage kinds and `DType`s a backend can run |
| `AnnExecutor` | Execution trait generic over the backend's tensor type (never names `crate::Tensor`) |
| `ExternalBindings` | Resolves external ingress (tokens or hidden-state tensors) for `run_topology` |
| `run_topology` | Composition driver over an executor + topology |

Descriptors intentionally omit device fields and cross-backend wire formats (deferred to RM-1827).

## ReferenceExecutor

Dense CPU `f32` backend (`backend` id `"reference"`). Reuses the same kernels as `TransformerLM::try_forward`, so a topology from `ReferenceExecutor::from_transformer` reproduces that forward pass bit for bit.

Supported stage tags include embedding, attention, layer/RMS norm, dense MLP, add, and readout. **MoE router, MoE expert, and gated MLP** stages are in the vocabulary but are rejected with `CortexError::UnsupportedStage`.

## CandleExecutor (optional `candle`)

CPU `f32` `AnnExecutor` (`backend` id `"candle"`, module `adapter`, feature `candle`). Stage bodies call Candle's `Embedding`, `Linear`, `LayerNorm`, `RmsNorm`, GELU, `swiglu`, and CPU flash-attention; this crate does not reimplement those kernels. Row-major `f32` hidden state crosses the boundary only through `import_hidden_state` / `export_hidden_state` (and reference-tensor wrappers). Weights are transposed into Candle layout once at bind time. Bind helpers validate shapes before allocation.

Supported tags: embedding, attention, layer/RMS norm, **dense MLP and gated MLP**, add, readout. MoE router, MoE expert, and custom stages return `UnsupportedStage`. CUDA, MKL, and Metal stay disabled (`default-features = false` on `candle-core` / `candle-nn` 0.11). Burn remains an open adapter under issue 58.

Integration tests: `tests/candle_executor.rs`.

## Related

- [Architecture](Architecture)
- [Transformer](Transformer)
- [Errors](Errors)

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0091748` (main)*
