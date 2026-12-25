---
type: epic
title: "Open source readiness and hardening to 1.0"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-7]
okrs: [OKR-1, OKR-2]
invariants: [INV-1, INV-6]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: medium
---

# Open source readiness and hardening to 1.0

## Description

The last epic. The repository is already public under Apache-2.0 with a README. This epic adds the policies, the signed release and the hardening that make it a production-ready 1.0. This is E10 in the PRD's epic map.

## Outcome

Anyone can trust, adopt and contribute to a signed v1.0.0 with no known critical or high security finding.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | GitHub stars on the public repository | 0 | 100 | 500 | 1,500 | GitHub star count, read at the phase 2 gate | E10 |
| OKR-2 | Downloads of the self-host release: GHCR image pulls plus release-asset downloads since v1.0.0 | 0 | 250 | 1,000 | 5,000 | GitHub package and release counts, read at the phase 2 gate | E09, E10 |

## Invariants

- **INV-1 — Key secrecy:** The system shall never write the signing private key to logs, API responses or the database.
- **INV-6 — Standalone:** The self-hosted system shall make no call to any service operated by the project maintainers.

## Done when

- The repository has contributing and security policies and enforces DCO sign-off (CAP-7).
- v1.0.0 is tagged with all eleven epics, signed images and an SBOM (CAP-7).
- No known critical or high security finding is open.
- The release-check runs meet at least the Passable band of each PRD time budget before the tag.
- GitHub stars and downloads since v1.0.0 can be read for the phase 2 gate (OKR-1, OKR-2).

## Boundaries

- Non-goal: any release before 1.0, and anything from phase 2.
- Non-goal: the CI gate itself, which starts with the scaffold; owner: epic-sign-and-verify-one-credential. This epic adds the release parts.
- Touch point: GitHub and GHCR — star and download counts; owner: this epic.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E10)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-16, AD-17

## Notes

- Open question: Do the KMS signer, automatic recipient-data expiry, S3 badge storage with image re-encoding, and a docs site go into 1.0? Owner: this epic decides each before 1.0 (PRD, Later table).
- Assumption: The PRD's three counter-metrics, each with a limit of zero, stand until the user reacts to them (from the initiative).
