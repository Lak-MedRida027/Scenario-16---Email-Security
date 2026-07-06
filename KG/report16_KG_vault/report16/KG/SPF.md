---
tags:
  - report16
---

# SPF — Sender Policy Framework

DNS-based mechanism specifying which mail servers may send on a domain's behalf. RFC 7208 permits max 10 DNS lookups; exceeding it causes `permerror`.

## Findings per domain
- [[google.com]] — 1/10 lookups, `~all` (soft fail)
- [[microsoft.com]] — 5/10 lookups, `-all` (hard fail, best practice)
- [[facebook.com]] — `redirect=` modifier, 1 lookup
- [[amazon.com]] — DUAL SPF records (RFC violation, HIGH)
- [[netflix.com]] — 6/10 lookups, `-all`
- [[github.com]] — 8/10 lookups (near limit), `~all` (MEDIUM)

## Related
- [[Report 16 Hub]]
