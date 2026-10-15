# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Crate | Role relative to cortex-tensor |
|-------|--------------------------------|
| **cortex-tensor** (this) | ANN stage contracts + deterministic `Vec<f32>` reference backend (tensor, transformer, dense MoE, SNN interchange) |
| **[engram-parser](https://github.com/rmems/engram-parser)** | Canonical GGUF v3 + per-expert raw weights; Safetensors inspect behind feature `safetensors` |
| **[hybrid-fusion](https://github.com/rmems/hybrid-fusion)** | ANN↔SNN placement / orchestration (issue 35: not merged here) |
| **[neuromod](https://github.com/rmems/neuromod)** | SNN neuron dynamics; optional `neuromod` feature → `snn::NeuromodNetwork` (dep 0.7) |
| **axon-encoder** | Optional `axon-encoder` feature → `snn::AxonEncoder` |
| **myelin-accelerator** | Specialized hybrid GPU kernels (not this crate) |
| **corinth-canal** (rmems) | Reference only — one-way copy; no dependency; SAAQ / synapse-source policy lives downstream here / `grok-ozempic` |

Tracking: issues #5 (boundary doc), #8 (GGUF), #9 / #32 (Safetensors provider), #47 (consume engram-parser 0.3.x), #58 (Burn adapter still open; Candle shipped as feature `candle` in #118 / RM-1828).

## Related

- [Architecture](Architecture)
- [SNN](SNN)
- [Parser Boundary](Parser-Boundary)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0091748` (main)*
