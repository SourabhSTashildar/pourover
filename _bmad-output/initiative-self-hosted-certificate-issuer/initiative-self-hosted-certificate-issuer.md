---
type: initiative
title: "Self-hosted open source certificate issuer (MVP)"
okrs: [OKR-1, OKR-2, OKR-3, OKR-4, OKR-5]
sources: [PROJECT_PLAN.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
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
| OKR-1 | GitHub stars on the public repository | 0 | 100 | 500 | 1,500 | GitHub star count, read at the phase 2 gate | E10 |
| OKR-2 | Downloads of the self-host release: GHCR image pulls plus release-asset downloads since v1.0.0 | 0 | 250 | 1,000 | 5,000 | GitHub package and release counts, read at the phase 2 gate | E09, E10 |
| OKR-3 | p95 verify response time with proof facts cached | Not measured | 500 ms | 250 ms | 100 ms | Load test on the reference stack, before each release | E03 |
| OKR-4 | p95 verify response time with no cached proof facts | Not measured | 5 s | 3 s | 2 s | Same load test | E01, E03 |
| OKR-5 | Time to issue a valid 500-row CSV, off-chain | Not measured | 5 min | 2 min | 1 min | Timed run on the reference stack, before each release | E07 |

## Capabilities

| ID | Capability / Workstream | Owning Children | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | Off-chain issuance: the operator's wallet signs an EIP-712 credential at no gas cost, and the credential is a self-contained signed document | E01 | — |
| CAP-2 | On-chain issuance: an EAS attestation holding hashes only, on the operator's chosen chain (Base or Polygon), sent by one sequential relayer with retry and a low-balance webhook alert | E05 | — |
| CAP-3 | Verification: REST verify endpoint and public `/verify/[certId]` page returning valid, invalid or indeterminate, with minimum-disclosure fields, a chain link and the issuer's domain through reverse resolution, or through a record of past issuer identities after a key or domain change | E01, E03, E04, E05 | OKR-3, OKR-4 |
| CAP-4 | Operator dashboard: issue single and CSV bulk certificates (up to 500 rows), manage templates with uploaded badge images, revoke and erase | E04, E06, E07, E11 | OKR-5 |
| CAP-5 | MCP server: the operator's own AI agents issue and verify certificates and list templates, with scoped keys | E08 | — |
| CAP-6 | Self-host deployment: one-command stack with Postgres and Redis, env-driven configuration, and a setup guide for the DNS hostname and HTTPS, domain reverse resolution, EAS schema and wallet funding | E09 | OKR-2 |
| CAP-7 | Open source readiness: Apache-2.0 licence with DCO sign-off, README, contributing and security policies, signed releases with an SBOM, public release | E10 | OKR-1, OKR-2 |
| CAP-8 | Certificate revocation for off-chain and on-chain certificates, effective on the next verify call | E04, E05 | — |
| CAP-9 | Standalone `verify` package: validates an off-chain credential with no Nest app and no database | E01 | — |
| CAP-10 | Operator access: Google sign-in for dashboard operators on an allow-list, and scoped API keys for REST and MCP | E01, E02 | — |
| CAP-11 | Recipient data erasure: an admin deletes a recipient's personal data and its cached copies | E11 | — |

## Invariants

- **INV-1 — Key secrecy:** The system shall never write the signing private key to logs, API responses or the database.
- **INV-2 — Credential storage:** The system shall store only a one-way hash of each API key.
- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.
- **INV-4 — Sequential nonces:** The relayer shall submit on-chain transactions one at a time, in nonce order.
- **INV-5 — Issuer proof:** IF a certificate's signing address and domain are neither the active issuer identity, proven by live reverse resolution, nor a past identity still trusted when the certificate was recorded, THEN verification shall report the certificate as invalid.
- **INV-6 — Standalone:** The self-hosted system shall make no call to any service operated by the project maintainers.
- **INV-7 — Unknown is not valid:** IF the domain resolver or the chain RPC is unreachable, THEN verification shall report indeterminate, never valid.
- **INV-8 — Instant revocation:** WHEN an admin revokes a certificate, the api shall report it as revoked on every later verify request.
- **INV-9 — No personal data on-chain:** The relayer shall never write a recipient name, identifier or personal metadata to a chain.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Done when

- A clean checkout on a fresh AWS EC2 server, following only the README, reaches a running stack (API, dashboard, Postgres, Redis) with the operator's own wallet and domain, and an allow-listed Google account or the admin key signs in (CAP-6, CAP-10, INV-6).
- One off-chain and one on-chain certificate each issue and verify as signed by the operator's domain through the REST API, the dashboard and MCP Inspector, the standalone package validates the off-chain credential offline, and a CSV of up to 500 valid rows issues one certificate per row (CAP-1 to CAP-5, CAP-9, INV-5).
- The verify page marks an altered certificate invalid, marks a certificate indeterminate while the resolver is unreachable, shows an on-chain certificate's chain link, and exposes no recipient identifier (CAP-3, INV-5, INV-7, INV-10).
- After a revoke returns, the next verify call reports the certificate as revoked for both modes, and after an erase no personal data of that recipient remains in the database or cache and the certificate still verifies (CAP-8, CAP-11, INV-8).
- After a recorded key change an older certificate stays valid, and after a key is marked compromised a certificate recorded since the leak is invalid (CAP-3, INV-5).
- No on-chain attestation holds personal data, shown by decoding one attestation per supported chain (CAP-2, INV-9).
- Before v1.0.0, the reference-stack runs meet at least the Passable band for warm verify, cold verify and bulk issue (CAP-3, CAP-4, OKR-3, OKR-4, OKR-5).
- The repository is public under Apache-2.0 with a README and a tagged v1.0.0 that includes all eleven epics. The phase 2 go decision needs OKR-1 and OKR-2 both at Good and no open critical or high security finding (CAP-7, OKR-1, OKR-2).

## Boundaries

- Non-goal: hosted SaaS, subscription tiers, billing webhooks (Razorpay or Stripe), quotas and the `get_subscription_quota` MCP tool. All parked to phase 2.
- Non-goal: issuing under `sourabhtashildar.u` for third parties, or the maintainers paying gas for others.
- Non-goal: organisations, multiple issuer identities per deployment, Supabase Auth and password login.
- Non-goal: issuer identities other than Unstoppable Domains.
- Non-goal: platform-specific deployments (Amplify, Vercel, Supabase, ECS, Kubernetes) and deployment pipelines for operators.
- Non-goal: external badge image URLs, SVG badges and un-revoking a certificate.
- Non-goal: an issuance cap. Phase 2 revisits caps for the hosted platform.
- Touch point: Unstoppable Domains resolution — reverse lookup of the signing address; owner: epic-sign-and-verify-one-credential.
- Touch point: Google OAuth — operator sign-in; owner: epic-operator-access.
- Touch point: EVM chain, EAS contracts and the alert webhook — attestations, revokes, reads and the low-balance alert; owner: epic-on-chain-issuance.
- Touch point: AI agents through MCP — tool calls with a scoped key; owner: epic-mcp-server.
- Touch point: Postgres and two Redis instances — run by the operator; owner: epic-self-host-stack-and-guide.
- Touch point: GitHub and GHCR — star and download counts; owner: epic-open-source-readiness-and-hardening.

## References

- plan — `PROJECT_PLAN.md`, sections 1–6 and 8 (architecture, setup, schema, backend, MCP, roadmap)
- plan — `PROJECT_PLAN.md`, section 7 (tiers and unit economics; phase 2 only)
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, section Invariants and decisions (AD-1 to AD-21)
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, sections OKRs, Journeys, Epic map (E01 to E11), Deferred decisions and risks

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
- Decision: 2026-12-25 — The repository is public from the design stage, and nothing is released before 1.0. All eleven epics and the hardening ship in that first release. This replaces the earlier decision that nothing is public before 1.0 (user).
- Decision: 2026-12-25 — The user confirmed the four journeys and the split into E01 to E11, with E01 (sign and verify one credential) first.
- Decision: 2026-12-25 — From the PRD: a recipient gets a share URL and a signed credential file from the operator. The verify page prints cleanly, with no server-rendered PDF or PNG in 1.0.
- Decision: 2026-12-25 — From the PRD: a template requires a name and a certificate title. Description, badge image and default public metadata are optional, with no custom per-recipient fields.
- Decision: 2026-12-25 — From the PRD: time budgets for verify and bulk issue (OKR-3 to OKR-5) are measured on a reference stack. No uptime target, because the operator's infrastructure decides it.
- Decision: 2026-12-25 — viem is the only chain library (spine AD-8), confirmed by the user.
- Decision: 2026-12-25 — Caddy is the TLS reverse proxy in the compose stack (spine AD-14), chosen by the user.
- Decision: 2026-12-25 — The project ships as containers, and the compose stack on a Docker host is the only supported deployment. Operators choose their own host and pipeline. Each release is checked on a fresh AWS EC2 server (spine AD-14 and AD-16), confirmed by the user.
- Decision: 2026-12-25 — The Node floors are `>=24.24.0 <25 || >=26.15.1` (spine AD-18), confirmed by the user.
- Decision: 2026-12-25 — The PRD is the source of truth for product requirements, and the spine for technical decisions. `PROJECT_PLAN.md` is the original input, kept for history (user).
- Decision: 2026-12-25 — Release checks spend no real funds on gas. The on-chain certificate in each release check uses a public testnet (spine AD-16), decided by the user.
- Decision: 2026-12-25 — The reference stack for OKR-3 to OKR-5 is the release-check EC2 server, always at one fixed instance size, decided by the user.
- Decision: 2026-12-25 — The operator signs a document that holds a salted fingerprint of the recipient's data, not the data itself. That document, its hash, the signature and the signing address stay on the certificate row after erasure (spine AD-2 and AD-3, closes PRD OQ-12), decided by the user.
- Decision: 2026-12-25 — Erasure does not change the verify result, off-chain or on-chain. A credential file the recipient kept still validates (spine AD-19), decided by the user.
- Decision: 2026-12-25 — Each certificate stores its domain and signing address and is checked against a list of issuer identities. A recorded key or domain change keeps older certificates valid, and an unrecorded one makes them invalid. The list is in 1.0, with command-line steps in E04 (spine AD-21, closes PRD OQ-13), decided by the user.
- Decision: 2026-12-25 — After a key leak, certificates recorded before the leak stay valid with a warning, and later ones are invalid and reissued. The recorded time decides, never the date in the certificate (spine AD-21), decided by the user.
- Decision: 2026-12-25 — INV-5 is reworded to cover past issuer identities, approved by the user.
- Decision: 2026-12-25 — The README states that the operator is the data controller for the recipient data they hold, and that nothing in the project is legal advice. The user approved the wording (closes PRD OQ-3).
- Decision: 2026-12-25 — The initiative is sliced into the PRD's eleven epics with their names, scope and dependencies unchanged. The build order is E01 to E09, then E11, then E10, because the 1.0 release needs every other epic.
- Decision: 2026-12-27 — From the E01 Epic PRD: the signed document has an optional description, which is public and survives erasure (spine AD-2, AD-10 and AD-19, closes PRD OQ-6), decided by the user.
- Decision: 2026-12-27 — From the E01 Epic PRD: an operator may set a past issue date but not a future one, and verify also shows the recorded time, decided by the user.
- Decision: 2026-12-27 — From the E01 Epic PRD: every issue request checks the issuer domain live, and issuing stops while the lookup is down (spine AD-21), decided by the user.
- Decision: 2026-12-27 — E01 aims for the Good band of OKR-4, decided by the user.
- Decision: 2026-12-27 — The verify response shows public metadata and names the verification result (spine AD-10), decided by the user.
- Decision: 2026-12-27 — Verify reports `invalid` when the stored recipient data does not match the signed commitment (spine AD-5), decided by the user.
- Decision: 2026-12-27 — The user confirmed the E01 Epic PRD's assumptions, including the field limits, version rules and the certificate state names `queued`, `issued` and `revoked`, which E04 and E05 reuse.
- Decision: 2026-12-27 — From the E01 technical design: recipient data is fingerprinted as typed data with metadata in canonical JSON. `Pourover` is the permanent name inside every signature. Decided by the user (E01 design, AD-22 and AD-23).
- Decision: 2026-12-27 — The domain lookup reads the Unstoppable Domains registry contracts on Ethereum, Polygon and Base through the operator's own RPC endpoints, because new operators cannot get an Unstoppable Domains API key. A match on any chain proves the domain, and a silent chain without a match is an outage. Settled by Winston at the user's request (spine AD-21, E01 design, AD-24).
- Decision: 2026-12-27 — From the E01 technical design: TypeScript 6.0.3 replaces 7.1.2 until the lint and test tools support 7 (spine Stack, E01 design, AD-28).
- Parked: Phase 2 hosted service. The platform signs with `sourabhtashildar.u` for customers without a domain, absorbs the gas, and charges a subscription priced to cover it (`PROJECT_PLAN.md` section 7 is the starting point). It will need organisations, billing and quotas. Its own initiative starts after the gate in Done when.
- Assumption: The operator is the data controller of recipient data, and the project ships tooling and guidance, not legal advice.
- Assumption: A revoked certificate stays revoked in the MVP.
- Assumption: The PRD's three counter-metrics, each with a limit of zero, stand until the user reacts to them.
- Assumption: Whichever of E05, E06 and E08 lands last connects on-chain issuance to the dashboard and MCP.
- Open question: Confirm delegated attestations (spine AD-7)? Owner: the user, before E05 starts.
- Open question: How does the relayer revoke an attestation made with a retired key, and what happens to on-chain jobs still queued when a key is retired? Owner: E05, before the on-chain revoke story.
- Open question: What does verify report for an on-chain certificate the relayer has not confirmed? Owner: E05 with E03, before the verify story.
- Open question: Which EC2 instance size, test data and load-test tool do the OKR-3 to OKR-5 measurements use? Owner: E09, before the first release candidate.
- Open question: Does MCP expose a revoke tool? Owner: E08.
- Open question: Epic-level details (confirmation depth, access details, verify limits, screens and CSV columns) are OQ-7 to OQ-10 in the PRD. Owner: the epic each row names.
