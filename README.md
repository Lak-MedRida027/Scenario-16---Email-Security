# Scenario 16 — Real-World Email Security Assessment (SPF, DKIM & DMARC)

**Purple Team Bootcamp — Golden Level**
Scenario ID: `14-lec-27,28&29(spf,dkim&dmark)-12-golden`

| | |
|---|---|
| **Student** | Mohammed Rida Lakhdari |
| **Team** | Purple Team Bootcamp (Golden) |
| **Supervisors** | Mohammed Baqer Hasan, Anmar Mohammed |
| **Scenario receipt date** | March 29, 2026 |
| **Delivery date** | April 30, 2026 |

---

## 📋 Overview

This repository contains a live email-authentication security audit of six high-profile domains — **google.com, microsoft.com, facebook.com, amazon.com, netflix.com,** and **github.com** — performed entirely through **passive DNS reconnaissance** on a Kali Linux VM.

The assessment inspects each domain's **SPF**, **DKIM**, and **DMARC** configurations, correlates the three controls to determine real-world spoofing feasibility, and maps the resulting risks to **MITRE ATT&CK** techniques.

All findings are based on real, observed tool output — no simulated or fabricated data.

## 🧰 Lab Environment

- **Analyst machine:** Kali Linux VM
- **Primary tool:** `dig` (DNS Information Groper)
- **Secondary tool:** `nslookup`
- **Supporting technique:** Real email header inspection (DKIM selector extraction)

## 🔍 What Was Assessed

| Control | Purpose |
|---|---|
| **SPF** (Sender Policy Framework) | Defines which mail servers are authorized to send on behalf of a domain (RFC 7208, 10-lookup limit) |
| **DKIM** (DomainKeys Identified Mail) | Cryptographically signs outgoing mail; public key published at `<selector>._domainkey.<domain>` |
| **DMARC** (Domain-based Message Authentication, Reporting & Conformance) | Ties SPF/DKIM together and defines enforcement policy (`p=none/quarantine/reject`) |

## 📁 Repository Structure

```
.
├── Mohammed_Rida_Task16_Report.pdf   # Full write-up: methodology, findings, recommendations
├── Screenshots/                       # Raw dig/nslookup terminal captures & email header evidence
├── KG/                                 # Obsidian knowledge graph mapping domains, controls & ATT&CK techniques
└── README.md
```

## 🏆 Key Findings

| # | Domain | Control | Finding | Severity |
|---|---|---|---|---|
| F-01 | amazon.com | SPF | Dual SPF TXT records (`v=spf1` + legacy `spf2.0/pra`) → `permerror` risk | 🟠 High |
| F-02 | amazon.com | DMARC | Policy set to `p=quarantine` — spoofed mail lands in spam, not blocked | 🟠 High |
| F-03 | github.com | SPF | 8/10 DNS lookups consumed — one new vendor from breaking delivery | 🔵 Medium |
| F-04 | github.com | SPF | Uses `~all` (SoftFail) instead of `-all` | 🔵 Medium |
| F-06 | facebook.com | DKIM | Selector `s1024-2013-q3` shows no rotation evidence since 2013 | 🔵 Medium |
| F-08 | google.com | DMARC | No `ruf=` tag configured — reduced forensic visibility | 🟢 Low |

**Best-in-class posture:** `microsoft.com` — hard-fail SPF, `p=reject` DMARC at `pct=100`, `fo=1` forensic reporting, and CNAME-delegated DKIM key management.

**Most exemplary architecture:** `netflix.com` — tri-vendor DMARC reporting (Netcraft, internal, 250ok/Validity) for redundant, cross-correlated visibility.

## 🎯 Spoofing Feasibility Summary

| Domain | Feasible? |
|---|---|
| google.com | ❌ No (DMARC `p=reject` compensates for SPF SoftFail) |
| microsoft.com | ❌ No (double-blocked: SPF HardFail + DMARC reject) |
| facebook.com | ❌ No (SPF redirect + DMARC reject) |
| amazon.com | ⚠️ Partial (dual SPF + quarantine-only DMARC) |
| netflix.com | ❌ No (double-blocked) |
| github.com | ⚠️ Partial (SoftFail SPF + quarantine DMARC → reaches spam) |

## 🗺️ MITRE ATT&CK Mapping

Misconfigured or partially-effective email authentication directly enables:

- **T1566.001** — Phishing: Spearphishing Attachment
- **T1566.002** — Phishing: Spearphishing Link
- **T1078** — Valid Accounts (Business Email Compromise via spoofed headers)

## ✅ Recommendations

1. **Remove the legacy `spf2.0/pra` record** on amazon.com (RFC 7208 permits only one `v=spf1` record).
2. **Upgrade weak DMARC policies to `p=reject`** via a staged rollout (`pct=10` → `25` → `50` → `100`).
3. **Reduce SPF lookup count** on github.com below the 10-lookup ceiling (target ≤7/10) by auditing/decommissioning unused ESP includes.
4. **Rotate the DKIM key** for facebook.com's `s1024-2013-q3` selector; enforce a 6–12 month rotation cadence going forward.
5. **Add `ruf=` and explicit `sp=`** tags to google.com's DMARC record for forensic visibility and documented subdomain policy.

## 📚 Lessons Learned

- DMARC is the master control — a strict `p=reject` policy can neutralize a soft-fail SPF configuration, but defense-in-depth still requires `-all` SPF for legacy DMARC-blind receivers.
- The SPF 10-lookup ceiling is a real, easily-forgotten operational hazard for large organizations.
- Dual/legacy SPF records (e.g., deprecated Sender ID `spf2.0/pra`) are a common and dangerous form of DNS technical debt.
- DKIM keys are frequently configured once and never rotated.
- Probing common DKIM selectors reveals an organization's third-party email service providers (ESPs), correlating directly with its SPF `include:` entries.
- Everything in this audit was obtained through **passive** reconnaissance (`dig`, `nslookup`, email header inspection) — the same first step a real attacker takes before targeting a domain.

## 📄 Full Report

See [`Mohammed_Rida_Task16_Report.pdf`](./Mohammed_Rida_Task16_Report.pdf) for the complete methodology, per-domain DNS evidence (screenshots), DMARC tag breakdowns, DKIM selector analysis, the correlation/risk matrix, and the end-to-end attack workflow diagram.
