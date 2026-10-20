# Errors

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/error.rs`

```rust
pub enum CortexError { ... }
pub type HybridError = CortexError; // corinth-canal port alias
pub type Result<T> = std::result::Result<T, CortexError>;
```

| Variant | Domain |
|---------|--------|
| `RankMismatch` / `ShapeMismatch` / `DimMismatch` | Tensor shapes / axes |
| `MatmulDim` | Matmul inner dim |
| `IndexOutOfBounds` | Axis index |
| `TokenIndex` | OOV embedding ids |
| `InvalidEpsilon` / `ZeroWidth` | Norm kernels |
| `SizeOverflow` | Checked numel / stride products |
| `InvalidConfig` | Config / expert counts |
| `ModelLoad` | Path + reason |
| `UnsupportedFormat` | Quant / arch / tensor layout |
| `MissingTensor` | Named tensor absent |
| `InputLengthMismatch` | Embedding / id length |
| `MoeForward` | Router forward failures |
| `NanRoutingScore` | NaN gate / membrane scores |
| `SnnBackend` / `SnnChannelMismatch` / `SnnNan` / `SnnSpikeOutOfRange` | SNN adapters |
| `SnnDuplicateSpike` / `SnnReadoutLength` / `SnnInvalidReadout` | Post-step backend/decoder validation in `SpikingMoeRouter` (#130); see [SNN](SNN#validation) |
| `UnsupportedOperation { backend, stage_id, category, detail }` | External adapter refused something its capability report does not cover; `category` is a stable key (`stage_kind`, `dtype`, `device`, `policy`), not a ranking (#74) |
| `InvalidStageId` / `InvalidTopology` / `UnsupportedStage` / `MissingStageParams` / `StageInputArity` / `StageInputKind` / `StageDTypeMismatch` / `MissingStageBinding` / `StageFailed` | Stage layer |
| `Io` / `Serde` / `SerdeInputTooLarge` | std / json / bounded fixtures |
| `Msg` | Catch-all string |

`OlmoeForward` was renamed to `MoeForward`. Exhaustive matches on `CortexError` must account for the stage and SNN variants, (breaking, #74) the `UnsupportedOperation` variant, and (breaking, [#130](https://github.com/rmems/cortex-tensor/pull/130)) the three SNN validation variants above.

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c44231a` (main)*
