# ANN Stage Layer

![Wiki hero](assets/hero-16x9.jpg)

`src/stage/` — backend-neutral ANN stage-execution contracts (RM-1822, #69) and the dense CPU reference executor. The external-adapter capability contract lives in `src/adapter.rs` (#58, merged in [#74](https://github.com/rmems/cortex-hybrid/pull/74) / `d125119`); the optional Candle executor and Burn policy stub are child modules under `src/adapter/`.

Public re-exports from the crate root: `AnnStage`, `AnnTopology`, `AnnExecutor`, `ReferenceExecutor`, `StageId`, `StageKind`. `cortex_hybrid::stage` also re-exports the adapter contract types (`ExternalAdapter`, `ExternalAdapterMarker`, `AdapterCapabilities`, `BackendLimitations`, `DeviceClass`, `HiddenStateBuffer`, `NegotiationDocument`), plus `BurnAdapter` with `features = ["burn"]`. The `adapter` module is now compiled in every build. With `features = ["candle"]`, `cortex_hybrid::adapter` additionally exports the Candle executor, tensor type, and bind-weight structs.

## Vocabulary

| Type | Role |
|------|------|
| `StageId` | Validated dotted-path newtype (`[a-z0-9_]+` segments) |
| `StageKind` | What a stage computes: `Embedding`, `Attention`, `Normalization` (`NormKind`), `Mlp` (`MlpKind`), `MoeRouter`, `MoeExpert`, `Add`, `Readout`, `Custom` |
| `StageKindTag` | Fieldless capability tag (separate dense/gated MLP and layer/RMS norm tags); `as_str()` / `Display` give stable negotiation tokens (`embedding`, `dense_mlp`, `moe_router`, …) |
| `StageSource` | Input wiring: `External` named ingress or earlier `Stage` |
| `AnnStage` | One stage: id + kind + sources (no tensor data, no serde) |
| `AnnTopology` | Validated, topologically ordered graph of stages; supports `sub_span`. `with_external_stage_deps(stages, deps)` also admits `StageSource::Stage` references to declared ids produced outside the topology (`new` is the empty-deps case; accessor `external_stage_deps()`) |
| `SubSpan` | Slice returned by `sub_span`, with `external_stage_deps` and `external_inputs`; `to_topology()` turns it into a runnable `AnnTopology` without re-wiring (#98) |
| `AnnCapabilities` | Which stage kinds and `DType`s a backend can run (now `PartialEq`/`Eq`) |
| `DType` | `F32` / `F16` / `BF16`; `as_str()` gives `"f32"`, `"f16"`, `"bf16"` |
| `AnnExecutor` | Execution trait generic over the backend's tensor type (never names `crate::Tensor`) |
| `ExternalBindings` | Resolves external ingress for `run_topology`: `with_tokens` / `with_tensor` share one name namespace and return `Result<Self>`, rejecting a rebind with `ConflictingStageBinding` (#96, breaking); `with_stage_output(StageId, &T)` binds an externally computed stage output for a sub-span (#98) |
| `run_topology` | Composition driver over an executor + topology. Before the first `execute` it checks every referenced external name and every declared stage dependency is bound (`MissingStageBinding`) and that no bound output names a stage the topology produces (`ConflictingStageBinding`), so a stateful backend is never left half-advanced. Bound stage outputs are inputs and are not returned |

Descriptors intentionally omit device fields and cross-backend wire formats (deferred to RM-1827).

## ReferenceExecutor

Dense CPU `f32` backend (`backend` id `"reference"`). Reuses the same kernels as `TransformerLM::try_forward`, so a topology from `ReferenceExecutor::from_transformer` reproduces that forward pass bit for bit.

Supported stage tags include embedding, attention, layer/RMS norm, dense MLP, add, and readout. **MoE router, MoE expert, and gated MLP** stages are in the vocabulary but are rejected with `CortexError::UnsupportedStage`.

Parameter checks ([#132](https://github.com/rmems/cortex-hybrid/pull/132), `1ca9230`, issue #97): a stage with no bound params is `MissingStageParams`; params bound for a different stage kind are `StageParamsMismatch { stage_id, expected, got }` (both `StageKindTag` tokens); a LayerNorm without a bias, or an RMSNorm *with* a bias, is `InvalidStageParams` (the RMS bias is rejected, not silently dropped, because the reference RMSNorm has no bias term). Since [#146](https://github.com/rmems/cortex-hybrid/pull/146) (RM-1418, commit `f154a9f`), `CandleExecutor` also returns `StageParamsMismatch { expected, got }` for wrong-kind params; it used to report `MissingStageParams`, so a wiring bug looked like an unbound stage. `ReferenceExecutor::LAYER_NORM_EPS` is public so hand-bound params don't need to hard-code `1e-5`.

### Running a sub-span

```mermaid
flowchart LR
  T["AnnTopology"] -->|"sub_span(start, end)"| S["SubSpan"]
  S -->|"to_topology()"| ST["AnnTopology<br/>with external_stage_deps"]
  B["ExternalBindings<br/>with_stage_output / with_tokens / with_tensor"] --> R["run_topology"]
  ST --> R
  R -->|"preflight: all ingress + deps bound"| X["AnnExecutor::execute per stage"]
```

`ReferenceExecutor` implements `ExternalAdapterMarker`. Its adapter report is CPU-only, unbatched, with no sequence cache and `hidden_state_io: true`; it lists `F16`/`BF16`, `Cuda`/`Metal`, and every unsupported stage tag as explicit refusals. Inherent `ReferenceExecutor::export_hidden(&Tensor)` and `import_hidden(&HiddenStateBuffer)` copy row-major `f32`; import rejects a non-`f32` buffer with `StageDTypeMismatch` and an element-count/shape mismatch with `StageFailed`. An imported buffer can feed `run_topology` without re-embedding.

## External adapter contract (`src/adapter.rs`)

Core types here never name Candle, Burn, or any engine's tensor or device type.

| Type | Role |
|------|------|
| `ExternalAdapterMarker` | Trait over `AnnExecutor`: `adapter_capabilities()`, `export_hidden(&Self::Tensor)`, `import_hidden(&HiddenStateBuffer)` |
| `ExternalAdapter` | Unit struct namespace for generic calls (`capabilities`, `execute`, `export_hidden`, `import_hidden`) without naming an engine |
| `AdapterCapabilities` | `ann: AnnCapabilities` + `devices`, `batch`, `sequence_cache`, `hidden_state_io`, `limitations` |
| `BackendLimitations` | Explicit refusals: `unsupported_tags`, `unsupported_dtypes`, `unsupported_devices`, plus `notes` |
| `DeviceClass` | `Cpu`, `Cuda`, `Metal` (non-exhaustive). A reported fact only; this crate ships no CUDA or Metal kernels |
| `HiddenStateBuffer` | Owned row-major `data: Vec<f32>`, `shape`, `dtype`. The conversion boundary, not a checkpoint or universal tensor wire |
| `NegotiationDocument` | Sorted string facts (`stage_kinds`, `dtypes`, `devices`, flags, `stage_kind:`/`dtype:`/`device:`-prefixed refusals, notes) for an orchestrator to translate |

`AdapterCapabilities::require_supported(stage_id, kind, dtype, device)` checks stage kind, then dtype, then device. Anything not advertised is rejected with `CortexError::UnsupportedOperation`, whether it sits in the explicit refusal lists (detail "is not supported") or was never listed ("is not advertised"). `negotiation_document()` is a pure projection and appends a note that it does not place or rank backends. The free function `adapter::require_supported_dtype` checks a tensor's reported dtype against `AnnCapabilities`.

This crate does not select, rank, or place backends; that stays with `hybrid-fusion`.

### BurnAdapter (optional `burn`)

`features = ["burn"]` adds `BurnAdapter` (constructor `BurnAdapter::unavailable()`, backend `"burn"`) with stand-in tensor `BurnTensorView`. It does **not** depend on the `burn` crate. It advertises nothing, lists every stage tag, dtype, and device as refused, returns `UnsupportedOperation` (category `policy`) from hidden-state import/export, and `UnsupportedStage` from `execute`. Per `Cargo.toml`, burn 0.21's `rust-version` 1.92 is compatible with the 1.99.0 pin, so leaving the dependency out is policy, not a toolchain gap.

## CandleExecutor (optional `candle`)

CPU `f32` `AnnExecutor` (`backend` id `"candle"`, module `adapter`, feature `candle`). It is **not** an `ExternalAdapterMarker`: values cross it through its own `HiddenState` type, not `HiddenStateBuffer`. Stage bodies call Candle's `Embedding`, `Linear`, `LayerNorm`, `RmsNorm`, GELU, `swiglu`, and CPU flash-attention; this crate does not reimplement those kernels. Row-major `f32` values cross the boundary through `import_hidden_state` / `export_hidden_state` (and reference-tensor wrappers). Weights are transposed into Candle layout once at bind time. Bind helpers validate shapes before allocation.

Supported tags: embedding, attention, layer/RMS norm, **dense MLP and gated MLP**, add, readout. MoE router, MoE expert, and custom stages return `UnsupportedStage`. CUDA, MKL, and Metal stay disabled (`default-features = false` on `candle-core` / `candle-nn` 0.11).

Integration tests: `tests/candle_executor.rs` (Candle) and `tests/adapter_contract.rs` (adapter contract, plus the `burn` stub test).

## Related

- [Architecture](Architecture)
- [Transformer](Transformer)
- [Errors](Errors)

---

*Last updated: October 21, 2026*
*Package tip reference: `1ca9230` (main)*

## Typed stage errors on main

Match `UnsupportedStage.kind` and `StageParamsMismatch.expected` and `got` as `StageKindTag` values. `StageDTypeMismatch.expected` is a list of `DType` values and `got` is `ReportedDType`, which represents either a shared stage dtype or a backend-native dtype. `run_topology` preflights supported stage kinds and ingress dtypes before calling the executor. Unscoped execution failures receive stage context.

## Portable CPU hidden state on main

`ReferenceExecutor::export_hidden` produces an owned `HiddenStateBuffer` for contiguous row-major CPU `f32`. Use `cpu_f32_meta` to validate shape, dtype, and payload length before reading the metadata. `ReferenceExecutor::import_hidden` accepts the validated copy. The round-trip tests check exact floating-point bit patterns, including signed zero. The typed errors and this copy contract are documented for the pinned main revision.

[Stage executor](https://github.com/rmems/cortex-hybrid/blob/aa402d4694926d06893e19b451203ce2f8d16da2/src/stage/exec.rs) | [Interchange tests](https://github.com/rmems/cortex-hybrid/blob/aa402d4694926d06893e19b451203ce2f8d16da2/tests/hidden_state_interchange.rs) | [Changelog](https://github.com/rmems/cortex-hybrid/blob/aa402d4694926d06893e19b451203ce2f8d16da2/CHANGELOG.md)
