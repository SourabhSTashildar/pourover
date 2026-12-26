---
type: epic
title: "Revocation and past issuer identities"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-3, CAP-4, CAP-8]
okrs: []
invariants: [INV-5, INV-8]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: high
---

# Revocation and past issuer identities

## Description

The operator corrects mistakes. An admin revokes an off-chain certificate in the dashboard or the API, and records a retired or compromised signing key so older certificates keep the right result. This is E04 in the PRD's epic map.

## Outcome

An admin revokes a certificate and every later verify call says so, and a recorded key or domain change keeps older certificates on the right result.

## OKRs

None. This epic moves no OKR directly.

## Invariants

- **INV-5 — Issuer proof:** IF a certificate's signing address and domain are neither the active issuer identity, proven by live reverse resolution, nor a past identity still trusted when the certificate was recorded, THEN verification shall report the certificate as invalid.
- **INV-8 — Instant revocation:** WHEN an admin revokes a certificate, the api shall report it as revoked on every later verify request.

## Done when

- After a revoke returns, the next verify call reports revoked, and nothing cached contradicts it (CAP-8, INV-8).
- An admin revokes from the dashboard and from the API (CAP-4, CAP-8).
- After a recorded key change, an older certificate stays valid with a notice (CAP-3, INV-5).
- After a key is marked compromised, a certificate recorded since the leak is invalid, and one recorded before it is valid with a warning (CAP-3, INV-5).

## Boundaries

- Non-goal: the EAS revoke transaction and retired keys on the chain; owner: epic-on-chain-issuance.
- Non-goal: un-revoking a certificate, and a dashboard screen for identity changes in 1.0.
- Non-goal: erasing recipient data; owner: epic-recipient-data-erasure. Revoking and erasing are separate actions.
- Touch point: the dashboard certificate view — also changed by epic-templates-and-single-issuance and epic-recipient-data-erasure.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E04)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-4, AD-5, AD-10, AD-21

## Notes

- Decision: 2026-12-25 — Two command-line steps, one to retire an issuer identity and one to mark it compromised, with no dashboard screen in 1.0. Results for each case are in spine AD-21 (PRD).
- Assumption: A revoked certificate stays revoked in the MVP (from the initiative).
