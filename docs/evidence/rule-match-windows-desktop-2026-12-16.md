# Rule matching — Windows desktop test (2026-12-16)

Machine: Intel Core i5-6400T @ 2.20GHz, 3.9GB RAM, Windows 11 IoT Enterprise LTSC.
Corpus: bench set, 38407 rules x 20000 queries (same as Linux desktop A/B).
Method: alternating runs, 3 each, median reported. Rust 20 rounds/run,
Go (mihomo v1.19.35 harness) 1 round/run. RSS = Windows working set
(GetProcessMemoryInfo), delta measured across corpus parse + rule load.

## Correctness

- bench corpus check vs golden: 20000 queries, 0 mismatches.
- correctness corpus: 2346 queries, 0 mismatches.
- correctness2 corpus: load rejected with `uid rule not support this
  platform` — parity with mihomo, which only parses UID rules on
  linux/android; host falls back to the Go implementation for such sets.
- Sink values agree per round (511131202).

## Results (median of 3)

| Metric | Go mihomo | Rust module | Change |
|---|---|---|---|
| RSS delta | 67572 KB | 14484 KB | -78.6% |
| p50 latency | 1511.7 us | 1.6 us | -99.89% |
| p99 latency | 4014.5 us | 12.3 us | -99.69% |
| Throughput | 603 qps | 351663 qps | ~583x |
| CPU/query | 1.65 ms | 2.85 us | -99.83% |
| Load time | 708 ms | 406 ms | -43% |

Raw runs:
- rust: qps 351663/350810/357873, p50 1600ns x3, rssDeltaKB 14404/14484/14488
- go: qps 600/603/647, p50ns 1513100/1511700/1505500, rssDeltaKB 68440/67184/67572

## vs Linux desktop A/B (cloud VM)

Both sides slower on this older desktop CPU (Go 820->603 qps,
Rust 427k->352k qps, p50 0.95->1.6 us); ratios hold or improve.
Absolute RSS deltas read higher on Windows for both sides
(Go 46.5->67.6 MB, Rust 10.1->14.5 MB): working-set accounting
differs from Linux VmRSS and the delta includes parsed corpus
structures. Relative memory saving is unchanged (-78%).

Attribution unchanged: the gap is mainly the indexed algorithm vs
mihomo's linear scan, not the language alone.

## Build route

- Rust: x86_64-pc-windows-msvc, lld-link, +crt-static (no runtime deps),
  MSVC CRT/SDK libs via cargo-xwin cache. acrm-bench.exe 2.0 MB.
- Go: GOOS=windows CGO_ENABLED=0 cross-compile of the mihomo harness.
- Both binaries gained Windows RSS/CPU measurement
  (GetProcessMemoryInfo / GetProcessTimes) for this test.
