# Rule matching on a real Android device — 2026-12-16

Device: SM-N9500, Android 9 (old hardware; numbers are conservative).
Corpus identical to the desktop A/B (38,407 rules x 20,000 queries).

## Correctness (differential vs mihomo v1.19.35 golden output)

- correctness: 34 rules x 2,346 queries, 0 mismatches, load 290 ms, RSS +7.8 MB
- correctness2: 32 rules x 74 queries, 0 mismatches, load 19 ms
- bench set: 38,407 rules x 20,000 queries, 0 mismatches, load 343 ms, RSS +13.4 MB

## Bench (median of 3 runs, 200,000 queries per run)

| Metric | Rust module on device |
|---|---|
| p50 latency | 2.81 us |
| p99 latency | 20.1 us |
| Throughput | ~189k qps |
| RSS increment | ~13.2 MB |
| Load time | ~340 ms |
| CPU per query | ~5.25 us (short full-load estimate, not a long-run power test) |

Desktop comparison: p50 0.95-1.09 us on desktop vs 2.81 us on this old
chip; the memory advantage holds on device. No Android build of the Go
reference harness was run, so relative A/B ratios remain the desktop
figures. Power: rule matching runs at connection setup only; no long-run
battery test was performed.
