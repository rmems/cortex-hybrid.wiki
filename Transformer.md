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

Scaled multi-head dot-product attention with **causal-prefix softmax** ([`src/transformer/attention.rs`](https://github.com/rmems/cortex-tensor/blob/a0fd18e/src/transformer/attention.rs)). Weights are dense `Tensor`s (Q/K/V/out projections). Constructed with `new(dim, num_heads)`. Fallible forward paths use the finite-value softmax policy.

Since PR [#122](https://github.com/rmems/cortex-tensor/pull/122) (issue #94), query row `r` is softmaxed over its visible prefix `0..=r` only and future slots are written as exact `0.0`; the additive causal mask is no longer materialised. `attn × V` also sums only value rows `0..=r`, so a NaN / `±Inf` at a future position can't reach earlier tokens through `0.0 * NaN`. An all-`-Inf` visible prefix is uniform over the prefix (not over future tokens). Rows with a finite visible score and finite future scores give the same output as before; finite `attn × V` results are bit-identical to the dense product.

```mermaid
flowchart LR
  X["x [seq, dim]"] --> QKV["Q / K / V projections"]
  QKV --> S["scores = Q·Kᵀ / √hd"]
  S --> P["softmax over prefix 0..=r<br/>future slots = 0.0"]
  P --> C["attn × V over rows 0..=r"]
  C --> O["out projection"]
```

## TransformerBlock

Pre-LayerNorm style residual stack: attention → residual → MLP (`FeedForward`) → residual. Constructed with `new(dim, num_heads, mlp_dim)`.

## TransformerLM / TransformerConfig

Decoder-only LM:

```text
token embed + pos embed → N × TransformerBlock → final LN → LM head
```

| API | Behavior |
|-----|----------|
| `TransformerConfig::tiny()` | Small config for tests |
| `TransformerConfig::olmo_1b()` | Larger named config |
| `TransformerLM::try_new` / `new` | Init weights |
| `try_forward` / `forward` | Logits `[seq, vocab]` |
| `try_hidden_states` / `hidden_states` | Post-block hidden before LM head |
| `param_count()` | Estimated params |

Requires `seq_len ≤ max_seq_len`. Prefer `try_*` in new code.

## Related

- [Stage](Stage)
- [Tensor Ops](Tensor-Ops)

---

*Last updated: October 18, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a0fd18e` (main)*
