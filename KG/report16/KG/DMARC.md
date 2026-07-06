---
tags:
  - report16
---

# DMARC — Domain-based Message Authentication, Reporting & Conformance

Ties SPF and DKIM together with policy tags: `p=` (none/quarantine/reject), `pct=`, `rua=`, `ruf=`, `sp=`, `adkim=`/`aspf=`, `fo=`.

## Findings per domain
- [[google.com]] — `p=reject`, no `ruf=` (LOW)
- [[microsoft.com]] — `p=reject` pct=100, `rua`+`ruf`, `fo=1` (best practice)
- [[facebook.com]] — `p=reject`, `ruf` → datafeeds.phishlabs.com (3rd-party anti-phishing)
- [[amazon.com]] — `p=quarantine` (HIGH), fragmented TXT strings
- [[netflix.com]] — `p=reject`, `fo=1`, tri-vendor rua/ruf (Netcraft + internal + 250ok)
- [[github.com]] — `p=quarantine` root, `sp=reject` subdomains (staged rollout, MEDIUM)

## Related
- [[Report 16 Hub]]
