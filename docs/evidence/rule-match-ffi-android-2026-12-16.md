# Rule matching: library migration, type completion, FFI, Android build

Date: 2026-12-16. Follows the desktop A/B in
`rule-match-desktop-ab-2026-12-16.md` (method:
`rule-match-method-2026-12-16.md`). All numbers below were measured in
this round; anything not measured is labelled as such.

## Library migration

The single-file experiment became `crates/rule-match`
(`angelaclash-rule-match`): public `RuleSet::load` / `match_query`
API, `acrm-bench` binary reproducing check/bench, golden corpora and
differential tests in `tests/`. Dependencies remain `regex` +
`aho-corasick` only. `cargo fmt`, `cargo clippy --all-targets --
-D warnings`, and `cargo test` are green.

Differential results (golden output from the real mihomo v1.19.35
engine via the Go harness, data pinned in `data-hashes.txt`):

- correctness corpus: 2,346 queries, 0 mismatches.
- bench corpus: 38,407 rules × 20,000 queries, 0 mismatches
  (`acrm-bench check`).
- correctness2 corpus (new types below): 74 queries, 0 mismatches,
  including matched targets.

Bench corpus re-run after migration (desktop, release):
p50 1,091 ns, p99 5,338 ns, ~581k qps. The original experiment
reported p50 0.95 µs; the small delta is per-query case folding in
the library API (the experiment pre-lowercased in its arena). The
attribution from the A/B report stands: most of the gap vs mihomo's
linear scan is algorithmic indexing, not language.

## Rule types completed

Now implemented and golden-covered: DOMAIN-WILDCARD,
PROCESS-NAME-WILDCARD, PROCESS-PATH-WILDCARD, IP-SUFFIX,
SRC-IP-SUFFIX, IP-ASN, SRC-IP-ASN (own minimal MMDB reader; no new
dependency), IN-PORT, DSCP, UID, IN-TYPE (incl. `SOCKS` expansion),
IN-USER, IN-NAME, REMATCH-NAME, SUB-RULE (parenthesized condition,
PASS-RULE skipping, nesting), RULE-SET with domain / ipcidr /
classical providers (host-supplied payloads, `src` swap mode).
Logic rules (AND/OR/NOT) accept all leaf types.

Deliberate fallback (load-time `Unsupported` error, whole set falls
back to the Go engine, never silent approximation):

- regexp2-only constructs in DOMAIN-REGEX / PROCESS-*-REGEX:
  lookahead, lookbehind, backreferences, atomic groups, conditional
  groups, character-class subtraction; also any pattern the Rust
  regex engine rejects.
- RULE-SET / SUB-RULE referencing a provider or set the host did not
  supply (mihomo silently never matches; we refuse instead).
- Unknown rule types at top level. Inside a classical provider,
  unknown/invalid lines are warn-skipped exactly like mihomo, but a
  dialect-unsupported line still fails the load.
- MRS binary rule-provider format is not read; hosts supply payload
  lines.

Known semantic approximations (documented, bounded): Unicode case
folding uses Rust lowercase vs Go `EqualFold` (ASCII exact); GEOSITE
regex entries use Rust regex syntax (mihomo uses Go RE2 there —
near-identical dialect, load fails on compile error).

## FFI embedding

C ABI (`include/angelaclash_rule_match.h`, cdylib): `acrm_load`
(JSON config), `acrm_match` (JSON query), `acrm_match_fields`
(struct query, no per-query JSON), `acrm_free`, `acrm_last_error`,
`acrm_rule_count`, `acrm_version`.

Verified with a Go cgo harness against mihomo native matching on
the correctness2 corpus: 74 queries, 0 mismatches for both FFI entry
points and for the fallback switch (`USE_FFI=0`, Go native path).

Per-query latency on that corpus (32 rules, includes ASN/provider/
sub-rule paths; harness allocates C strings per query, so a host
reusing buffers pays less):

- Go native (mihomo): p50 10,606 ns
- FFI struct fields: p50 1,482 ns
- FFI JSON query: p50 10,346 ns (JSON dominates; use fields at
  line rate)

## Android

Cross-compiled with NDK 28.2.13676358, target
`aarch64-linux-android` (API 24 clang): `libangelaclash_rule_match.so`
(~2.4 MB, unstripped) and the `acrm-bench` test binary (PIE,
`/system/bin/linker64`).

Real-device measurement was **not** done in this round: no adb
device was attached and no device channel was reachable from the
build environment. Memory/CPU/battery on a phone remain unmeasured.
To run: push `acrm-bench`, a corpus and the data files to a scratch
directory on the device (e.g. `/data/local/tmp/acrm/`), run
`acrm-bench check|bench` there, then delete the directory. The test
binary is independent of any installed app and touches no app
configuration.
