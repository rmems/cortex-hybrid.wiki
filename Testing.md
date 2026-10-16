# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
cargo test --all-features
```

## Tensor / transformer

In-module tests for shape, transpose, softmax, GELU, tiny LM `try_forward`, hidden states, overflow-safe construction.

## MoE (`moe/tests.rs` + routing tests)

| Area | Coverage |
|------|----------|
| Stub load | quant `stub`, not loaded |
| StubUniform forward | equal expert weights |
| DenseSim | synthetic/real gate via temp GGUF fixture |
| Top-k ties / NaN | deterministic order; `NanRoutingScore` |
| Token extract | native `hidden_size`; `ExtractTokenOptions` |
| Q5_K / Q6_K dequant smoke | via engram-parser decoders (fixtures in `moe/tests`) |
| Optional real checkpoint | `GGUF_CHECKPOINT_PATH` env → `probe_model` |

Embedded SpikingSim membrane tests are gone; see `snn/tests.rs`.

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

*Last updated: October 16, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `d125119` (main)*
