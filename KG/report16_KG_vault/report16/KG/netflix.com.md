---
tags: [ioc, domain, best-practice]
---

# netflix.com

| Control | Finding | Severity |
|---|---|---|
| [[SPF]] | 6 includes (own infra, Google, Amazon SES, Mailchimp, Salesforce, Campaign Monitor), `-all` | — |
| [[DMARC]] | `p=reject; fo=1`; tri-vendor `rua`/`ruf` — Netcraft + internal + 250ok/Validity | — |
| [[DKIM]] | selector `k1` → `dkim.mcsv.net` (Mailchimp), valid RSA key | — |

## Spoofing feasibility
HardFail SPF + reject DMARC, double-blocked → **No**.

Exemplary multi-vendor email security architecture; tri-destination DMARC reporting is industry-leading.

## Related
- [[Report 16 Hub]]
