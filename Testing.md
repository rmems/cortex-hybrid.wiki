# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
cargo test --all-features
```

## Tensor / transformer

In-module tests for shape, transpose, softmax, GELU, tiny LM `try_forward`, hidden states, overflow-safe construction, and seeded init (below).

## MoE (`moe/tests.rs` + routing tests)

| Area | Coverage |
|------|----------|
| Stub load | quant `stub`, not loaded |
| StubUniform forward | equal expert weights |
| DenseSim | synthetic/real gate via temp GGUF fixture |
| Top-k ties / NaN | deterministic order; `NanRoutingScore` |
| Token extract | native `hidden_size`; `ExtractTokenOptions` |
| Q5_K / Q6_K dequant smoke | via engram-parser decoders (fixtures in `moe/tests`) |
| Q5_K nibble order (#88) | `q5_k_token_row_follows_llama_cpp_low_then_high_nibble_order` in `moe/checkpoint.rs` pins 32 low-nibble then 32 high-nibble values per 64-wide group, before and after `bind_router_weights` ([#123](https://github.com/rmems/cortex-tensor/pull/123)) |
| Gate layout (#89) | Gates built with cell value `100 * expert + dim` in GGUF `ne` order; `routing.rs` unit tests pin `GateLayout` rows/columns, one-hot scores, the expert-5 repro, wide gates, and short-payload / unknown-orientation errors; `dense_sim_selects_expert_by_gguf_ne_order_row` and `dense_sim_gate_scores_match_marked_cells` in `moe/tests.rs` and `spiking_forward_selects_expert_by_gguf_ne_order_row` in `snn/tests.rs` cover `MoeRouter::forward`, `gate_scores`, and `SpikingMoeRouter::forward`. A transposed read fails them ([#125](https://github.com/rmems/cortex-tensor/pull/125)) |
| Optional real checkpoint | `GGUF_CHECKPOINT_PATH` env → `probe_model` |

Embedded SpikingSim membrane tests are gone; see `snn/tests.rs`.

## SNN (`snn/tests.rs`)

Since [#130](https://github.com/rmems/cortex-tensor/pull/130): `spike_boost_promotes_spiked_expert_with_negative_gate_logits`, `spike_boost_is_monotone_in_spike_count_regardless_of_logit_sign`, `spike_boost_gain_is_configurable_and_validated`, `hidden_scale_is_bounded_and_silent_tick_keeps_dense_mass`, `hidden_keeps_dense_mass_when_only_unselected_experts_spike`, saturation tests (`spike_boost_saturates_instead_of_overflowing`, `finite_gate_plus_large_bonus_saturates_to_finite_score`), and rejects for out-of-range spikes, duplicate spikes, wrong-length readouts, and negative or non-finite readouts.

## Seeded construction

Since [#138](https://github.com/rmems/cortex-tensor/pull/138): `try_randn_rejects_bad_params`, `try_randn_rejects_overflowing_std`, `try_randn_with_rng_is_reproducible` (`tensor/mod.rs`); `ffn_rejects_zero_dims`, `seeded_stream_is_pinned` (golden ChaCha8 values), `seeded_block_is_reproducible`, `ffn_output_variance_is_near_input_variance` (`transformer/block.rs`); `seeded_model_is_reproducible` (`transformer/model.rs`).

## Integration / golden suites (`tests/`)

| File | Role |
|------|------|
| `reference_goldens.rs` | Frozen reference-backend golden vectors (#73) |
| `reference_serde.rs` | Versioned reference JSON (`schema_version: 1`) |
| `stage_execution.rs` | `AnnTopology` / `ReferenceExecutor` parity |
| `adapter_contract.rs` | Adapter contract (#58): capability parity with `AnnExecutor`, `NegotiationDocument`, `HiddenStateBuffer` round trip and rejects, `require_supported` gaps, generic adapter use, `burn` stub (feature-gated) |
| `candle_executor.rs` | Optional `candle` feature — `CandleExecutor` binds and stages |
| `public_api_compat.rs` | Public API smoke |
| `fixtures/REFERENCE_GOLDENS.md` | Golden documentation |

## Fixtures

`moe/test_fixtures.rs` builds temporary GGUF-like blobs for CI without large models. Malformed-checkpoint tests assert engram-parser errors (no in-tree parser fallback; #119). Reference JSON fixtures live under `tests/fixtures/`.

## Guidance

- Keep default tests free of huge GGUF downloads.
- Use env path only for optional integration probes.
- Prefer `try_*` paths in new tests.

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c44231a` (main)*
