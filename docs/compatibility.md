# Compatibility baseline

The baseline is mihomo's observable behavior at its latest stable release:
configuration format, rule semantics and priority, DNS answers, API shape.
Where documentation and behavior disagree, behavior wins and the divergence
is recorded here.

Method: golden corpora. Rule sets and query sets are generated
systematically (including edge cases: case sensitivity, trailing dots,
subdomains, CIDR boundaries, no-match fallthrough), expected outputs are
captured from mihomo itself, and every Rust module must reproduce them
exactly in differential tests before any performance claim is made.

Divergences found so far: none recorded yet.
