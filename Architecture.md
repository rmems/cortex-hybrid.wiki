# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## What this crate is

A **backend-neutral ANN stage layer** plus a **deterministic CPU `f32` reference backend**, with an optional Candle CPU executor:

```text
AnnStage / AnnTopology / AnnExecutor   (contracts — no concrete Tensor)
        │
        ├── ReferenceExecutor  ──► Tensor / ops / TransformerLM / dense MoeRouter
        ├── CandleExecutor     ──► candle-core / candle-nn (feature = "candle")
        └── snn::SnnBackend adapters (optional neuromod / axon-encoder)
```

## Stage execution flow

```mermaid
flowchart TD
  AnnTopology["AnnTopology"] --> run_topology["run_topology"]
  ExternalBindings["ExternalBindings"] --> run_topology
  AnnExecutor["AnnExecutor"] --> run_topology
  run_topology --> ReferenceExecutor["ReferenceExecutor"]
  run_topology --> CandleExecutor["CandleExecutor<br/>feature candle"]
  ReferenceExecutor --> Tensor["Tensor"]
  ReferenceExecutor --> TransformerLM["TransformerLM"]
  CandleExecutor --> CandleCPU["candle-core / candle-nn<br/>CPU f32 only"]
  MoeRouter["MoeRouter"] --> SpikingMoeRouter["SpikingMoeRouter"]
  SnnBackend["SnnBackend"] --> SpikingMoeRouter
  SnnEncoder["SnnEncoder"] --> SpikingMoeRouter
  SnnDecoder["SnnDecoder"] --> SpikingMoeRouter
```

## Owns

| Area | Detail |
|------|--------|
| Stage contracts | `AnnStage`, `AnnTopology`, `AnnExecutor`, `run_topology`, `StageKind` |
| Reference backend | Dense CPU `f32` via `ReferenceExecutor` + `Tensor` |
| Optional Candle adapter | `adapter::CandleExecutor` behind feature `candle` (RM-1828 / #118) |
| Tensor math | Contiguous row-major f32, fallible `try_*` ops, finite-value policy |
| Transformer | Attention, residual block, decoder LM |
| Dense MoE routing | Gate scores, softmax, deterministic top-k, L2, resample |
| Dequant to f32 | Q8_0, Q5_K, F16 (supported set) |
| Consumer GGUF bridge | mmap access + embedding extraction (transitional until #47) |
| SNN interchange | `SnnBackend` / `SnnEncoder` / `SnnDecoder` + optional crate adapters |

## Does not own

| Area | Owner / note |
|------|----------------|
| Canonical GGUF v3 parse + expert raw extract | [`engram-parser`](https://github.com/rmems/engram-parser) (#8, consume #47 → 0.3.x) |
| Safetensors manifests / MoE discovery | [`engram-parser`](https://github.com/rmems/engram-parser) feature `safetensors` (#9, #32) |
| CUDA / GPU execution | Never — `myelin-accelerator` for specialized hybrid kernels; Candle CUDA/MKL/Metal features stay disabled |
| Autograd | Non-goal |
| Tokenization | Pair with external tokenizer |
| Neuron dynamics | [`neuromod`](https://github.com/rmems/neuromod) (optional adapter) |
| ANN↔SNN placement / orchestration | [`hybrid-fusion`](https://github.com/rmems/hybrid-fusion) (issue 35: not merged here) |
| SAAQ / GPU synapse-source policy | Downstream (`corinth-canal` / `grok-ozempic`); removed from this crate (#65) |
| ModelFamily enum | Removed (#62); architecture is an opaque GGUF string |
| Parallel CPU kernels via `rayon` | Removed unused dep (RM-2099 / `0091748`); kernels are sequential |

## Forbidden as **core** deps

GPU backends (`cust`), frameworks as **default/core** deps (`candle`, `tch`, `ort`), domain orchestration crates, and any **dependency on** `rmems/corinth-canal`. Extraction is a **one-way copy**. Candle is allowed only behind the optional `candle` feature (`candle-core` / `candle-nn` 0.11 with `default-features = false`).

## Provenance

Surgically extracted from a larger hybrid codebase (`corinth-canal` / historical SpikeLMo lineage), then cleaned to pure Rust and repositioned as the ANN stage + reference backend layer (#75).

## Related

- [Stage](Stage)
- [SNN](SNN)
- [Parser Boundary](Parser-Boundary)
- [Ecosystem](Ecosystem)

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0091748` (main)*
