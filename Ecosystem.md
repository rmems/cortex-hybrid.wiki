# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Crate | Role relative to cortex-tensor |
|-------|--------------------------------|
| **cortex-tensor** (this) | f32 tensor math, transformer blocks, MoE routing + dequant |
| **[engram-parser](https://github.com/Limen-Neural/engram-parser)** | Canonical GGUF v3 + per-expert raw weights (incoming) |
| **safetensors-parser** (planned) | Safetensors header/manifest/MoE discovery (#9) |
| **[hybrid-fusion](https://github.com/Limen-Neural/hybrid-fusion)** | ANN→SNN orchestration |
| **[neuromod](https://github.com/Limen-Neural/neuromod)** | SNN neuron dynamics (downstream) |
| **corinth-canal** (rmems) | Reference only — one-way copy; no dependency |

Boundary matrix: Linear LIM-9 (Rust runtime/deployment). Tracking: issues #5 (boundary doc), #8 (GGUF), #9 (Safetensors).

SAAQ / Surrogate_Viz consumers use router metadata (`synapse_source`, tensor names) for calibration artifacts — external to this crate.

## Related

- [Architecture](Architecture)
- [Parser Boundary](Parser-Boundary)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `37c5a21` (main)*
