# Optional Sentry

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Feature flag: **`sentry`** → optional dep `sentry = 0.48`.

When enabled, crate root re-exports the full Sentry SDK:

```rust
#[cfg(feature = "sentry")]
pub use sentry;
```

## Consumer setup

1. Enable feature on **direct** dependency (transitive features do not auto-activate).
2. Init guard early; keep alive for process lifetime.

```rust
#[cfg(feature = "sentry")]
let _sentry_guard = cortex_tensor::sentry::init((
    "https://<key>@sentry.io/<project>",
    cortex_tensor::sentry::ClientOptions {
        release: cortex_tensor::sentry::release_name!(),
        environment: Some("production".into()),
        ..Default::default()
    },
));
```

When the feature is off, the re-export is absent.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `37c5a21` (main)*
