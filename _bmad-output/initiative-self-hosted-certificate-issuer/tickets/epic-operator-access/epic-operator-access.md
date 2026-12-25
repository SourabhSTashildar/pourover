---
type: epic
title: "Operator access"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-10]
okrs: []
invariants: [INV-2, INV-3]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: high
---

# Operator access

## Description

People sign in to the dashboard with an allow-listed Google account, and programs use scoped API keys. This epic also brings the first dashboard shell, which the later dashboard epics extend. This is E02 in the PRD's epic map.

## Outcome

An allow-listed operator signs in to the dashboard with Google and manages scoped API keys, and nobody else gets in.

## OKRs

None. This epic moves no OKR directly.

## Invariants

- **INV-2 — Credential storage:** The system shall store only a one-way hash of each API key.
- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.

## Done when

- An allow-listed Google account signs in, and any other account is refused (CAP-10).
- With no Google client configured, the first admin key signs in to the dashboard (CAP-10).
- An operator creates a scoped key, sees its value once, and finds only a hash of it in the database (INV-2).
- A revoked key is rejected at the next call, and a key without the needed scope is refused before any signing (INV-3).

## Boundaries

- Non-goal: the CLI command that creates the first admin key; owner: epic-sign-and-verify-one-credential.
- Non-goal: passwords, self sign-up, generic OIDC login, and editing the allow-list in the app.
- Touch point: Google OAuth — operator sign-in through the operator's own client; owner: this epic.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E02)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-9, AD-13, AD-15

## Notes

- Open question: What are the scope matrix, CSRF handling and session lifetimes (PRD OQ-8)? Owner: this epic, before the dashboard login story.
