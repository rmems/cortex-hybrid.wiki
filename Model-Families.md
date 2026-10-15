# Model Families — Retired

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

> **Retired.** The public `ModelFamily` enum and family-aware surface were removed in **#62** (`api(moe)!: remove ModelFamily and family-aware surface`, RM-1834).
>
> Removed: `ModelFamily` (including `Qwen3Moe` / `Gemma4` / `DeepSeek2` / `LlamaMoe` / `ReferenceMoe` and `slug()`), `RouterMetadata.family`, `MoeRouter::family()`, `MoeRouter::load_with_family_and_mode`, and the `family_override` parameter on `MoeRouter::probe_model`.
>
> GGUF `general.architecture` remains an **opaque string** via `RouterMetadata.architecture` / `MoeRouter::architecture()`. Adapter resolution in `src/moe/adapter.rs` still reads `{architecture}.*` metadata keys (`embedding_length`, `block_count`, `expert_count`, `expert_used_count`) and selects token-embedding / routing tensors — without a typed family enum.
>
> SAAQ / GPU synapse-source labels (`synapse_source`, preferred GPU tensor names) were removed later in **#65** (RM-1824); that policy lives downstream in `corinth-canal` / `grok-ozempic`.

See [MoE Router](MoE-Router) and [GGUF Bridge](GGUF-Bridge).

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `4963c98` (main)*
