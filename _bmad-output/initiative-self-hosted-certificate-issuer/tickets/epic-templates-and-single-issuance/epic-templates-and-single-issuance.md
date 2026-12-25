---
type: epic
title: "Templates and single issuance in the dashboard"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-4]
okrs: []
invariants: [INV-3, INV-10]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: medium
---

# Templates and single issuance in the dashboard

## Description

The first issuing screens in the dashboard. An operator builds a template, issues one certificate from it, and gets back what the recipient needs. This is E06 in the PRD's epic map.

## Outcome

An operator creates a template with a badge image, issues a certificate from it, and hands over a share URL and a signed credential file.

## OKRs

None. This epic moves no OKR directly.

## Invariants

- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Done when

- A certificate issued from a template verifies (CAP-4).
- An uploaded PNG, JPEG or WebP badge is stored by its content hash, the credential carries that hash, and the verify page shows the image.
- The operator gets back the share URL and the signed credential file, and the public page never returns the file (INV-10).
- A signed-out visitor cannot issue (INV-3).

## Boundaries

- Non-goal: CSV bulk issuance; owner: epic-bulk-csv-issuance.
- Non-goal: custom per-recipient fields, external badge image URLs, SVG badges, and emailing the link.
- Touch point: the public verify page — this epic adds the badge image to it; owner: epic-public-verify-page.
- Touch point: the dashboard certificate view — also changed by epic-revocation-and-past-issuer-identities and epic-recipient-data-erasure.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E06)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-9, AD-13, AD-20

## Notes

- Decision: 2026-12-25 — Template fields. Required: name and certificate title. Optional: description, one uploaded badge image, and default public metadata (PRD).
- Decision: 2026-12-25 — A recipient's name and identifier are fixed fields at issue time. Templates define no custom per-recipient fields (PRD).
- Decision: 2026-12-25 — The operator hands over the share URL and the signed credential file (PRD).
- Assumption: The badge image needs both this epic and E03, and the PRD makes neither wait on the other. Whichever lands last shows the image on the verify page. In the current build order that is this epic.
- Open question: Which dashboard screens does this need (PRD OQ-10)? Owner: Sally, with this epic, at inception.
- Assumption: Whichever of E05, E06 and E08 lands last connects on-chain issuance to the dashboard and MCP (from the initiative). In the current build order that is E08.
