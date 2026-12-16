# Contributing

- Behavior parity with mihomo is the spec. A change that alters observable
  behavior needs a golden-corpus case proving mihomo does the same, or an
  explicit divergence entry in `docs/compatibility.md`.
- No telemetry, no network calls outside the proxy data plane, no
  third-party promotion. Dependencies must pass license and audit checks
  in CI.
- Run `cargo fmt`, `cargo clippy -- -D warnings`, and `cargo test` before
  submitting.
