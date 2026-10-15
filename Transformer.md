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

Scaled multi-head dot-product attention with **causal masking**. Weights are dense `Tensor`s (Q/K/V/out projections). Constructed with `new(dim, num_heads)`. Fallible forward paths use the finite-value softmax policy.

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

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
