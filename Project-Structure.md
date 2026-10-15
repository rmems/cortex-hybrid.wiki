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
│   ├── fixtures/
│   └── support/
├── .github/workflows/
│   └── rust.yml
├── codecov.yml
├── rust-toolchain.toml        # 1.98.1
├── Cargo.toml
├── AGENTS.md
└── README.md
```

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Core crate |
| `neuromod` | off | `snn::NeuromodNetwork` over `neuromod` 0.7 |
| `axon-encoder` | off | `snn::AxonEncoder` over `axon-encoder` 0.5 |

## Crate metadata

| Field | Value |
|-------|-------|
| package | `cortex-tensor` |
| lib name | `cortex_tensor` |
| edition | `2024` |
| rust-version | `1.98.1` |
| release profile | `opt-level=3`, fat LTO |

Standalone workspace (`[workspace]` empty) so it detaches from parent workspaces.

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
