---
type: epic
title: "Bulk CSV issuance"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-4]
okrs: [OKR-5]
invariants: [INV-3]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: medium
---

# Bulk CSV issuance

## Description

A course provider issues to a whole class at once. The file is checked in full before anything issues, and uploading it again cannot create duplicates. This is E07 in the PRD's epic map.

## Outcome

An operator uploads a CSV of up to 500 rows and gets one certificate and one share link per row, inside the time budget.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-5 | Time to issue a valid 500-row CSV, off-chain | Not measured | 5 min | 2 min | 1 min | Timed run on the reference stack, before each release | E07 |

## Invariants

- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.

## Done when

- A valid file of up to 500 rows and 512 KB issues one certificate and one share link per row (CAP-4).
- An invalid file issues nothing and lists its errors by row.
- A second upload of the same file issues no duplicates.
- A timed run can measure how long a valid 500-row file takes, off-chain (OKR-5).

## Boundaries

- Non-goal: limits above 500 rows or 512 KB in 1.0.
- Non-goal: the reference-stack run that reads the time budget; owner: epic-self-host-stack-and-guide.
- Touch point: recipient data — bulk results hold names and identifiers, which epic-recipient-data-erasure must be able to erase.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E07)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-3, AD-11, AD-13, AD-19, and the Bulk CSV convention

## Notes

- Open question: What is the CSV column layout, and which screens does bulk need (PRD OQ-10)? Owner: Sally, with this epic, at inception.
- Open question: Can a bulk upload issue on-chain, or is it off-chain only in 1.0? The PRD times the off-chain run and does not say. Owner: the user, before this epic is refined.
- Assumption: E05 and E07 both need the queue Redis (spine AD-11), and neither waits on the other. Whichever lands first adds it with the `noeviction` boot check, and the other reuses it.
