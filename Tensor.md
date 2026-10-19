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

`relu`, approximate `gelu`, `silu`, `fast_sigmoid`. NaN propagates through all four; at `±Inf` they return the mathematical limits (`gelu` / `silu` give `+Inf` / `0`, `fast_sigmoid` gives `±1`) instead of NaN ([#124](https://github.com/rmems/cortex-tensor/pull/124)). See the policy tables in [Tensor Ops](Tensor-Ops).

## Reductions

`sum`, `mean` (empty → `NaN`), `max_val` (empty → `-Inf`, any NaN → NaN), `argmax`, `softmax_last` / `try_softmax_last`, `row` / `try_row`. `sum` and `mean` accumulate a Neumaier-compensated `f64` total and cast to `f32` once, so they no longer stall at `2^24` or overflow on a finite total ([#124](https://github.com/rmems/cortex-tensor/pull/124)).

## Related

- [Tensor Ops](Tensor-Ops)
- [Stage](Stage)

---

*Last updated: October 18, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a0fd18e` (main)*
