# Transformer

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Modules under `src/transformer/`. Part of the dense CPU reference backend; also lowerable to an `AnnTopology` via `ReferenceExecutor::from_transformer`.

## Public re-exports

```rust
pub use attention::MultiHeadAttention;
pub use block::TransformerBlock;
pub use model::{TransformerConfig, TransformerLM};
```

## MultiHeadAttention

Scaled multi-head dot-product attention with **causal-prefix softmax** ([`src/transformer/attention.rs`](https://github.com/rmems/cortex-tensor/blob/a0fd18e/src/transformer/attention.rs)). Weights are dense `Tensor`s (Q/K/V/out projections). Constructed with `new(dim, num_heads)`, `try_new`, `try_new_seeded(dim, num_heads, seed)`, or `try_new_with_rng(dim, num_heads, rng)`. Fallible forward paths use the finite-value softmax policy.

Since PR [#122](https://github.com/rmems/cortex-tensor/pull/122) (issue #94), query row `r` is softmaxed over its visible prefix `0..=r` only and future slots are written as exact `0.0`; the additive causal mask is no longer materialised. `attn × V` also sums only value rows `0..=r`, so a NaN / `±Inf` at a future position can't reach earlier tokens through `0.0 * NaN`. An all-`-Inf` visible prefix is uniform over the prefix (not over future tokens). Rows with a finite visible score and finite future scores give the same output as before; finite `attn × V` results are bit-identical to the dense product.

Since [#152](https://github.com/rmems/cortex-tensor/pull/152) (RM-2091, commit `f591f2e`), `try_forward` scales and causal-softmaxes the scores in place on the `try_batched_matmul` output (one `[nh, seq, seq]` buffer instead of four, plus an O(seq) scratch row), and every linear layer in attention and `FeedForward` adds its bias in place through the crate-private `add_row_bias` instead of tiling it into a `[seq, dim]` tensor and copying through `try_add`. Each element sees the same operations in the same order, so outputs are bit-identical and the public API is unchanged.

```mermaid
flowchart LR
  X["x [seq, dim]"] --> QKV["Q / K / V projections"]
  QKV --> S["scores = Q·Kᵀ (try_batched_matmul)"]
  S --> P["in place: scale by 1/√hd, softmax over prefix 0..=r<br/>future slots = 0.0"]
  P --> C["attn × V over rows 0..=r"]
  C --> O["out projection"]
```

## TransformerBlock

Pre-LayerNorm style residual stack: attention → residual → MLP (`FeedForward`) → residual. Constructed with `new(dim, num_heads, ff_dim)`, `try_new`, `try_new_seeded(…, seed)`, or `try_new_with_rng(…, rng)`.

`FeedForward` and `TransformerBlock` constructors return `InvalidConfig` for a zero `dim` or `ff_dim` (the `new` variants panic). Since [#144](https://github.com/rmems/cortex-tensor/pull/144) (RM-1418, commit `d2fa339`), deserialization does the same: `FeedForward::validate_wire` rejects a `w1` of `[0, ff_dim]` or `[dim, 0]` with `InvalidConfig` ("must be nonzero"), which also covers `TransformerBlock` payloads. Before, such a payload deserialized into an FFN that silently evaluated to `x + b2`. Since [#138](https://github.com/rmems/cortex-tensor/pull/138) (issue #101), `FeedForward` scales `w1` by `1/sqrt(dim)` and `w2` by `1/sqrt(ff_dim)` (each matmul's fan-in); `w2` used `1/sqrt(dim)` before, so default-constructed FFN output variance grew with `ff_dim / dim`.

## TransformerLM / TransformerConfig

Decoder-only LM:

```text
token embed + pos embed → N × TransformerBlock → final LN → LM head
```

| API | Behavior |
|-----|----------|
| `TransformerConfig::tiny()` | Small config for tests |
| `TransformerConfig::olmo_1b()` | Larger named config |
| `TransformerLM::try_new` / `new` | Init weights from the thread RNG |
| `TransformerLM::try_new_seeded(cfg, seed)` / `try_new_with_rng(cfg, rng)` | Same config + seed always rebuilds the same model (pinned ChaCha8 stream, #138) |
| `try_forward` / `forward` | Logits `[seq, vocab]` |
| `try_hidden_states` / `hidden_states` | Post-block hidden before LM head |
| `TransformerConfig::estimated_params()` | Counts token and positional embeddings, blocks, final LN, and LM head with checked math; saturates at `usize::MAX` on overflow. `tiny()` reports 1,874,688 (the positional embedding was missing before [#129](https://github.com/rmems/cortex-tensor/pull/129), issue #99) |
| `TransformerConfig::try_estimated_params()` | Same count; returns `InvalidConfig` on overflow instead of saturating (#129) |
| `param_count()` | Sums the allocated tensors' `numel()`, including each block's stored tensors, so edits to public weight fields are reflected (#129) |

Requires `seq_len ≤ max_seq_len`. Prefer `try_*` in new code.

## Related

- [Stage](Stage)
- [Tensor Ops](Tensor-Ops)

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `9f7e095` (main)*
