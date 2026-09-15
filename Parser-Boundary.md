# Parser Boundary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Coordination issues **#8** (GGUF / engram-parser), **#9 / #32** (Safetensors provider), **#47** (consume engram-parser 0.2.0).

## Layer ownership

| Layer | Canonical owner | In this crate today |
|-------|-----------------|---------------------|
| GGUF magic + v3 header, KV, tensor directory | **engram-parser** | `moe/checkpoint.rs` (`parse_checkpoint_layout`) — transitional |
| GGML / GGUF value type constants | **engram-parser** | `moe/gguf.rs` — transitional |
| Per-expert **raw** weight extraction | **engram-parser** | not implemented here |
| mmap'd tensor access for router | **cortex-tensor** | `probe_and_map_checkpoint` |
| Dequant to f32 | **cortex-tensor** | `moe/dequant.rs` |
| Routing math + family adapters | **cortex-tensor** | `routing.rs`, `adapter.rs` |

## Freeze policy

Until [#47](https://github.com/rmems/cortex-tensor/issues/47) can wrap `parse_checkpoint_layout` around engram-parser 0.2.0 (blocked on [engram-parser#45](https://github.com/rmems/engram-parser/issues/45), mmap + K-quant):

- **No** new parser paths, dtypes, or GGUF format enhancements in `checkpoint.rs`, `gguf.rs`, or widening dequant dtype set
- Known gaps (BF16, Q6_K, IQ3_*, `ggml_type_label`, wire-type-31 ≠ IQ3_M discipline) park on engram-parser
- **Do not add Q6_K / IQ3_* dequant in this crate**
- Planning tracked with Linear LIM-88 under LIM-9

Closed [engram-parser#7](https://github.com/rmems/engram-parser/issues/7) was the extraction tracker (duplicate, 2026-07-26); it is not the consume gate.

## Safetensors (#9 / #32)

Provider is **`engram-parser`** behind the off-by-default `safetensors` cargo feature (header + manifest + MoE candidate discovery; engram-parser#10, corinth-canal#116). Boundary unchanged: cortex-tensor does **not** own that parse surface. **No** dedicated `safetensors-parser` crate. **No** implementation or dependency in cortex-tensor yet.

## Related

- [Architecture](Architecture)
- [Ecosystem](Ecosystem)

---

*Last updated: September 14, 2026*
*Updated by: Cursor agent*
*Package tip reference: `38b9efb` (main) + #32 retarget*
