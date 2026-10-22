# GGUF Bridge (checkpoint binding)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Reference-backend binding over published **engram-parser 0.3.0** in [`src/moe/checkpoint.rs`](https://github.com/rmems/cortex-tensor/blob/b4e9a65/src/moe/checkpoint.rs). Format parsing, inventory, raw payloads, and packed dequantization are **not** owned here — they live in engram-parser (`features = ["safetensors"]`; `mmap` off). Landed in PR [#119](https://github.com/rmems/cortex-tensor/pull/119) / RM-1265 / issue [#47](https://github.com/rmems/cortex-tensor/issues/47).

## Open path

```text
path (.gguf | .safetensors | …)
        │
        ▼
engram_parser::open_checkpoint   ← chooses backend; malformed → ParserError
        │
        ▼
open_mapped_checkpoint → MappedCheckpoint   (temporary shim)
        │
        ▼
bind_router_weights → BoundGate + token-embedding payload
        │
        ▼
drop rest of checkpoint (no long-lived full-file mapping)
```

## Token-row dtypes (bound here; dequantized by engram-parser)

| Kind | Role |
|------|------|
| F32 | Gate (rank-2 required) and embeddings |
| F16 | Embeddings; only the requested row is decoded (`decode_f16` checks the slice is exactly `hidden * 2` bytes, [#128](https://github.com/rmems/cortex-tensor/pull/128), GH#100) |
| Q8_0 | Token-row dequant via `dequantize_q8_0` |
| Q5_K | Token-row dequant via `dequantize_q5_k`; each 64-wide group is 32 low-nibble then 32 high-nibble values, matching llama.cpp `dequantize_row_q5_K` (regression pinned in [#123](https://github.com/rmems/cortex-tensor/pull/123), closes #88) |
| Q6_K | Token-row dequant via `dequantize_q6_k` |
| IQ3_S / IQ3_XXS | **Explicit errors** — engram-parser 0.3.0 does not decode those wire types |

Shapes are outermost-first (`[vocab, hidden]` for token rows). Gate weights are row-major on those shapes: llama.cpp's `ffn_gate_inp` (GGUF `ne = [n_embd, n_expert]`) arrives as `[experts, hidden]`, so each expert is one contiguous row; transposed `[hidden, experts]` storage is also accepted ([gate layout](MoE-Router#gate-layout-ffn_gate_inp), [#125](https://github.com/rmems/cortex-tensor/pull/125)).

## What is gone

| Former in-tree piece | Status |
|----------------------|--------|
| `MappedGgufCheckpoint` + `memmap2` | Removed |
| `src/moe/gguf.rs` constants / header walk | Removed |
| `src/moe/dequant.rs` / `half` | Removed |
| In-tree parser fallback | None — engram-parser errors only |

## Adapter notes

`resolve_adapter` reads opaque `{architecture}.*` metadata keys (numeric metadata may be integer or numeric string). Token lookup accepts `token_embd.weight` and `embed_tokens.weight`. A stored `expert_count` of 0 is rejected. Missing `general.file_type` reports quantization `unknown`.

## Related

- [Parser Boundary](Parser-Boundary)
- [MoE Router](MoE-Router)

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `9f7e095` (main)*
