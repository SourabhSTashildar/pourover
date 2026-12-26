---
type: epic
title: "Sign and verify one credential"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-1, CAP-3, CAP-9, CAP-10]
okrs: [OKR-4]
invariants: [INV-1, INV-2, INV-3, INV-5, INV-6, INV-7, INV-10]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: high
---

# Sign and verify one credential

## Description

The first and riskiest path: sign a credential, verify it, and prove the issuer's domain through reverse resolution. It covers off-chain issuance, the REST part of verification, the standalone `verify` package and the bootstrap admin key. It also scaffolds the monorepo that every later epic builds on. This is E01 in the PRD's epic map.

## Outcome

An operator with a domain and a wallet issues one off-chain certificate through the REST API and verifies it as signed by their domain, and a developer validates the credential file offline.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-4 | p95 verify response time with no cached proof facts | Not measured | 5 s | 3 s | 2 s | Same load test | E01, E03 |

## Invariants

- **INV-1 — Key secrecy:** The system shall never write the signing private key to logs, API responses or the database.
- **INV-2 — Credential storage:** The system shall store only a one-way hash of each API key.
- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.
- **INV-5 — Issuer proof:** IF a certificate's signing address and domain are neither the active issuer identity, proven by live reverse resolution, nor a past identity still trusted when the certificate was recorded, THEN verification shall report the certificate as invalid.
- **INV-6 — Standalone:** The self-hosted system shall make no call to any service operated by the project maintainers.
- **INV-7 — Unknown is not valid:** IF the domain resolver or the chain RPC is unreachable, THEN verification shall report indeterminate, never valid.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Done when

- An operator issues one off-chain certificate over REST with the bootstrap admin key, and the verify call returns `valid` with the operator's domain. A request with no valid key is rejected before any signing (CAP-1, CAP-3, CAP-10, INV-3, INV-5).
- An altered certificate returns `invalid`, and an unreachable resolver returns `indeterminate`. The response holds no recipient identifier (INV-5, INV-7, INV-10).
- The signing key never appears in logs, responses or the database, and the admin key is stored only as a hash (INV-1, INV-2).
- The standalone package validates the credential file with no Nest app, no database and no network, and reports `revocationChecked: false` and `issuerChecked: false` (CAP-9).
- The signed document on the certificate row holds a salted commitment and no personal data, and the row stores the domain and signing address it was issued with.
- The scaffold settles whether TypeScript 7 works with the NestJS 12 tooling and whether the Unstoppable Domains library has a reverse lookup, and records the fallback if either fails.

## Boundaries

- Non-goal: Google sign-in, and creating, viewing or revoking keys beyond the first admin key; owner: epic-operator-access.
- Non-goal: the public verify page, the proof-facts cache and rate-limit numbers; owner: epic-public-verify-page.
- Non-goal: revocation and changes to the issuer identity list; owner: epic-revocation-and-past-issuer-identities. This epic only records the active identity.
- Touch point: Unstoppable Domains resolution — reverse lookup behind the `IdentityResolver` port; owner: this epic.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E01)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-1, AD-2, AD-3, AD-5, AD-8, AD-9, AD-10, AD-12, AD-13, AD-16, AD-17, AD-18, AD-21

## Notes

- Decision: 2026-12-25 — The operator signs a document that holds no personal data, only a salted fingerprint of it. The certificate record keeps that document and its signature from the first issuance, so the proof survives erasure (spine AD-2 and AD-3).
- Decision: 2026-12-25 — Each certificate stores the domain and signing address it was issued with, and the issuer identity list starts with the active one (spine AD-21).
- Assumption: This epic fixes the certificate state names, and E04 and E05 reuse them (from the initiative).
- Open question: What are the typed-data field list and version rules (PRD OQ-6)? Owner: this epic, before the first issuance story.
