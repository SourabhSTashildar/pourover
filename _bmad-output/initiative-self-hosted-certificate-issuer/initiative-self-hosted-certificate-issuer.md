---
type: initiative
title: "Self-hosted open source certificate issuer (MVP)"
okrs: [OKR-1, OKR-2]
sources: [PROJECT_PLAN.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
risk: high
---

# Self-hosted open source certificate issuer (MVP)

## Description

Phase 1 of two. An open source project that anyone can self-host to issue verifiable certificates and badges to recipients, signed by the operator's own Unstoppable Domains identity and wallet, off-chain (EIP-712) or on-chain (EAS). Phase 1 covers the MVP and the hardening that makes it a production-ready 1.0 with no known security issues. Phase 2 is a hosted service that sells a signing identity (`sourabhtashildar.u`) to people without their own domain, priced to cover gas, with no features withheld from the open source project. Phase 2 starts only after phase 1's adoption passes the gate in Done when. Derived from `PROJECT_PLAN.md`, narrowed to one issuer identity per deployment with no plans, quotas or billing.

## Outcome

Operators with their own Unstoppable Domains name and funded wallet issue and publicly verify certificates from their own infrastructure, and adoption (OKR-1, OKR-2) tells us whether to build the hosted SaaS.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Children |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | GitHub stars on the public repository | 0 | 100 | 500 | 1,500 | GitHub star count | CAP-7 |
| OKR-2 | Downloads of the self-host release: GHCR image pulls plus release-asset downloads since v1.0.0 | 0 | 250 | 1,000 | 5,000 | GitHub package and release counts | CAP-6, CAP-7 |

## Capabilities

| ID | Capability / Workstream | Owning Children | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | Off-chain issuance: the operator's wallet signs an EIP-712 credential at no gas cost, and the credential is a self-contained signed document | — | — |
| CAP-2 | On-chain issuance: an EAS attestation holding hashes only, on the operator's chosen chain (Base or Polygon), sent by one sequential relayer with retry and a low-balance webhook alert | — | — |
| CAP-3 | Verification: REST verify endpoint and public `/verify/[certId]` page returning valid, invalid or indeterminate, with minimum-disclosure fields, a chain link and the issuer's domain through reverse resolution | — | — |
| CAP-4 | Operator dashboard: issue single and CSV bulk certificates (up to 500 rows), manage templates with uploaded badge images, revoke and erase | — | — |
| CAP-5 | MCP server: the operator's own AI agents issue and verify certificates and list templates, with scoped keys | — | — |
| CAP-6 | Self-host deployment: one-command stack with Postgres and Redis, env-driven configuration, and a setup guide for domain reverse resolution, EAS schema and wallet funding | — | OKR-2 |
| CAP-7 | Open source readiness: Apache-2.0 licence with DCO sign-off, README, contributing and security policies, signed releases with an SBOM, public release | — | OKR-1, OKR-2 |
| CAP-8 | Certificate revocation for off-chain and on-chain certificates, effective on the next verify call | — | — |
| CAP-9 | Standalone `verify` package: validates an off-chain credential with no Nest app and no database | — | — |
| CAP-10 | Operator access: Google sign-in for dashboard operators on an allow-list, and scoped API keys for REST and MCP | — | — |
| CAP-11 | Recipient data erasure: an admin deletes a recipient's personal data and its cached copies | — | — |

## Invariants

- **INV-1 — Key secrecy:** The system shall never write the signing private key to logs, API responses or the database.
- **INV-2 — Credential storage:** The system shall store only a one-way hash of each API key.
- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.
- **INV-4 — Sequential nonces:** The relayer shall submit on-chain transactions one at a time, in nonce order.
- **INV-5 — Issuer proof:** IF the signing address does not reverse-resolve to the configured domain, THEN verification shall report the certificate as invalid.
- **INV-6 — Standalone:** The self-hosted system shall make no call to any service operated by the project maintainers.
- **INV-7 — Unknown is not valid:** IF the domain resolver or the chain RPC is unreachable, THEN verification shall report indeterminate, never valid.
- **INV-8 — Instant revocation:** WHEN an admin revokes a certificate, the api shall report it as revoked on every later verify request.
- **INV-9 — No personal data on-chain:** The relayer shall never write a recipient name, identifier or personal metadata to a chain.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Done when

- A clean checkout, following only the README, reaches a running stack (API, dashboard, Postgres, Redis) with the operator's own wallet and domain, and an allow-listed Google account or the admin key signs in (CAP-6, CAP-10, INV-6).
- One off-chain and one on-chain certificate each issue and verify as signed by the operator's domain through the REST API, the dashboard and MCP Inspector, the standalone package validates the off-chain credential offline, and a CSV of up to 500 valid rows issues one certificate per row (CAP-1 to CAP-5, CAP-9, INV-5).
- The verify page marks an altered certificate invalid, marks a certificate indeterminate while the resolver is unreachable, shows an on-chain certificate's chain link, and exposes no recipient identifier (CAP-3, INV-5, INV-7, INV-10).
- After a revoke returns, the next verify call reports the certificate as revoked for both modes, and after an erase no personal data of that recipient remains in the database or cache (CAP-8, CAP-11, INV-8).
- No on-chain attestation holds personal data, shown by decoding one attestation per supported chain (CAP-2, INV-9).
- The repository is public under Apache-2.0 with a README and a tagged release. The phase 2 go decision needs OKR-1 and OKR-2 both at Good and no open critical or high security finding (CAP-7, OKR-1, OKR-2).

## Boundaries

- Non-goal: hosted SaaS, subscription tiers, billing webhooks (Razorpay or Stripe), quotas and the `get_subscription_quota` MCP tool. All parked to phase 2.
- Non-goal: issuing under `sourabhtashildar.u` for third parties, or the maintainers paying gas for others.
- Non-goal: organisations, multiple issuer identities per deployment, Supabase Auth and password login.
- Non-goal: issuer identities other than Unstoppable Domains.
- Non-goal: external badge image URLs, SVG badges and un-revoking a certificate.
- Non-goal: an issuance cap. Phase 2 revisits caps for the hosted platform.

## References

- plan — `PROJECT_PLAN.md`, sections 1–6 and 8 (architecture, setup, schema, backend, MCP, roadmap)
- plan — `PROJECT_PLAN.md`, section 7 (tiers and unit economics; phase 2 only)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, section Invariants and decisions (AD-1 to AD-20)

## Notes

- Decision: 2026-12-20 — Two phases. Phase 1 is this open source project, MVP plus hardening to a production-ready 1.0. Phase 2, the hosted signing identity, is its own later initiative and adds a subscription, not features.
- Decision: 2026-12-20 — MVP ships the REST API, public verify page, operator dashboard with CSV bulk, the MCP server, templates, and revocation.
- Decision: 2026-12-20 — Operators must own an Unstoppable Domains name. Plain Postgres, not Supabase. One issuer identity per deployment.
- Decision: 2026-12-20 — Dashboard operators sign in with Google through an environment allow-list, and REST and MCP callers use scoped API keys (spine AD-9). This replaces the earlier assumption of API-key-only sign-in.
- Decision: 2026-12-20 — Base and Polygon through environment variables, templates in the MVP, and Redis for the relayer queue, all confirmed by the user.
- Decision: 2026-12-20 — Revocation is instant: the next verify call after a revoke reports revoked, with no cached status (spine AD-4 and AD-10).
- Decision: 2026-12-20 — OKR bounds set by Winston on the user's delegation. Downloads are counted on GitHub only. The phase 2 gate is a human decision with no fixed date.
- Decision: 2026-12-20 — Apache-2.0 with a DCO sign-off and no CLA, advised by Winston and accepted by the user.
- Decision: 2026-12-20 — No issuance cap in the MVP.
- Decision: 2026-12-20 — Delegated to Winston and accepted: minimum-disclosure verify with three states, no personal data on-chain, the standalone verify package, the erasure policy, badge images as uploads, bulk CSV of 500 rows and 512 KB, and a generic low-balance webhook (spine AD-2, AD-3, AD-5, AD-10, AD-19, AD-20 and conventions).
- Parked: Phase 2 hosted service. The platform signs with `sourabhtashildar.u` for customers without a domain, absorbs the gas, and charges a subscription priced to cover it (`PROJECT_PLAN.md` section 7 is the starting point). It will need organisations, billing and quotas. Its own initiative starts after the gate in Done when.
- Assumption: The operator is the data controller of recipient data, and the project ships tooling and guidance, not legal advice.
- Assumption: A revoked certificate stays revoked in the MVP.
- Open question: What numeric targets, such as verify response time and availability, does the PRD set? Owner: John, with the user confirming.
- Open question: How does a recipient receive their certificate: an emailed link, a share URL or a downloadable signed file? Email adds an SMTP dependency for operators. Owner: John.
- Open question: Does a recipient get a visual certificate (PDF or image) or only the verify page? Owner: John.
- Open question: Which fields can a template define, and which are required? Owner: John.
- Open question: Confirm delegated attestations and a viem-only chain layer (spine AD-7 and AD-8)? Owner: the user, before the on-chain epic.
- Open question: Confirm the Node floors `>=24.24.0` and `>=26.15.1` (spine AD-18)? Owner: the user.
