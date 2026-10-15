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
│   ├── adapter/               # feature = "candle" — CandleExecutor
│   │   ├── mod.rs
│   │   └── candle.rs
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
│       ├── mod.rs             # MoeRouter public API
│       ├── adapter.rs         # opaque architecture metadata + tensor selection
│       ├── checkpoint.rs      # GGUF mmap bridge (transitional)
│       ├── dequant.rs         # Q8_0 / Q5_K / f16
│       ├── gguf.rs            # magic + GGML constants
│       ├── routing.rs         # softmax, top-k, resample
│       ├── tests.rs
│       └── test_fixtures.rs
├── tests/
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
└── README.md
```

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Core crate (no Candle, Burn, `tch`, or `ort`) |
| `neuromod` | off | `snn::NeuromodNetwork` over `neuromod` 0.7 |
| `axon-encoder` | off | `snn::AxonEncoder` over `axon-encoder` 0.5 |
| `candle` | off | `adapter::CandleExecutor` over `candle-core` / `candle-nn` 0.11 (CPU only) |

## Crate metadata

| Field | Value |
|-------|-------|
| package | `cortex-tensor` |
| lib name | `cortex_tensor` |
| edition | `2024` |
| rust-version | `1.99.0` (equal to `rust-toolchain.toml` channel) |
| release profile | `opt-level=3`, fat LTO |

Standalone workspace (`[workspace]` empty) so it detaches from parent workspaces.

Allowed core dependencies: `serde`, `serde_json`, `thiserror`, `rand`, `memmap2`, `half`. Unused `rayon` was removed (RM-2099); re-add only with a deterministic parallel kernel.

### Published package contents

`Cargo.toml` `exclude` drops agent, CI, and dev-only paths from the crates.io package: `/.agents/`, `/.coderabbit.yaml`, `/.github/`, `/.gitignore`, `/AGENTS.md`, `/codecov.yml`, and `/rust-toolchain.toml`. Sources, tests, licenses, README, and CHANGELOG still ship. `rust-toolchain.toml` stays in the git repo so local and CI builds use the pin; dependents see the MSRV through `rust-version`.

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0091748` (main)*
