# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Install

```toml
[dependencies]
cortex-tensor = { git = "https://github.com/rmems/cortex-tensor", branch = "main" }
```

Optional features:

```toml
# SNN adapters
cortex-tensor = { git = "https://github.com/rmems/cortex-tensor", branch = "main", features = ["neuromod"] }
# or: features = ["axon-encoder"]

# Candle CPU AnnExecutor (RM-1828 / #118) — no CUDA/MKL/Metal
cortex-tensor = { git = "https://github.com/rmems/cortex-tensor", branch = "main", features = ["candle"] }

# Burn slot: structured policy stub, adds no dependency (#74)
cortex-tensor = { git = "https://github.com/rmems/cortex-tensor", branch = "main", features = ["burn"] }
```

```rust
#[cfg(feature = "candle")]
use cortex_tensor::adapter::CandleExecutor;

let exec = CandleExecutor::new(); // backend "candle", CPU f32
```

MSRV: Rust **1.99.0** (same pin as `rust-toolchain.toml`, CI, and `.agents/setup`).

Checkpoint loading pulls published **engram-parser 0.3.0** (`safetensors` feature; `mmap` off) automatically as a dependency of this crate (#119).

## Tensor matmul

Prefer fallible `try_*` APIs in new code; panic-style wrappers remain for pre-1.0 compatibility.

```rust
use cortex_tensor::tensor::ops::try_matmul;
use cortex_tensor::Tensor;

let a = Tensor::try_from_vec(vec![1.0, 2.0, 3.0, 4.0], &[2, 2])?;
let b = Tensor::try_from_vec(vec![1.0, 0.0, 0.0, 1.0], &[2, 2])?;
let c = try_matmul(&a, &b)?;
assert_eq!(c.shape(), &[2, 2]);
```

## Transformer LM

```rust
use cortex_tensor::transformer::{TransformerConfig, TransformerLM};

let model = TransformerLM::try_new(TransformerConfig::tiny())?;
let logits = model.try_forward(&[1u32, 42, 100, 7])?;
// shape: [seq_len, vocab_size]
```

## MoE router

```rust
use cortex_tensor::moe::{ExtractTokenOptions, MoeRouter, RoutingMode};
use cortex_tensor::types::EMBEDDING_DIM;

// Stub (empty path) — no file needed
let mut router = MoeRouter::load_with_mode("", 8, 2, RoutingMode::StubUniform)?;
let out = router.forward(&vec![0.1; EMBEDDING_DIM])?;

// Real GGUF or Safetensors — opened via engram-parser 0.3.0
let mut router = MoeRouter::load_with_mode(
    "path/to/model.gguf", // or .safetensors
    0,  // 0 → use checkpoint expert_count
    0,  // 0 → use expert_used_count
    RoutingMode::DenseSim,
)?;
// Native hidden_size by default; use for_projector_forward when calling forward:
let emb = router.extract_token_embedding_with_options(
    42,
    ExtractTokenOptions::for_projector_forward(),
)?;
let out = router.forward(&emb)?;
```

`forward` expects length **`EMBEDDING_DIM` (2048)**. Token rows support F32/F16/Q8_0/Q5_K/Q6_K (dequantized by engram-parser). IQ3_S / IQ3_XXS return explicit errors.

## Spiking MoE (optional `neuromod`)

```rust
use cortex_tensor::moe::MoeRouter;
use cortex_tensor::snn::{NeuromodNetwork, RateEncoder, SpikingMoeRouter, SpikeCountDecoder};

let router = MoeRouter::load("model.gguf", 0, 2)?;
let backend = NeuromodNetwork::new(/* lif */ 8, /* izh */ 0, /* channels */ 8)?;
let mut hybrid = SpikingMoeRouter::new(router, backend, RateEncoder::default(), SpikeCountDecoder)?;
let out = hybrid.forward(&embedding)?; // or forward_frozen
```

## Build / test

```bash
cargo build
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
```

## Next

- [Stage](Stage)
- [Tensor](Tensor)
- [MoE Router](MoE-Router)
- [SNN](SNN)
- [Parser Boundary](Parser-Boundary)

---

*Last updated: October 16, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `d125119` (main)*
