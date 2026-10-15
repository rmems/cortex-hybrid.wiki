# SNN Integration

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/snn/` — backend-neutral ANN↔SNN execution contract (RM-1824, #65) plus optional crate-backed adapters (#66).

Embedded `RoutingMode::SpikingSim` and SAAQ/GPU synapse-source policy were **removed** from `MoeRouter` (#65). Spiking routing lives here.

## Contracts

| Item | Role |
|------|------|
| `SnnBackend` | `step`, `step_frozen`, `reset`, `capabilities`, `channels` — failure-atomic by contract |
| `SnnEncoder` | ANN `f32` → stimulus vector (`encode` is `&mut self` → `Result`; stateful per tick) |
| `SnnDecoder` | `SnnStepOutput` → `f32` readout |
| `SnnStepOutput` / `SnnCapabilities` | Per-tick spikes and capability reporting |
| `RateEncoder` / `SpikeCountDecoder` | Default encode/decode implementations |
| `SpikingMoeRouter` | Composes `MoeRouter` gate scores with a backend: encode → step → decode → deterministic top-k |

`SpikingMoeRouter::forward` / `forward_frozen` / `reset` replace the old embedded membranes and `MoeRouter::reset_state`.

## Optional adapters

| Feature | Type | Notes |
|---------|------|-------|
| `neuromod` | `snn::NeuromodNetwork` | Wraps `neuromod::SpikingNetwork` (0.7) behind `SnnBackend`. `frozen_evaluation` reports `false` until neuromod ships `step_frozen`. |
| `axon-encoder` | `snn::AxonEncoder` | Adapts any `axon_encoder::Encoder` to `SnnEncoder`; spikes net to ±1.0 per channel per tick. |

```toml
cortex-tensor = { git = "https://github.com/rmems/cortex-tensor", branch = "main", features = ["neuromod"] }
```

## Related

- [MoE Router](MoE-Router)
- [Architecture](Architecture)
- [Ecosystem](Ecosystem)

---

*Last updated: October 14, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `a531c7c` (main)*
