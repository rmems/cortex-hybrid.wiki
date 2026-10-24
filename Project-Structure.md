# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```text
cortex-tensor/
├── src/
│   ├── lib.rs                 # re-exports Tensor, stage types, CortexError, Result
│   ├── error.rs               # CortexError + HybridError alias
│   ├── types.rs               # EMBEDDING_DIM, ExtractTokenOptions, RoutingMode
│   ├── reference_json.rs      # bounded from_slice_with_limit for untrusted fixtures
│   ├── stage.rs               # AnnStage / AnnExecutor / ReferenceExecutor
│   ├── adapter.rs             # ExternalAdapter contract, AdapterCapabilities, HiddenStateBuffer (always built)
│   ├── adapter/
│   │   ├── candle.rs          # feature = "candle" — CandleExecutor
│   │   └── burn_adapter.rs    # feature = "burn" — BurnAdapter policy stub
│   ├── snn/
│   │   ├── mod.rs             # SnnBackend, SpikingMoeRouter, RateEncoder, …
│   │   ├── neuromod_adapter.rs  # feature = "neuromod"
│   │   ├── axon_adapter.rs      # feature = "axon-encoder"
│   │   └── tests.rs
│   ├── tensor/
│   │   ├── mod.rs             # Tensor (no stored strides)
│   │   ├── finite.rs          # finite-value policy + stable kernels
│   │   └── ops.rs             # try_matmul, norms, mask, embedding
│   ├── transformer/
│   │   ├── attention.rs       # MultiHeadAttention
│   │   ├── block.rs           # FeedForward, TransformerBlock
│   │   ├── model.rs           # TransformerConfig, TransformerLM
│   │   └── mod.rs
│   └── moe/
│       ├── mod.rs             # MoeRouter public API (engram-parser binding)
│       ├── adapter.rs         # opaque architecture metadata + tensor selection
│       ├── checkpoint.rs      # MappedCheckpoint shim over engram-parser 0.3.0
│       ├── routing.rs         # softmax, top-k, resample
│       ├── tests.rs
│       └── test_fixtures.rs
├── compat/
│   └── zip/                   # zip 9.0.3 facade for candle-core 0.11 (yanked 8.6.0)
├── tests/
│   ├── adapter_contract.rs    # #58 adapter contract (+ burn stub test)
│   ├── public_api_compat.rs
│   ├── reference_goldens.rs
│   ├── reference_serde.rs
│   ├── stage_execution.rs
│   ├── candle_executor.rs     # feature = "candle"
│   ├── fixtures/
│   └── support/
├── .github/workflows/
│   └── rust.yml
├── codecov.yml
├── rust-toolchain.toml        # 1.99.0
├── Cargo.toml
├── AGENTS.md
├── CLAUDE.md                  # imports AGENTS.md; Claude-only notes (#135)
└── README.md
```

`src/moe/gguf.rs` and `src/moe/dequant.rs` were **removed** in #119 / RM-1265.

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Core crate + engram-parser 0.3.0 (`safetensors`; no `mmap`) |
| `neuromod` | off | `snn::NeuromodNetwork` over `neuromod` 0.7 |
| `axon-encoder` | off | `snn::AxonEncoder` over `axon-encoder` 0.6 ([#133](https://github.com/rmems/cortex-tensor/pull/133)) |
| `candle` | off | `adapter::CandleExecutor` over `candle-core` / `candle-nn` 0.11 (CPU only) |
| `burn` | off | `stage::BurnAdapter` structured policy stub; adds no dependency |

## Crate metadata

| Field | Value |
|-------|-------|
| package | `cortex-tensor` |
| lib name | `cortex_tensor` |
| edition | `2024` |
| rust-version | `1.99.0` (equal to `rust-toolchain.toml` channel) |
| release profile | none; the `opt-level=3` / fat-LTO profile was removed in [#136](https://github.com/rmems/cortex-tensor/pull/136) (#116) |
| publish | `false` until a release is intended (#136) |
| docs / keywords | `documentation = docs.rs/cortex-tensor`; keywords and `science`/`algorithms` categories (#136) |

Standalone workspace (`[workspace]` empty) so it detaches from parent workspaces.

Allowed core dependencies: `serde`, `serde_json`, `thiserror`, `rand`, and **`engram-parser` 0.3.0** with `features = ["safetensors"]` (`default-features = false`; `mmap` intentionally off). Unused `rayon` was removed earlier (RM-2099). `memmap2` and `half` are gone (#119). Optional feature-gated: `neuromod`, `axon-encoder`, `candle-core` / `candle-nn`.

### Published package contents

`Cargo.toml` uses an `include` allow list, `["src/**", "LICENSE-*", "README.md", "CHANGELOG.md"]` ([#136](https://github.com/rmems/cortex-tensor/pull/136), #116), so agent and CI config, `CLAUDE.md`, `tests/` and fixtures stay out of the package without an exclude list. Cargo adds `Cargo.toml` and `Cargo.lock` itself. `rust-toolchain.toml` stays in the git repo so local and CI builds use the pin; dependents see the MSRV through `rust-version`. The crate is `publish = false` for now.

### Candle zip patch

When this repository is the Cargo root, `[patch.crates-io]` remaps `zip` to `compat/zip` (zip 9.0.3 behind the method names candle-core 0.11 calls) because crates.io yanked zip 8.6.0 on 2026-10-16.

---

*Last updated: October 16, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `d125119` (main)*
