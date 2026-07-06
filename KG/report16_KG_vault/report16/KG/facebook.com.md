---
tags: [ioc, domain]
---

# facebook.com

| Control | Finding | Severity |
|---|---|---|
| [[SPF]] | `redirect=_spf.facebook.com` (1 lookup at root) | — |
| [[DMARC]] | `p=reject`, `ruf` → datafeeds.phishlabs.com (3rd-party threat intel) | — |
| [[DKIM]] | selector `s1024-2013-q3` — no rotation evidence since 2013 | MEDIUM (F-06) |

## Spoofing feasibility
SPF redirect + DMARC reject (blocked) → **No**.

Strong DMARC/SPF undermined by a stale DKIM key.

## Related
- [[T1566.001]]
- [[T1078]]
- [[Report 16 Hub]]
