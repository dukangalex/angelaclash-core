# Roadmap

Modules are replaced one at a time. Each module must pass its gate before
the next one starts:

- **Correctness gate (hard):** golden-corpus differential tests against
  mihomo behavior pass at 100%.
- **Benefit gate (pre-declared thresholds, desktop A/B, same rules and
  queries):** resident memory down at least 30%, or p50 match latency down
  at least 20% / throughput up at least 25%, or CPU time down at least
  20% — with no other metric regressing more than 5%. Marginal or
  falsified benefit stops the line and is reported as-is.
- Desktop numbers do not prove phone battery benefit; real-device
  measurement is a separate gate.

## Module order

1. Rule matching (desktop gate passed; library + FFI done;
   real-device gate pending)
2. DNS / fake-ip (only if module 1 clears its gate)
3. Proxy groups, outbound protocols, TUN, API — order decided by measured
   benefit and coupling, lowest coupling first.

The production client (AngelaMihomo) is untouched by this line. Proven
modules may be adopted there later, by separate decision.
