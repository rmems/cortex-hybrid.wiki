# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Crate | Role relative to cortex-tensor |
|-------|--------------------------------|
| **cortex-tensor** (this) | ANN stage contracts + deterministic `Vec<f32>` reference backend (tensor, transformer, dense MoE binding, SNN interchange) |
| **[engram-parser](https://github.com/rmems/engram-parser)** 0.3.0 | Canonical GGUF + Safetensors checkpoint substrate; this crate depends with `features = ["safetensors"]` (`mmap` off) — consume [#47](https://github.com/rmems/cortex-tensor/issues/47) / [#119](https://github.com/rmems/cortex-tensor/pull/119) |
| **[hybrid-fusion](https://github.com/rmems/hybrid-fusion)** | ANN↔SNN placement / orchestration (issue 35: not merged here). Not a dependency; it is the intended translator of cortex's `NegotiationDocument` into its own `BackendCapabilities` (that type is on hybrid-fusion main since `cc56669` / hybrid-fusion#52) |
| **[neuromod](https://github.com/rmems/neuromod)** | SNN neuron dynamics; optional `neuromod` feature → `snn::NeuromodNetwork` (dep 0.7) |
| **axon-encoder** | Optional `axon-encoder` feature → `snn::AxonEncoder` |
| **myelin-accelerator** | Specialized hybrid GPU kernels (not this crate) |
| **corinth-canal** (rmems) | Reference only — one-way copy; no dependency; SAAQ / synapse-source policy lives downstream here / `grok-ozempic` |

Tracking: issues #5 (boundary doc), #8 (GGUF), #9 / #32 (Safetensors provider), **#47 closed** (consume engram-parser 0.3.0), **#58 closed** by [#74](https://github.com/rmems/cortex-tensor/pull/74) (external adapter contract; `burn` feature is a policy stub; Candle shipped as feature `candle` in #118 / RM-1828). Topology / tensor-role discovery remains engram-parser v0.4 and is not an acceptance gate for the #119 binding.

## Related

- [Architecture](Architecture)
- [SNN](SNN)
- [Parser Boundary](Parser-Boundary)

---

*Last updated: October 16, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `d125119` (main)*
