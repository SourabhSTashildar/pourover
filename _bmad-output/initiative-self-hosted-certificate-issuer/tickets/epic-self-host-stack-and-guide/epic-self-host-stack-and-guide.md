---
type: epic
title: "Self-host stack and guide"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-6]
okrs: [OKR-2]
invariants: [INV-1, INV-6]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: high
---

# Self-host stack and guide

## Description

One compose file with a production profile, and a guide that covers the DNS hostname and HTTPS, reverse resolution, the EAS schema, wallet funding, backups, and changing or losing a signing key or domain. This is E09 in the PRD's epic map.

## Outcome

An operator goes from a clean checkout to a running issuer on their own server, wallet and domain by following only the README.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-2 | Downloads of the self-host release: GHCR image pulls plus release-asset downloads since v1.0.0 | 0 | 250 | 1,000 | 5,000 | GitHub package and release counts, read at the phase 2 gate | E09, E10 |

## Invariants

- **INV-1 — Key secrecy:** The system shall never write the signing private key to logs, API responses or the database.
- **INV-6 — Standalone:** The self-hosted system shall make no call to any service operated by the project maintainers.

## Done when

- A clean checkout on a fresh AWS EC2 server, following only the README, reaches a running stack with the operator's own wallet and domain (CAP-6, INV-6).
- That run issues and verifies one off-chain certificate, and one on-chain certificate on a public testnet with no real funds spent.
- That run measures the PRD's time budgets for warm verify, cold verify and bulk issue at one fixed instance size.
- The guide covers every topic the PRD names, says to keep retired keys offline, and warns that a leaked key can also cost the operator the domain if the same wallet owns it.
- The published images are countable as downloads on GitHub (OKR-2).

## Boundaries

- Non-goal: Amplify, Vercel, Supabase, ECS or Kubernetes deployments, and deployment pipelines for operators.
- Non-goal: signed images, the SBOM and the v1.0.0 tag; owner: epic-open-source-readiness-and-hardening.
- Touch point: Postgres and two Redis instances — state, queue and cache run by the operator; owner: this epic for the production stack.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E09)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-11, AD-14, AD-16, AD-18

## Notes

- Source conflict: The PRD says this epic needs E01 to E06, and also that its check measures OKR-3 to OKR-5. OKR-5 is bulk CSV, which E07 builds. The PRD's dependency list is kept here, and E07 comes earlier in the build order. Sofia's pick is to add E07 to what this epic needs. Owner: the user, before this epic is refined.
- Open question: Which EC2 instance size, test data and load-test tool do the time-budget runs use (PRD OQ-5)? Owner: this epic, before the first release candidate.
