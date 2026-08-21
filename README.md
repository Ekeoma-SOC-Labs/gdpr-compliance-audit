# GDPR Compliance Audit — DataSecure Inc. (Hypothetical)

A GDPR compliance audit of a hypothetical cloud SaaS company, mapping every finding to
specific GDPR articles rather than generic principles, then prioritizing remediation by
actual regulatory fine exposure.

## Project Overview

DataSecure Inc. is a hypothetical cloud-based SaaS platform for document storage and
sharing, serving global clients including EU-based users. Because it processes personal
data of EU data subjects, it falls under GDPR's extraterritorial scope (Article 3(2))
regardless of where the company itself is established.

This audit assessed DataSecure across **13 requirement areas**, each mapped to specific
GDPR articles — spanning the Article 5 core principles, Chapter III data subject rights,
the Article 24/25/32 controller obligations, the Article 28 processor rules, and the
accountability documentation a supervisory authority expects to see (Article 30 Records
of Processing Activities, Article 33–34 breach notification, Article 35 DPIA screening,
Article 37 DPO necessity, and Article 44–49 international transfers).

**Result:** of the 13 areas assessed, 6 were rated Non-Compliant, 5 Partial, and 2
required a formal threshold assessment before a rating could be assigned.

## What This Demonstrates

- **Mapping findings to legal citations** — every finding is tied to a specific GDPR
  article, not a paraphrased principle, the way a supervisory authority or auditor
  would expect to see it documented.
- **Controller vs. processor distinction** — correctly separating DataSecure's role as
  Controller (account/registration data) from its role as Processor (personal data
  inside customer-uploaded documents), since the two carry different obligations.
- **Risk-based prioritization** — ranking remediation not by how severe a gap *sounds*,
  but by which Article 83 fine tier it falls into (up to 2% / €10M vs. up to 4% / €20M
  of global turnover).
- **Producing audit deliverables for different audiences** — a formal report for a
  hiring manager or client, a plain-English summary for interview recall, and a
  practice question set for self-testing.

## Repo Contents

| File | Purpose |
|---|---|
| `gdpr-audit-report.docx` | Formal audit report: scope, processing activity mapping, article-by-article findings, and a risk-rated remediation roadmap. |
| `explainer.md` | Plain-English summary of the project — written to be memorized and recited in an interview. |
| `interview-questions.md` | Practice interview questions and model answers based on this project. |

## Key Findings (Summary)

- **Strong:** encryption at rest and in transit; core purpose (account management) is
  lawfully scoped under Article 6(1)(b).
- **Weak:** no Records of Processing Activities (Article 30); no data retention or
  erasure policy (Article 5(1)(e) / 17); vendor contracts missing mandatory Article
  28(3) processor clauses; no documented breach-notification runbook (Article 33–34);
  no MFA on admin accounts (Article 32).
- **Unresolved:** whether a Data Protection Officer is legally required (Article 37)
  and whether international data transfers have a valid legal mechanism in place
  (Article 44–49) — both flagged as requiring formal threshold assessments rather than
  assumed either way.

## How to Use This Repo

Start with `explainer.md` for the plain-English version of the project, then read
`gdpr-audit-report.docx` for the full audit detail, and use `interview-questions.md`
to self-test recall of the key concepts.

---
*Part of Ekeoma Eneogwe's GRC portfolio — built to demonstrate practical GDPR audit
skills for SOC Analyst and GRC Analyst roles.*
