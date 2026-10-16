# Parser Boundary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Coordination issues **#8** (GGUF / engram-parser), **#9 / #32** (Safetensors provider), **#47** / Linear **RM-1265** (consume published engram-parser **0.3.0** and retire in-tree GGUF). **#47 is closed** by PR [#119](https://github.com/rmems/cortex-tensor/pull/119) (`b4e9a65`).

## Layer ownership (code @ `b4e9a65`)

| Layer | Canonical owner | In this crate today |
|-------|-----------------|---------------------|
| GGUF magic + v3 header, KV, tensor directory | **engram-parser** 0.3.0 | none — removed `src/moe/gguf.rs` |
| Safetensors manifests / payloads | **engram-parser** (`features = ["safetensors"]`) | none — shared `open_checkpoint` |
| Packed Q8_0 / Q5_K / Q6_K dequant | **engram-parser** | called from `moe/checkpoint.rs` (no in-tree dequant) |
| mmap policy | **engram-parser** (`mmap` feature) | **not enabled** here (RM-1265) |
| Format-independent open | **engram-parser** `open_checkpoint` | `open_mapped_checkpoint` wraps it |
| Router weight binding | **cortex-tensor** | `MappedCheckpoint` shim in `moe/checkpoint.rs` |
| Routing math + adapter resolution | **cortex-tensor** | `routing.rs`, `adapter.rs` (opaque architecture string) |

## Consume (done)

Validated dependency ([`Cargo.toml`](https://github.com/rmems/cortex-tensor/blob/b4e9a65/Cargo.toml)):

```toml
engram-parser = { version = "0.3.0", default-features = false, features = ["safetensors"] }
```

- GGUF and Safetensors share one open path through `engram_parser::open_checkpoint`.
- Malformed or unsupported files return the engram-parser error; there is **no** in-tree parser fallback ([`src/moe/checkpoint.rs`](https://github.com/rmems/cortex-tensor/blob/b4e9a65/src/moe/checkpoint.rs)).
- `MappedCheckpoint` is a **temporary** binding shim. Remove it when callers take `engram_parser::Checkpoint` directly.
- Topology / `TensorRole` discovery remains on the engram-parser **v0.4** track and is **not** used by this binding.

## Removed from this crate (RM-1265 / #119)

- `src/moe/gguf.rs`, `src/moe/dequant.rs`
- In-tree GGUF header/KV/tensor-directory parsing and copy-on-write mmap
- Dependencies `memmap2` and `half`
- `src/moe/` has **no** `unsafe` (F32 payloads copied with `f32::from_le_bytes`)

## Related

- [Architecture](Architecture)
- [GGUF Bridge](GGUF-Bridge)
- [Ecosystem](Ecosystem)

---

*Last updated: October 16, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `b4e9a65` (main)*
