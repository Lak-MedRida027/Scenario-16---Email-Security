---
tags: [ioc, domain]
---

# google.com

| Control | Finding | Severity |
|---|---|---|
| [[SPF]] | `include:_spf.google.com ~all` — 1/10 lookups | — |
| [[DMARC]] | `p=reject; rua=mailauth-reports@google.com`, no `ruf=` | LOW (F-08) |
| [[DKIM]] | selector `20251104` (date-rotated), RSA-SHA256 | — |

## Spoofing feasibility
SoftFail SPF but blocked by strict DMARC `p=reject` → **No**.

## Related
- [[T1566.001]]
- [[Report 16 Hub]]
