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
| `try_randn_with_rng` | Same as `try_randn` but draws from the caller's RNG, so a seeded RNG reproduces the tensor ([#138](https://github.com/rmems/cortex-tensor/pull/138)) |
| `zeros` / `ones` / `full` / `randn` | Pre-1.0 compatibility wrappers |

Overflowing shape products return `CortexError::SizeOverflow` instead of wrapping (#76, #51).

### Random init (`randn`)

Since [#138](https://github.com/rmems/cortex-tensor/pull/138) (issue #101, commit `ad2a932`): `try_randn` returns `InvalidConfig` unless `mean` is finite and `std` is finite and `>= 0`, and also if a finite but huge `mean`/`std` overflows `f32` while sampling. `randn` panics in those cases. Box-Muller now uses both outputs of each draw and no longer clamps the tails, so random streams differ from earlier releases. The `*_seeded` model constructors use a crate-private `seeded_rng(seed)`, a pinned ChaCha8 stream from the new `rand_chacha` dependency, because `StdRng`'s algorithm may change between `rand` releases.

## Accessors

`data`, `data_mut`, `shape`, `numel`, `ndim`, `row_major_strides` / `try_row_major_strides`.

`strides()` accessor was **removed** (#63).

## Views / algebra

| Method | Notes |
|--------|-------|
| `try_reshape` / `reshape` | Same numel |
| `reshape_in_place` | Reinterpret contiguous layout without copy |
| `try_transpose` / `transpose` | 2-D only; returns immediately when either axis is zero, so a shape like `[usize::MAX, 0]` doesn't iterate the huge axis, and the copy strides the input instead of computing offsets ([#129](https://github.com/rmems/cortex-tensor/pull/129)) |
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

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `9f7e095` (main)*
