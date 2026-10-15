# Parser Boundary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Coordination issues **#8** (GGUF / engram-parser), **#9 / #32** (Safetensors provider), **#47** (consume published engram-parser **0.3.x** and retire in-tree GGUF).

## Layer ownership

| Layer | Canonical owner | In this crate today |
|-------|-----------------|---------------------|
| GGUF magic + v3 header, KV, tensor directory | **engram-parser** | `moe/checkpoint.rs` (`parse_checkpoint_layout`) — transitional |
| GGML / GGUF value type constants | **engram-parser** | `moe/gguf.rs` — transitional |
| Per-expert **raw** weight extraction | **engram-parser** | not implemented here |
| mmap'd tensor access for router | **cortex-tensor** | `probe_and_map_checkpoint` |
| Dequant to f32 | **cortex-tensor** | `moe/dequant.rs` |
| Routing math + adapter resolution | **cortex-tensor** | `routing.rs`, `adapter.rs` (opaque architecture string; no `ModelFamily`) |

## Freeze policy

Until [#47](https://github.com/rmems/cortex-tensor/issues/47) can consume published engram-parser **0.3.x** checkpoint/tensor APIs:

- **No** new parser paths, dtypes, or GGUF format enhancements in `checkpoint.rs`, `gguf.rs`, or widening dequant dtype set
- Known gaps (BF16, Q6_K, IQ3_*, …) park on engram-parser
- **Do not add Q6_K / IQ3_* dequant in this crate**

The older plan to wrap `parse_checkpoint_layout` around engram-parser **0.2.0** is superseded. Closed [engram-parser#7](https://github.com/rmems/engram-parser/issues/7) was the extraction tracker; engram-parser#45 is closed and is not the consume gate.

## Safetensors (#9 / #32)

Provider is **`engram-parser`** behind the off-by-default `safetensors` cargo feature. Boundary unchanged: cortex-tensor does **not** own that parse surface. **No** dedicated `safetensors-parser` crate. **No** implementation or dependency in cortex-tensor yet.

## Related

- [Architecture](Architecture)
- [Ecosystem](Ecosystem)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
