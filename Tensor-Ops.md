# Tensor Ops

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/tensor/ops.rs` — free functions on `&Tensor`. Prefer `try_*`; panic-style names wrap them for pre-1.0 compatibility.

| Function | Role |
|----------|------|
| `try_matmul` / `matmul` | `[M×K]×[K×N]→[M×N]` tiled CPU matmul |
| `try_batched_matmul` / `batched_matmul` | Batched matmul |
| `try_layer_norm` / `layer_norm` | Standard LN; rejects bad `eps` / zero-width |
| `try_rms_norm` / `rms_norm` | RMSNorm |
| `try_softmax` / `softmax` | Last-axis stable softmax; `try_*` rejects rank `> 2` |
| `try_embedding` / `embedding` | Gather rows; OOV → `TokenIndex` |
| `try_causal_mask` / `causal_mask` | Additive causal attention mask; still public for callers and golden tests, but `MultiHeadAttention` no longer uses it ([#122](https://github.com/rmems/cortex-tensor/pull/122)) |

These power `transformer` forward paths and `ReferenceExecutor`.

## Finite-value policy (`tensor::finite`)

Documented policy for softmax / LayerNorm / RMSNorm / L2 (#50, docs #55), plus activations and reductions ([#124](https://github.com/rmems/cortex-tensor/pull/124), issue #95):

| Constant | Value |
|----------|-------|
| `SOFTMAX_SUM_TOLERANCE` | `1e-5` (rows length ≤ 4096) |
| `L2_NORM_FLOOR` | `1e-8` |

Softmax is max-subtracted with explicit NaN / `+Inf` split and all-`-Inf` uniform behavior; partition sums use `f64` then an `f32` residual. Norms accumulate moments in `f64`; affine overflow saturates to `±f32::MAX`.

| Activation | NaN | `+Inf` | `-Inf` |
|------------|-----|--------|--------|
| `relu` | NaN | `+Inf` | `0` |
| `gelu` (tanh) | NaN | `+Inf` | `0` |
| `silu` | NaN | `+Inf` | `0` |
| `fast_sigmoid` `x / (1 + abs(x))` | NaN | `1` | `-1` |

| Reduction case | `sum` | `mean` | `max_val` |
|----------------|-------|--------|-----------|
| Empty | `0` | NaN | `-Inf` |
| Any NaN | NaN | NaN | NaN |
| `+Inf` and `-Inf` both present | NaN | NaN | `+Inf` |
| Finite | Neumaier-compensated `f64` total, cast to `f32` once | compensated `f64` total `/ numel`, cast once | the maximum, equal to `data()[argmax()]` |

Attention applies the softmax policy only to each row's causal prefix (see [Transformer](Transformer)).

**Note:** Project **non-goals** forbid shipping a CUDA backend in this crate. Treat ops as CPU reference kernels.

---

*Last updated: October 18, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a0fd18e` (main)*
