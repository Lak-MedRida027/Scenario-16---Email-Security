---
tags:
  - report16
---

# DKIM — DomainKeys Identified Mail

Cryptographic signing of outgoing mail; public key published under `<selector>._domainkey.<domain>`. Selectors must be extracted from real email headers or probed.

## Findings per domain
- [[google.com]] — selector `20251104` (date-based rotation confirmed, RSA-SHA256)
- [[microsoft.com]] — CNAME to `*.onmicrosoft.com` (Exchange Online architecture)
- [[facebook.com]] — selector `s1024-2013-q3` (MEDIUM — no rotation since 2013, but `t=s` + `h=sha256`)
- [[amazon.com]] — CNAME to `dkim.amazonses.com`, dual signature
- [[netflix.com]] — selector `k1` → `dkim.mcsv.net` (Mailchimp)
- [[github.com]] — 3 active selectors: `google` (direct RSA-2048), `k1`→Mailchimp, `s1`→SendGrid (`t=s`); `dkim` selector NXDOMAIN

## Related
- [[Report 16 Hub]]
