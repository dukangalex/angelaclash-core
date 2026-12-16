# Changelog

## Unreleased

- Repository founded. First module: rule matching.
- Rule matching migrated to library form (`crates/rule-match`) with
  golden-corpus differential tests (correctness, bench, correctness2:
  0 mismatches against mihomo v1.19.35).
- Completed rule types: DOMAIN-WILDCARD, PROCESS-*-WILDCARD,
  IP-SUFFIX, IP-ASN (own MMDB reader), IN-PORT, DSCP, UID, IN-TYPE,
  IN-USER, IN-NAME, REMATCH-NAME, SUB-RULE, RULE-SET
  (domain/ipcidr/classical). Unsupported constructs fail loading so
  the host can fall back to the Go engine for the whole set.
- C ABI (cdylib + header) with JSON and struct query entry points;
  Go cgo harness differential 0 mismatches, fallback switch verified.
- Android aarch64 build verified; real-device measurement pending.
