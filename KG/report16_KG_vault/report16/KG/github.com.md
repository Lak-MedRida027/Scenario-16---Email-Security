---
tags: [ioc, domain]
---

# github.com

| Control | Finding | Severity |
|---|---|---|
| [[SPF]] | 8/10 DNS lookups (near limit), `~all` soft fail | MEDIUM (F-03, F-04) |
| [[DMARC]] | `p=quarantine` root, `sp=reject` subdomains (staged rollout) | — |
| [[DKIM]] | 3 active selectors: `google` (direct RSA-2048), `k1`→Mailchimp, `s1`→SendGrid (`t=s`); `dkim` NXDOMAIN | — |

## Spoofing feasibility
SoftFail SPF + DMARC quarantine → **Partial** (spoofed mail reaches spam folder, not blocked).

8/10 lookups means one new ESP breaks SPF for all legitimate senders.

## Related
- [[T1566.001]]
- [[T1566.002]]
- [[Report 16 Hub]]
