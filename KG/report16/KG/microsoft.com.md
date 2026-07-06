---
tags: [ioc, domain, best-practice]
---

# microsoft.com

| Control | Finding | Severity |
|---|---|---|
| [[SPF]] | 5 includes (-a/-b/-c/-ssg-a/meo), `-all` hard fail | — |
| [[DMARC]] | `p=reject; pct=100; rua + ruf; fo=1` | — |
| [[DKIM]] | CNAME → `*.onmicrosoft.com` (Exchange Online) | — |

## Spoofing feasibility
HardFail SPF + reject DMARC, double-blocked → **No**.

Reference implementation across all three controls.

## Related
- [[Report 16 Hub]]
