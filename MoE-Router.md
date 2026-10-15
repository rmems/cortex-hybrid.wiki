# MoE Router (`MoeRouter`)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Public API in `src/moe/mod.rs`. GGUF-backed dense MoE router for top-k expert selection. Spiking routing is **not** a `RoutingMode` — use [`snn::SpikingMoeRouter`](SNN).

## Types

### `RoutingMode` (`src/types.rs`)

| Mode | Behavior |
|------|----------|
| `StubUniform` | Uniform expert weights; no checkpoint needed |
| `DenseSim` | Gate scores → softmax → top-k (**default**) |

Serde wire form is snake_case (`stub_uniform`, `dense_sim`); legacy PascalCase aliases still deserialize (#81). `SpikingSim` was removed (#65).

### `MoeOutput`

```rust
pub struct MoeOutput {
    pub expert_weights: Vec<f32>,
    pub selected_experts: Vec<usize>,
    pub hidden: Vec<f32>,
}
```

### `RouterMetadata`

Opaque `architecture` string, sizes (`hidden_size`, `num_layers`, `num_experts`, `expert_used_count`), `quantization`, `routing_tensor_name`. No `family` or synapse-source fields.

### `ExtractTokenOptions`

Optional resample / L2 after dequant. Default keeps checkpoint-native `hidden_size` with no L2 (#61). Use `ExtractTokenOptions::for_projector_forward()` (resample to `EMBEDDING_DIM` + L2) when feeding `MoeRouter::forward`.

## Load constructors

| Method | Notes |
|--------|-------|
| `load(path, num_experts, top_k)` | Mode = `StubUniform` |
| `load_with_mode(path, n, k, mode)` | Common entry |
| Empty `path` | Stub router (`loaded=false`, quant `"stub"`) |
| `num_experts == 0` | Use checkpoint expert count |
| `top_k == 0` | Use `expert_used_count` clamped |

`load_with_family_and_mode` was removed (#62).

## Forward path

```text
embedding [EMBEDDING_DIM=2048]
    │
    ├─ StubUniform → equal weights
    └─ DenseSim    → gate scores → softmax → top-k → hidden = emb * selected_mass
```

Top-k ranks finite scores descending, breaks ties by ascending expert ID, rejects NaN (`NanRoutingScore`), and ranks ±Inf explicitly (#49). Softmax uses the [finite-value policy](Tensor-Ops).

Gate scores: if checkpoint+adapter present → `checkpoint_gate_scores` on F32 routing tensor (after resample to `hidden_size` + L2); else synthetic chunk sums for stubs.

## Other API

| Method | Role |
|--------|------|
| `probe_model(path)` | Metadata without long-lived runtime state |
| `extract_token_embedding(token_id)` | Native `hidden_size` (default options) |
| `extract_token_embedding_with_options` | Resample / L2 control |
| `top_k()` | Configured k |
| Accessors | `is_loaded`, `architecture`, `routing_tensor_name`, sizes, `routing_mode`, … |

No `family()`, `reset_state()`, or synapse-source accessors.

## Related

- [SNN](SNN)
- [GGUF Bridge](GGUF-Bridge)
- [Parser Boundary](Parser-Boundary)
- [Model Families](Model-Families) (retired)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `4963c98` (main)*
