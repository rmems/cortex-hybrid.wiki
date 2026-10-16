# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition |
|------|------------|
| **Tensor** | Contiguous row-major `Vec<f32>` + shape; strides recomputed, not stored |
| **AnnStage** / **AnnTopology** / **AnnExecutor** | Backend-neutral ANN stage graph and execution contracts |
| **ReferenceExecutor** | Dense CPU `f32` `AnnExecutor` with bit-parity to `TransformerLM::try_forward` |
| **ExternalAdapterMarker** / **ExternalAdapter** | Adapter contract trait over `AnnExecutor` and its generic-call namespace (#74) |
| **AdapterCapabilities** / **BackendLimitations** | Adapter capability report (stage kinds, dtypes, devices, batch, sequence cache, hidden-state IO) and its explicit refusals |
| **HiddenStateBuffer** | Owned row-major `f32` hidden state crossing an adapter boundary; not a checkpoint or universal wire format |
| **NegotiationDocument** | Sorted string facts projected from `AdapterCapabilities` for an orchestrator to translate; does not rank or place backends |
| **TransformerLM** | Decoder-only stacked blocks + LM head (reference backend) |
| **MoeRouter** | Dense MoE router; binds GGUF/Safetensors via engram-parser + top-k |
| **MappedCheckpoint** | Temporary binding shim over `engram_parser::Checkpoint` (`src/moe/checkpoint.rs`) |
| **RoutingMode** | `StubUniform` / `DenseSim` (default); wire form snake_case |
| **SpikingMoeRouter** | MoE + external `SnnBackend` (replaces removed `SpikingSim`) |
| **SnnBackend** / **SnnEncoder** / **SnnDecoder** | ANN↔SNN interchange traits |
| **EMBEDDING_DIM** | Projector embedding width **2048** for `MoeRouter::forward` |
| **ExtractTokenOptions** | Optional resample / L2 when extracting token rows |
| **GGUF** | Binary weight format (v3); parsed by engram-parser, not this crate |
| **engram-parser** | Published checkpoint parser crate **0.3.0** (consume #47 / #119 done) |
| **HybridError** | Alias of `CortexError` for ported call sites |
| **ModelFamily** | **Removed** (#62); architecture is opaque checkpoint string |
| **SAAQ** | Downstream campaign; synapse-source policy no longer in this crate (#65) |

## See Also

- [Home](Home)
- [Stage](Stage)
- [MoE Router](MoE-Router)
- [SNN](SNN)

---

*Last updated: October 16, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `d125119` (main)*
