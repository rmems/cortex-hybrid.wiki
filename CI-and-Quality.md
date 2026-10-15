# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## GitHub Actions — `rust.yml`

Triggers: push/PR to `main`. Toolchain: Rust **1.99.0** (CI installs exactly this pin with rustfmt and clippy).

| Step | Notes |
|------|-------|
| Build | `cargo build --verbose --all-features` |
| Test | `--all-features` (includes `candle`, `neuromod`, `axon-encoder`) and default-features runs |
| Coverage | `cargo-llvm-cov` → `lcov.info` → Codecov if `CODECOV_TOKEN` |
| fmt | `cargo fmt --all -- --check` |
| Clippy gate | `-D warnings` (hard fail) |
| reviewdog | Second clippy JSON pipe for PR comments |
| Snyk | OSS (+ CycloneDX SBOM attempt) and SAST; skip cleanly if no `SNYK_TOKEN` |

Actions are **SHA-pinned**. Checkout uses `persist-credentials: false`.

## Codecov (`codecov.yml`)

Project status target auto with 1% threshold; patch informational.

## Dependabot

`.github/dependabot.yml` for Action bumps.

## Removed from this repo

- **Azure Pipelines** (`azure-pipelines.yml` deleted)
- **Qodana** Cloud scan / `qodana.yaml` / `qodana_code_quality.yml` (membership expired)

## Local bar

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
# optional coverage
cargo llvm-cov --lib --no-default-features --locked --lcov --output-path lcov.info
```

---

*Last updated: October 15, 2026*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `0091748` (main)*
