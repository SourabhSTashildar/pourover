---
type: epic
title: "On-chain issuance"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-2, CAP-3, CAP-8]
okrs: []
invariants: [INV-1, INV-4, INV-5, INV-7, INV-8, INV-9]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: high
---

# On-chain issuance

## Description

One sequential relayer sends attestations and EAS revokes with retry, and warns the operator when the gas wallet runs low. The verify page gains a chain link. This is E05 in the PRD's epic map.

## Outcome

An operator issues a certificate that becomes an EAS attestation of hashes only, on Base or Polygon, and a revoke reaches the chain too.

## OKRs

None. This epic moves no OKR directly.

## Invariants

- **INV-1 — Key secrecy:** The system shall never write the signing private key to logs, API responses or the database.
- **INV-4 — Sequential nonces:** The relayer shall submit on-chain transactions one at a time, in nonce order.
- **INV-5 — Issuer proof:** IF a certificate's signing address and domain are neither the active issuer identity, proven by live reverse resolution, nor a past identity still trusted when the certificate was recorded, THEN verification shall report the certificate as invalid.
- **INV-7 — Unknown is not valid:** IF the domain resolver or the chain RPC is unreachable, THEN verification shall report indeterminate, never valid.
- **INV-8 — Instant revocation:** WHEN an admin revokes a certificate, the api shall report it as revoked on every later verify request.
- **INV-9 — No personal data on-chain:** The relayer shall never write a recipient name, identifier or personal metadata to a chain.

## Done when

- An on-chain certificate issues and verifies on Base and on Polygon, and the verify page shows its chain link (CAP-2, CAP-3, INV-5).
- Decoding one attestation per chain shows no personal data (INV-9).
- An unreachable RPC makes an on-chain certificate `indeterminate`, never `valid` (INV-7).
- A relayer killed mid-job does not attest twice, and transactions go out one at a time in nonce order (INV-4).
- A revoke reports at once from the database and also sends an EAS revoke (CAP-8, INV-8).
- A low gas balance sends the webhook, a log line and a metric, and never blocks issuance (CAP-2).

## Boundaries

- Non-goal: a KMS signer, named alert channels and an issuance cap.
- Touch point: EVM chain and EAS contracts — attestations, revokes and reads through the operator's RPC provider; owner: this epic.
- Touch point: alert webhook — a low-balance JSON POST to the operator's channel; owner: this epic.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E05)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-3, AD-4, AD-6, AD-7 (proposed), AD-8, AD-11, AD-21

## Notes

- Open question: Does the user confirm delegated attestations (PRD OQ-1, spine AD-7)? Owner: the user. This epic does not start before the answer.
- Open question: Which block depth per chain counts as confirmed (PRD OQ-7)? Owner: this epic, before the relayer story.
- Open question: What does verify report for an on-chain certificate the relayer has not confirmed (PRD OQ-11)? Owner: this epic with E03, before the verify story.
- Open question: How does the relayer revoke an attestation made with a retired key, and what happens to queued jobs when a key is retired (PRD OQ-14)? Owner: this epic, before the on-chain revoke story.
- Assumption: Whichever of E05, E06 and E08 lands last connects on-chain issuance to the dashboard and MCP (from the initiative). In the current build order that is E08.
- Assumption: E05 and E07 both need the queue Redis (spine AD-11), and neither waits on the other. Whichever lands first adds it with the `noeviction` boot check, and the other reuses it.
