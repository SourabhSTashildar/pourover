---
type: epic
title: "Recipient data erasure"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-4, CAP-11]
okrs: []
invariants: [INV-8, INV-10]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: high
---

# Recipient data erasure

## Description

A recipient asks for deletion. An admin erases their personal data and its cached copies, and verify shows the fixed text "recipient details erased" without changing its result. This is E11 in the PRD's epic map.

## Outcome

An admin deletes a recipient's personal data on request, and the certificate still verifies.

## OKRs

None. This epic moves no OKR directly.

## Invariants

- **INV-8 — Instant revocation:** WHEN an admin revokes a certificate, the api shall report it as revoked on every later verify request.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Done when

- After an erase, no personal data of that recipient remains in the database or cache (CAP-11).
- The certificate still verifies with the same result, with the fixed text and a notice that the page no longer shows who holds it (CAP-11, INV-10).
- An admin erases from the dashboard, by certificate or by identifier (CAP-4).
- A certificate revoked before or after an erase still reports revoked (INV-8).
- The docs say what erasure cannot reach: a credential file already handed over, and backups until they rotate.

## Boundaries

- Non-goal: automatic expiry of recipient data.
- Non-goal: revoking; owner: epic-revocation-and-past-issuer-identities. Erasing does not revoke.
- Touch point: bulk results — any copy of recipient data that epic-bulk-csv-issuance keeps must be erased too.
- Touch point: the dashboard certificate view — also changed by epic-revocation-and-past-issuer-identities and epic-templates-and-single-issuance.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E11)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-2, AD-3, AD-10, AD-19

## Notes

- Assumption: The operator is the data controller of recipient data, and the project ships tooling and guidance, not legal advice (from the initiative).
