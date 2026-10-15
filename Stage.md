# ANN Stage Layer

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/stage.rs` — backend-neutral ANN stage-execution contracts (RM-1822, #69) and the dense CPU reference executor.

Public re-exports from the crate root: `AnnStage`, `AnnTopology`, `AnnExecutor`, `ReferenceExecutor`, `StageId`, `StageKind`.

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

Supported stage tags include embedding, attention, layer/RMS norm, dense MLP, add, and readout. **MoE router, MoE expert, and gated MLP** stages are in the vocabulary but are rejected with `CortexError::UnsupportedStage`. Candle/Burn adapters are tracked separately (issue 58), not as core deps.

## Related

- [Architecture](Architecture)
- [Transformer](Transformer)
- [Errors](Errors)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
