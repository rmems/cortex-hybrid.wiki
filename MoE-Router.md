# MoE Router (`MoeRouter`)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Public API in `src/moe/mod.rs`. Dense MoE router for top-k expert selection. Checkpoints (GGUF or Safetensors) open through published **engram-parser 0.3.0** — this crate binds normalized tensors into the reference backend and does not own container parsing ([#119](https://github.com/rmems/cortex-tensor/pull/119) / RM-1265). Spiking routing is **not** a `RoutingMode` — use [`snn::SpikingMoeRouter`](SNN).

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
| `load(path, num_experts, top_k)` | Mode = `RoutingMode::default()` (`DenseSim`), so a loaded checkpoint routes through its gate weights. Before [#126](https://github.com/rmems/cortex-tensor/pull/126) (closes #90, part of audit #85) `load` hard-coded `StubUniform`, so `is_loaded()` was `true` while `forward` ignored the gate. Stub output now needs an explicit `load_with_mode(.., RoutingMode::StubUniform)` |
| `load_with_mode(path, n, k, mode)` | Common entry; non-empty path → `open_mapped_checkpoint` → engram-parser |
| Empty `path` | Stub router (`loaded=false`, quant `"stub"`); `load("", ..)` still reports `DenseSim` as its mode |
| `num_experts == 0` | Use checkpoint expert count (rejects stored count `0`) |
| `top_k == 0` | Use `expert_used_count` clamped |

`load_with_family_and_mode` was removed (#62).

A loaded router decodes the F32 gate once, keeps the token-embedding payload, and releases the rest of the checkpoint. A token lookup decodes only the requested row: F32 and F16 row sizes use checked arithmetic, and the F16 path goes through `decode_f16`, which rejects any slice that is not exactly `hidden * 2` bytes, so it can't be handed the whole `token_embd` payload again ([#128](https://github.com/rmems/cortex-tensor/pull/128), GH#100). Pre-bind GGUF reads borrow the tensor bytes instead of copying them. `MappedCheckpoint` is a temporary shim around `engram_parser::Checkpoint` ([`checkpoint.rs`](https://github.com/rmems/cortex-tensor/blob/b4e9a65/src/moe/checkpoint.rs)).

## Forward path

```text
embedding [EMBEDDING_DIM=2048]
    │
    ├─ StubUniform → equal weights
    └─ DenseSim    → gate scores → softmax → top-k → hidden = emb * selected_mass
```

Top-k ranks finite scores descending, breaks ties by ascending expert ID, rejects NaN (`NanRoutingScore`), and ranks ±Inf explicitly (#49). Softmax uses the [finite-value policy](Tensor-Ops).

Gate scores: if checkpoint+adapter present → `checkpoint_gate_scores` on F32 routing tensor (after resample to `hidden_size` + L2); else synthetic chunk sums for stubs.

### Gate layout (`ffn_gate_inp`)

`checkpoint_gate_scores` in [`src/moe/routing.rs`](https://github.com/rmems/cortex-tensor/blob/5e41e52/src/moe/routing.rs) follows llama.cpp's layout. llama.cpp writes the gate as GGUF `ne = [n_embd, n_expert]`, which engram-parser hands over outermost-first as `[experts, hidden]`, so expert `e` is the contiguous row `W[e * hidden + dim]`. The orientation is resolved once per call as a private `GateLayout`:

| Shape (outermost-first) | Layout | Index |
|-------------------------|--------|-------|
| `[d0 >= experts, hidden]` | `ExpertRows` (llama.cpp) | `e * hidden + dim` |
| `[hidden, d1 >= experts]` | `ExpertColumns` (transposed storage) | `dim * experts + e` |
| anything else | `UnsupportedFormat` error | |

A square gate has no shape cue, so expert rows win. A gate with more rows than routed experts reads rows `0..num_experts`. The payload length is checked once up front: an overflowing shape or a payload shorter than `d0 * d1` is a `ModelLoad` error with separate messages.

Before the engram-parser 0.3.0 migration the gate was read transposed (`W[dim * n_expert + e]`), so `DenseSim` and `SpikingMoeRouter` could silently pick the wrong expert. The migration's shapes already fixed the arithmetic; [#125](https://github.com/rmems/cortex-tensor/pull/125) (closes #89, part of audit #85) makes the convention explicit and adds asymmetric-marker regression tests (see [Testing](Testing)).

## Other API

| Method | Role |
|--------|------|
| `probe_model(path)` | Metadata without long-lived runtime state |
| `extract_token_embedding(token_id)` | Native `hidden_size` (default options) |
| `extract_token_embedding_with_options` | Resample / L2 control |
| `top_k()` | Configured k |
| Accessors | `is_loaded`, `architecture`, `routing_tensor_name`, sizes, `routing_mode`, … |

Since [#154](https://github.com/rmems/cortex-tensor/pull/154) (RM-2098, closes #110, commit `f325fe6`), `forward`, `extract_token_embedding`, and `extract_token_embedding_with_options` take `&self` instead of `&mut self`; none of them mutated the router, so existing callers still compile and a loaded router can be shared by reference.

No `family()`, `reset_state()`, or synapse-source accessors.

## Related

- [SNN](SNN)
- [GGUF Bridge](GGUF-Bridge)
- [Parser Boundary](Parser-Boundary)
- [Model Families](Model-Families) (retired)

---

*Last updated: October 21, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `9f7e095` (main)*
