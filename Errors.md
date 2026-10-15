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
| `InvalidStageId` / `InvalidTopology` / `UnsupportedStage` / `MissingStageParams` / `StageInputArity` / `StageInputKind` / `StageDTypeMismatch` / `MissingStageBinding` / `StageFailed` | Stage layer |
| `Io` / `Serde` / `SerdeInputTooLarge` | std / json / bounded fixtures |
| `Msg` | Catch-all string |

`OlmoeForward` was renamed to `MoeForward`. Exhaustive matches on `CortexError` must account for the stage and SNN variants.

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
