# GGUF Bridge

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Consumer-side checkpoint access in `src/moe/checkpoint.rs`, constants in `gguf.rs`, dequant in `dequant.rs`. Transitional until [#47](https://github.com/rmems/cortex-tensor/issues/47) consumes published `engram-parser` **0.3.x**.

## Supported tensor types

| GGML type | ID | Use |
|-----------|-----|-----|
| F32 | 0 | Routing tensors (required rank-2 F32) |
| F16 | 1 | Embeddings / weights |
| Q8_0 | 8 | Embedding dequant |
| Q5_K | 13 | Embedding dequant |
| IQ3_S | 21 | Detected; **rejected for token embeddings** with clear error |

## Wire / constants

- Magic `GGUF`, version **3**
- Value-type IDs for KV metadata parsing (u8…f64, string, array)

## Mapped access

`MappedGgufCheckpoint` (mmap via `memmap2`):

- Tensor directory + metadata
- `f32_tensor` / embedding extraction with dequant for supported quants
- Adapter resolution reads opaque `{architecture}.*` keys (no `ModelFamily`)

## Dequant (`dequant.rs`)

| Helper | Notes |
|--------|-------|
| `dequantize_row_q8_0` | 34-byte blocks, width % 32 == 0 |
| `dequantize_row_q5_k` | 176-byte blocks, width % 256 == 0 |
| `f16_to_f32` | via `half` crate |
| `tensor_row_size` | Q8_0 / Q5_K only |

## Routing orientation

Gate matmul supports both `[hidden, experts]` and `[experts, hidden]` F32 layouts (`routing_weight_index`). One dim must equal `hidden_size`.

## Related

- [Parser Boundary](Parser-Boundary)
- [MoE Router](MoE-Router)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
