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

## Routing contract

Since [#130](https://github.com/rmems/cortex-tensor/pull/130) (issue #93, commit `c44231a`, **breaking for spiking results**), defined in [`src/snn/mod.rs`](https://github.com/rmems/cortex-tensor/blob/c44231a/src/snn/mod.rs):

- **Scores** are additive: `gate + spike_boost * activity`, where `activity` is the decoder readout for that expert's channel (≥ 0). The old multiplicative `gate * (1 + spikes)` pushed experts with negative gate logits *down* when they spiked; the additive boost can only promote a spiked expert, for either logit sign. Selection is `route_top_k` over those scores and `expert_weights` is their softmax.
- **`spike_boost`** defaults to `snn::DEFAULT_SPIKE_BOOST` (`1.0`). Set it with `SpikingMoeRouter::with_spike_boost` (must be finite and `>= 0`, otherwise `InvalidConfig`) and read it back with `spike_boost()`. `0.0` makes routing purely ANN-driven while the backend still steps. For a finite gate the boosted score saturates at `f32::MAX` instead of overflowing to `+Inf`; a `±Inf` gate keeps its value.
- **Hidden state** is `embedding * Σ_selected expert_weights[e] * a[e]` with `a[e] = activity[e] / max(activity)`, so the gain is bounded by the selected softmax mass (≤ 1), like `MoeRouter::forward`. When no selected expert is active (silent tick, or spikes only on unselected channels) every `a[e]` is `1` and the output falls back to the dense selected mass. Before #130 the hidden state was scaled by the raw, unbounded spike count.

## Validation

NaN gate scores and NaN encoder output are rejected before the backend steps. After the step, the tick is checked against the `SnnStepOutput` contract:

| Check | Error |
|-------|-------|
| Spike index outside `0..channels` | `SnnSpikeOutOfRange` (previously dropped silently by the decoder) |
| Same channel reported twice in one tick | `SnnDuplicateSpike` (new) |
| Decoder readout length ≠ `channels` | `SnnReadoutLength` (new; was misreported as `SnnNan`) |
| NaN readout | `SnnNan` |
| Negative or infinite readout | `SnnInvalidReadout` (new) |

Errors raised after the step consume the tick; `reset()` restores a clean epoch.

```mermaid
flowchart LR
  E["embedding"] --> G["MoeRouter gate scores"]
  G --> N1{"NaN?"}
  N1 -- yes --> X1["NanRoutingScore"]
  N1 -- no --> ENC["SnnEncoder.encode"]
  ENC --> N2{"NaN stimulus?"}
  N2 -- yes --> X2["SnnNan (tick not consumed)"]
  N2 -- no --> B["SnnBackend.step / step_frozen"]
  B --> VS["validate spikes<br/>range + at-most-once"]
  VS --> D["SnnDecoder readout"]
  D --> VR["validate readout<br/>length, NaN, finite, >= 0"]
  VR --> S["score = gate + spike_boost * activity"]
  S --> K["route_top_k + softmax"]
  K --> H["hidden = embedding * Σ w[e] * a[e]"]
```

## Optional adapters

| Feature | Type | Notes |
|---------|------|-------|
| `neuromod` | `snn::NeuromodNetwork` | Wraps `neuromod::SpikingNetwork` (0.7) behind `SnnBackend`. Needs exactly one LIF neuron per channel, each with a strictly positive finite weight in `weights[..num_channels]`; `new` seeds identity wiring (neuron *i* on channel *i* at max weight) so every channel can spike. `step_frozen` calls neuromod's `step_frozen` (no STDP or trace updates), so `frozen_evaluation` is `true`. `with_seed` / `set_seed` install a caller-owned `StdRng` used via `step_with_rng` and reseeded on `reset`; `caller_rng` is `true` only while a seed is set ([#131](https://github.com/rmems/cortex-tensor/pull/131)). |
| `axon-encoder` | `snn::AxonEncoder` | Adapts any `axon_encoder::Encoder` to `SnnEncoder`; spikes net to ±1.0 per channel per tick. Built on axon-encoder 0.6, where `PopulationEncoder` encodes every input (`channel = input × neurons + neuron`); when `inputs × neurons` exceeds 65,536 `u16` spike ids, `encode` returns `InvalidConfig` before the encoder or backend moves, instead of panicking ([#133](https://github.com/rmems/cortex-tensor/pull/133)). |

```toml
cortex-tensor = { git = "https://github.com/rmems/cortex-tensor", branch = "main", features = ["neuromod"] }
```

## Related

- [MoE Router](MoE-Router)
- [Architecture](Architecture)
- [Ecosystem](Ecosystem)

---

*Last updated: October 19, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `c44231a` (main)*
