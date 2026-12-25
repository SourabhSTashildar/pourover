---
type: epic
title: "Public verify page"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-3]
okrs: [OKR-3, OKR-4]
invariants: [INV-5, INV-7, INV-10]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: medium
---

# Public verify page

## Description

The public `/verify/[certId]` page and the bounded, cached verify path behind it. An employer or a system checks a certificate without trusting the operator's word for it. This is E03 in the PRD's epic map.

## Outcome

Anyone with a share URL reads whether a certificate is valid, invalid or indeterminate and which domain issued it, with no account and no recipient identifier shown.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-3 | p95 verify response time with proof facts cached | Not measured | 500 ms | 250 ms | 100 ms | Load test on the reference stack, before each release | E03 |
| OKR-4 | p95 verify response time with no cached proof facts | Not measured | 5 s | 3 s | 2 s | Same load test | E01, E03 |

## Invariants

- **INV-5 — Issuer proof:** IF a certificate's signing address and domain are neither the active issuer identity, proven by live reverse resolution, nor a past identity still trusted when the certificate was recorded, THEN verification shall report the certificate as invalid.
- **INV-7 — Unknown is not valid:** IF the domain resolver or the chain RPC is unreachable, THEN verification shall report indeterminate, never valid.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Done when

- The page shows all three results with the issuer's domain, and an altered certificate shows `invalid` (CAP-3, INV-5, INV-7).
- A contract test fails if any field outside the allow-list appears in the public response (INV-10).
- The page prints cleanly.
- Proof facts are cached with a TTL, the certificate status is read live on every call, and the endpoint is rate limited.
- A load test can measure p95 verify time with and without cached proof facts (OKR-3, OKR-4).

## Boundaries

- Non-goal: server-rendered PDF or PNG in 1.0.
- Non-goal: the badge image on the page until epic-templates-and-single-issuance lands, and the chain link until epic-on-chain-issuance lands.
- Non-goal: the reference-stack run that reads the time budgets; owner: epic-self-host-stack-and-guide.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E03)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-4, AD-5, AD-10, AD-11, AD-20, AD-21

## Notes

- Decision: 2026-12-25 — A print-friendly layout, with no server-rendered PDF or PNG in 1.0 (PRD).
- Open question: What are the rate limits and the TTLs of cached proof facts (PRD OQ-9)? Owner: this epic, before the verify story.
