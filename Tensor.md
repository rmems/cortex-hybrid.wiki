# Tensor

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/tensor/mod.rs` — contiguous row-major dense `f32` tensor (reference backend).

```rust
pub struct Tensor {
    data: Vec<f32>,
    shape: Vec<usize>,
    // no stored strides — recomputed via row_major_strides()
}
```

`Serialize` / `Deserialize` via serde. Version 1 wire form: `{"schema_version":1,"data":[…],"shape":[…]}`. Unknown fields (including legacy `strides`) and unknown `schema_version` values are rejected (#64). Serialization refuses NaN/Inf.

## Constructors

| Method | Notes |
|--------|-------|
| `try_from_vec` / `from_vec` | Checked `numel` + stride arithmetic; prefer `try_*` |
| `try_zeros` / `try_ones` / `try_full` / `try_randn` | Fallible fills; panic wrappers remain |
| `zeros` / `ones` / `full` / `randn` | Pre-1.0 compatibility wrappers |

Overflowing shape products return `CortexError::SizeOverflow` instead of wrapping (#76, #51).

## Accessors

`data`, `data_mut`, `shape`, `numel`, `ndim`, `row_major_strides` / `try_row_major_strides`.

`strides()` accessor was **removed** (#63).

## Views / algebra

| Method | Notes |
|--------|-------|
| `try_reshape` / `reshape` | Same numel |
| `reshape_in_place` | Reinterpret contiguous layout without copy |
| `try_transpose` / `transpose` | 2-D only |
| `try_add` / `try_sub` / `try_mul` | Element-wise |
| `scale` / `add_scalar` | Broadcast scalar |

## Activations

`relu`, approximate `gelu`, `silu`, `fast_sigmoid`.

## Reductions

`sum`, `mean` (empty → `NaN`), `max_val`, `argmax`, `softmax_last` / `try_softmax_last`, `row` / `try_row`.

## Related

- [Tensor Ops](Tensor-Ops)
- [Stage](Stage)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `4963c98` (main)*
