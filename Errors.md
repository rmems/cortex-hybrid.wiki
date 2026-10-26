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
| `AllocationFailed { shape, bytes }` | The shape is representable but the allocator refused the buffer; returned instead of aborting through `handle_alloc_error` ([#143](https://github.com/rmems/cortex-tensor/pull/143), `727970b`) |
| `InvalidConfig` | Config / expert counts |
| `ModelLoad` | Path + reason |
| `UnsupportedFormat` | Quant / arch / tensor layout |
| `MissingTensor` | Named tensor absent |
| `InputLengthMismatch` | Embedding / id length |
| `MoeForward` | Router forward failures |
| `NanRoutingScore` | NaN gate / membrane scores |
| `SnnBackend` / `SnnChannelMismatch` / `SnnNan` / `SnnSpikeOutOfRange` | SNN adapters; `SnnChannelMismatch` is also raised per tick when a backend narrows below `num_experts` ([#145](https://github.com/rmems/cortex-tensor/pull/145)) |
| `SnnInvalidStimulus { channel, value }` | ±Inf gate score or encoded stimulus sample in `SpikingMoeRouter`, raised before the backend ticks; also the mapping of `neuromod::StepError::NonFiniteStimulus` ([#155](https://github.com/rmems/cortex-tensor/pull/155)) |
| `SnnDuplicateSpike` / `SnnReadoutLength` / `SnnInvalidReadout` | Post-step backend/decoder validation in `SpikingMoeRouter` (#130); see [SNN](SNN#validation) |
| `UnsupportedOperation { backend, stage_id, category, detail }` | External adapter refused something its capability report does not cover; `category` is a stable key (`stage_kind`, `dtype`, `device`, `policy`), not a ranking (#74) |
| `InvalidStageId` / `InvalidTopology` / `UnsupportedStage` / `MissingStageParams` / `StageInputArity` / `StageInputKind` / `StageDTypeMismatch` / `MissingStageBinding` / `StageFailed` | Stage layer |
| `StageParamsMismatch { stage_id, expected, got }` / `InvalidStageParams { stage_id, reason }` | Executor params bound for the wrong stage kind, or malformed for the right kind (LayerNorm without bias, RMSNorm with bias) ([#132](https://github.com/rmems/cortex-tensor/pull/132), #97); `CandleExecutor` reports the wrong-kind case the same way since [#146](https://github.com/rmems/cortex-tensor/pull/146) |
| `ConflictingStageBinding { name, reason }` | `ExternalBindings` rebind of a name or stage id, or a bound output for a stage the topology produces (#132, #96/#98) |
| `Io` / `Serde` / `SerdeInputTooLarge` | std / json / bounded fixtures |
| `Msg` | Catch-all string |

`OlmoeForward` was renamed to `MoeForward`. Exhaustive matches on `CortexError` must account for the stage and SNN variants, (breaking, #74) the `UnsupportedOperation` variant, and (breaking, [#130](https://github.com/rmems/cortex-tensor/pull/130)) the three SNN validation variants above, and (breaking, [#132](https://github.com/rmems/cortex-tensor/pull/132) / `1ca9230`) `StageParamsMismatch`, `InvalidStageParams`, and `ConflictingStageBinding`, and ([#143](https://github.com/rmems/cortex-tensor/pull/143)) `AllocationFailed`, and ([#155](https://github.com/rmems/cortex-tensor/pull/155)) `SnnInvalidStimulus`.

---

*Last updated: October 25, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `1ca9230` (main)*
