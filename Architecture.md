# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## What this crate is

A **backend-neutral ANN stage layer** plus a **deterministic CPU `f32` reference backend**, with an external-adapter capability contract and an optional Candle CPU executor:

```text
AnnStage / AnnTopology / AnnExecutor   (contracts — no concrete Tensor)
        │
        ├── ReferenceExecutor  ──► Tensor / ops / TransformerLM / dense MoeRouter
        │     └── also ExternalAdapterMarker (HiddenStateBuffer IO, AdapterCapabilities)
        ├── BurnAdapter        ──► policy stub, no burn crate (feature = "burn")
        ├── CandleExecutor     ──► candle-core / candle-nn (feature = "candle"; not an ExternalAdapter)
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

## External adapter capability flow (#74)

```mermaid
flowchart LR
  Adapter["ExternalAdapterMarker<br/>ReferenceExecutor / BurnAdapter"] --> Caps["AdapterCapabilities"]
  Caps --> Req["require_supported<br/>stage kind, dtype, device"]
  Req -->|gap| Err["CortexError::UnsupportedOperation"]
  Req -->|ok| Exec["AnnExecutor::execute"]
  Caps --> Doc["negotiation_document"]
  Doc --> NegDoc["NegotiationDocument"]
  NegDoc -.->|translated by| HF["hybrid-fusion<br/>(not a dependency)"]
  Buf["HiddenStateBuffer"] -->|import_hidden| Tensor2["backend tensor"]
  Tensor2 -->|export_hidden| Buf
```

## Checkpoint load / routing flow (#119)

```mermaid
flowchart LR
  Path["checkpoint path"] --> Open["engram_parser::open_checkpoint"]
  Open --> Map["MappedCheckpoint shim"]
  Map --> Bind["bind_router_weights"]
  Bind --> Gate["BoundGate F32"]
  Bind --> Tok["token embedding payload"]
  Gate --> DenseSim["DenseSim gate scores"]
  Tok --> Extract["extract_token_embedding"]
  DenseSim --> TopK["softmax + top-k"]
  Extract --> Forward["MoeRouter::forward"]
  TopK --> Forward
```

Parsing, layout, and mmap policy stay in **engram-parser 0.3.0**. This crate only binds outermost-first tensors into reference-backend routing.

## Owns

| Area | Detail |
|------|--------|
| Stage contracts | `AnnStage`, `AnnTopology`, `AnnExecutor`, `run_topology`, `StageKind` |
| Reference backend | Dense CPU `f32` via `ReferenceExecutor` + `Tensor` |
| External adapter contract | `ExternalAdapterMarker`, `AdapterCapabilities`, `HiddenStateBuffer`, `NegotiationDocument` in `src/adapter.rs` (#58 / #74) |
| Optional Candle executor | `adapter::CandleExecutor` behind feature `candle` (RM-1828 / #118) |
| Optional Burn slot | `BurnAdapter` policy stub behind feature `burn`; no `burn` dependency (#74) |
| Tensor math | Contiguous row-major f32, fallible `try_*` ops, finite-value policy |
| Transformer | Attention, residual block, decoder LM |
| Dense MoE routing | Gate scores, softmax, deterministic top-k, L2, resample |
| Checkpoint binding | `MappedCheckpoint` shim over engram-parser inventory (`src/moe/checkpoint.rs`) |
| SNN interchange | `SnnBackend` / `SnnEncoder` / `SnnDecoder` + optional crate adapters |

## Does not own

| Area | Owner / note |
|------|----------------|
| GGUF v3 parse + Safetensors manifests | [`engram-parser`](https://github.com/rmems/engram-parser) **0.3.0** (`safetensors` feature; consume #47 / #119) |
| Packed Q8_0 / Q5_K / Q6_K dequant | engram-parser (this crate calls those decoders for token rows) |
| mmap policy | engram-parser `mmap` feature — **not enabled** here |
| Topology / TensorRole discovery | engram-parser **v0.4** track — not required for this binding |
| CUDA / GPU execution | Never — `myelin-accelerator` for specialized hybrid kernels; Candle CUDA/MKL/Metal stay disabled |
| Autograd | Non-goal |
| Tokenization | Pair with external tokenizer |
| Neuron dynamics | [`neuromod`](https://github.com/rmems/neuromod) (optional adapter) |
| ANN↔SNN placement / orchestration | [`hybrid-fusion`](https://github.com/rmems/hybrid-fusion) (issue 35: not merged here) |
| Backend selection / ranking / placement | Not done here; `NegotiationDocument` is input for an orchestrator to translate |
| SAAQ / GPU synapse-source policy | Downstream (`corinth-canal` / `grok-ozempic`); removed from this crate (#65) |
| ModelFamily enum | Removed (#62); architecture is an opaque checkpoint string |
| Parallel CPU kernels via `rayon` | Removed unused dep (RM-2099 / `0091748`); kernels are sequential |
| In-tree GGUF / `memmap2` / `half` | Removed (#119 / RM-1265) |

## Forbidden as **core** deps

GPU backends (`cust`), frameworks as **default/core** deps (`candle`, `burn`, `tch`, `ort`), domain orchestration crates, and any **dependency on** `rmems/corinth-canal`. Extraction is a **one-way copy**. Candle is allowed only behind the optional `candle` feature (`candle-core` / `candle-nn` 0.11 with `default-features = false`). When this package is the Cargo root, `[patch.crates-io]` points `zip` at `compat/zip` (zip 9.0.3 facade) because crates.io yanked zip 8.6.0 that candle-core 0.11 still requires.

## Provenance

Surgically extracted from a larger hybrid codebase (`corinth-canal` / historical SpikeLMo lineage), then cleaned to pure Rust and repositioned as the ANN stage + reference backend layer (#75).

## Related

- [Stage](Stage)
- [SNN](SNN)
- [Parser Boundary](Parser-Boundary)
- [Ecosystem](Ecosystem)

---

*Last updated: October 16, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `d125119` (main)*
