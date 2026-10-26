# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions — `rust.yml`

Triggers: push/PR to `main`. Toolchain: Rust **1.99.0** (CI installs exactly this pin with rustfmt and clippy).

| Step | Notes |
|------|-------|
| Build | `cargo build --verbose --all-features` |
| Test | `--all-features` (includes `candle`, `neuromod`, `axon-encoder`) and default-features runs |
| zip facade | `compat/zip` crate: its own test, fmt check, and clippy `-D warnings` |
| Coverage | `cargo llvm-cov --lib --no-default-features` (no `--locked` since #151) → `lcov.info` → Codecov upload always runs: strict (`fail_ci_if_error`) when `CODECOV_TOKEN` is set, best-effort tokenless with a `::warning` annotation when it isn't (#38, #121) |
| Build benches | `cargo bench --no-run --all-features`: compile-only, so benches must keep building but timings never gate CI ([#151](https://github.com/rmems/cortex-tensor/pull/151), RM-1491) |
| fmt | `cargo fmt --all -- --check` |
| Clippy gate | `-D warnings` (hard fail) |
| Rustdoc gate | `RUSTDOCFLAGS=-D warnings cargo doc --no-deps`, run twice: `--all-features` and default features, so a link to a feature-gated item can't break either build (#113, #121) |
| reviewdog | Second clippy JSON pipe for PR comments |

Actions are **SHA-pinned**. Checkout uses `persist-credentials: false`.

## Benchmarks

[#151](https://github.com/rmems/cortex-tensor/pull/151) (commit `5de64d6`) adds Criterion 0.8 benches in `benches/reference_backend.rs` for the deterministic Vec reference backend: `matmul` at 256 and 1024 square, a tiny seeded `TransformerLM::try_forward` (seq 32), and a `[1, H] × [H, E]` gate GEMV at H 2048 with 64 and 128 experts, standing in for the crate-private dense MoE gate. CI only builds them; run `cargo bench` locally for timings.

## Codecov (`codecov.yml`)

Project status target auto with 1% threshold; patch informational.

## Dependabot

`.github/dependabot.yml` for Action bumps. Dependabot is the repo's only dependency scanner now that Snyk is gone.

## Removed from this repo

- **Azure Pipelines** (`azure-pipelines.yml` deleted)
- **Qodana** Cloud scan / `qodana.yaml` / `qodana_code_quality.yml` (membership expired)
- **Snyk** OSS, CycloneDX SBOM, and SAST steps (#112, removed in #121 / `2d0c684`): `SNYK_TOKEN` will not be added, so the steps were dead weight

## Local bar

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --all-features
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
cargo test
# optional coverage
cargo llvm-cov --lib --no-default-features --lcov --output-path lcov.info
# optional benches (criterion, benches/reference_backend.rs)
cargo bench
```

---

*Last updated: October 25, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `7718db3` (main)*
