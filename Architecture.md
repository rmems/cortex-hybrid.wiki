# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## What this crate is

A **backend-neutral ANN stage layer** plus a **deterministic CPU `f32` reference backend**:

```text
AnnStage / AnnTopology / AnnExecutor   (contracts — no concrete Tensor)
        │
        ▼
ReferenceExecutor  ──► Tensor / ops / TransformerLM / dense MoeRouter
        │
        └── snn::SnnBackend adapters (optional neuromod / axon-encoder)
```

## Stage execution flow

```mermaid
flowchart TD
  AnnTopology["AnnTopology"] --> run_topology["run_topology"]
  ExternalBindings["ExternalBindings"] --> run_topology
  AnnExecutor["AnnExecutor"] --> run_topology
  run_topology --> ReferenceExecutor["ReferenceExecutor"]
  ReferenceExecutor --> Tensor["Tensor"]
  ReferenceExecutor --> TransformerLM["TransformerLM"]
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
| CUDA / GPU execution | Never — `myelin-accelerator` for specialized hybrid kernels |
| Autograd | Non-goal |
| Tokenization | Pair with external tokenizer |
| Neuron dynamics | [`neuromod`](https://github.com/rmems/neuromod) (optional adapter) |
| ANN↔SNN placement / orchestration | [`hybrid-fusion`](https://github.com/rmems/hybrid-fusion) (issue 35: not merged here) |
| SAAQ / GPU synapse-source policy | Downstream (`corinth-canal` / `grok-ozempic`); removed from this crate (#65) |
| ModelFamily enum | Removed (#62); architecture is an opaque GGUF string |

## Forbidden deps

GPU backends (`cust`), frameworks as core deps (`candle`, `tch`, `ort`), domain orchestration crates, and any **dependency on** `rmems/corinth-canal`. Extraction is a **one-way copy**.

## Provenance

Surgically extracted from a larger hybrid codebase (`corinth-canal` / historical SpikeLMo lineage), then cleaned to pure Rust and repositioned as the ANN stage + reference backend layer (#75).

## Related

- [Stage](Stage)
- [SNN](SNN)
- [Parser Boundary](Parser-Boundary)
- [Ecosystem](Ecosystem)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
