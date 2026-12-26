---
type: epic
title: "MCP server"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-5]
okrs: []
invariants: [INV-2, INV-3, INV-10]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
risk: medium
---

# MCP server

## Description

The api serves MCP at `/mcp` with the tools `issue_certificate`, `verify_certificate` and `list_templates`. The tools call the same use cases as REST, and agents are treated as untrusted. This is E08 in the PRD's epic map.

## Outcome

An operator's AI agent issues and verifies certificates and lists templates with a scoped key, and can do nothing beyond that key's scopes.

## OKRs

None. This epic moves no OKR directly.

## Invariants

- **INV-2 — Credential storage:** The system shall store only a one-way hash of each API key.
- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Done when

- MCP Inspector completes a call to each of the three tools (CAP-5).
- A key without the `issue` scope is refused before any signing (INV-3).
- `verify_certificate` returns no recipient identifier or private metadata (INV-10).

## Boundaries

- Non-goal: the `get_subscription_quota` tool and any issuance cap.
- Non-goal: creating or managing keys; owner: epic-operator-access.
- Touch point: AI agents — untrusted callers with a scoped, rate-limited key; owner: this epic.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E08)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-9, AD-13, AD-15

## Notes

- Open question: Does MCP expose a revoke tool (PRD OQ-4)? Owner: this epic.
- Assumption: Whichever of E05, E06 and E08 lands last connects on-chain issuance to the dashboard and MCP (from the initiative). In the current build order that is E08.
