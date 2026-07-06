---
tags: [ioc, domain, critical]
---

# amazon.com

| Control | Finding | Severity |
|---|---|---|
| [[SPF]] | TWO TXT records: `v=spf1 ... -all` AND legacy `spf2.0/pra ...` | HIGH (F-01) |
| [[DMARC]] | `p=quarantine` (not reject), fragmented TXT strings | HIGH (F-02) |
| [[DKIM]] | CNAME → `dkim.amazonses.com`, dual signature (amazonses.com) | — |

## Spoofing feasibility
Dual SPF + DMARC quarantine → **Partial** (spoofed mail reaches spam, not blocked; dual SPF risks `permerror` on strict validators).

Most critical posture among all six domains audited.

## Related
- [[T1566.001]]
- [[T1566.002]]
- [[T1078]]
- [[Report 16 Hub]]
