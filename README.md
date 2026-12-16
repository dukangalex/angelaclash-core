# AngelaClash Core

[简体中文](README.zh-CN.md)

A Rust implementation of the mihomo-compatible proxy kernel, built module by
module. Behavior, configuration format, and product identity stay compatible
with [mihomo](https://github.com/MetaCubeX/mihomo); only the implementation
language changes. The goal is lower memory, lower CPU, and lower power draw
without changing what users configure or observe.

This is the kernel line of AngelaClash, an exploratory ("concept car")
project. It is not a fork of mihomo and shares no code lineage with it;
mihomo's documented and observed behavior is the compatibility baseline.

## Status

Early development. Modules are replaced one at a time, each behind a
compatibility gate:

1. **Rule matching** — desktop gate passed. Library + C ABI done,
   golden-corpus differential at 100% against mihomo behavior;
   real-device measurement pending. See `docs/evidence/`.
2. DNS / fake-ip — planned, only if module 1 proves its benefit.
3. Further modules — decided by measured benefit, not enthusiasm.

A module ships only when differential tests pass at 100% and measured
benefit clears pre-declared thresholds (memory, latency, CPU). If a module
fails its gate, it is dropped and the result is reported as-is.

## Principles

Six foundations, none traded against another: maximum privacy, data safety,
efficiency, stable operation, explicit capability, and out-of-the-box use.
No telemetry. No user data leaves the device. Configuration is read locally;
nothing in this kernel phones home.

## Layout

- `crates/` — one crate per kernel module
- `docs/` — architecture, compatibility baseline, roadmap
- Golden test corpora live with the crate they verify

## License

GPL-3.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
