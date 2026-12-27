---
title: "PRD: Self-hosted open source certificate issuer (MVP)"
template: prd
label: "Initiative PRD"
version: 1.8.0
status: final
created: 2026-12-20
updated: 2026-12-27
sources:
  - ../initiative-self-hosted-certificate-issuer.md
  - ../arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md
  - ../../../PROJECT_PLAN.md
  - ../../../CLAUDE.md
---

# PRD: Self-hosted open source certificate issuer (MVP)

## Table of Contents

- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Capabilities Matrix](#capabilities-matrix)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)

## Problem and users

Product, architects and coding agents read this. This PRD is the source of truth for product requirements: scope, OKRs, journeys and epics. [The architecture spine](../arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md) is the source of truth for technical decisions. [The initiative](../initiative-self-hosted-certificate-issuer.md) tracks the work and follows both. [PROJECT_PLAN.md](../../../PROJECT_PLAN.md) is the original input, kept for history.

**Problem.** An organisation that issues certificates or badges needs a recipient, an employer or a system to check them without trusting a database the issuer controls, and without paying a hosted vendor.

**What this is.** Phase 1 of two: an open source issuer that anyone can self-host. The operator signs with their own Unstoppable Domains identity and wallet. Certificates are off-chain (EIP-712) or on-chain (EAS). Phase 2, a hosted signing identity for people without a domain, starts only after the adoption gate in the initiative. Phase 1 builds none of it.

**Who it serves.**

| Who | Job | Notes |
| --- | --- | --- |
| Course provider (first operator) | Issue branded certificates to many learners, in bulk, and have anyone verify them | Wants badge images and templates |
| Company developer (second operator) | Run an internal issuer on company infrastructure and call it from internal systems or AI agents | Uses scoped API keys, private metadata and MCP. Sign-in is Google-only in phase 1 |
| Recipient | Hold a certificate and share it | Gets a share URL and a signed credential file from the operator |
| Verifier | Check a certificate with no account | Uses the public verify page, the REST verify call or the `verify` package |

**Non-users.** People with no Unstoppable Domains name or funded wallet (phase 2). Issuers that need another identity provider.

## OKRs

**Objective A: People adopt the project.** [Carried from the initiative](../initiative-self-hosted-certificate-issuer.md#okrs).

**Objective B: Verification and bulk issuing stay inside stated time budgets.** A self-host project cannot promise uptime, because the operator's infrastructure decides it. The release check measures these budgets instead, on a reference stack: the compose stack on the release-check EC2 server, always at one fixed instance size.

| ID | Measure | Baseline | Passable | Good | Excellent | How measured, when read | Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 **Stars** | GitHub stars on the public repository | 0 | 100 | 500 | 1,500 | GitHub star count, read at the phase 2 gate | E10 |
| OKR-2 **Downloads** | GHCR image pulls plus release-asset downloads since v1.0.0 | 0 | 250 | 1,000 | 5,000 | GitHub package and release counts, read at the phase 2 gate | E09, E10 |
| OKR-3 **Warm verify** | p95 verify response time with proof facts cached | Not measured | 500 ms | 250 ms | 100 ms | Load test on the reference stack, before each release | E03 |
| OKR-4 **Cold verify** | p95 verify response time with no cached proof facts (chain RPC and domain lookup) | Not measured | 5 s | 3 s | 2 s | Same load test | E01, E03 |
| OKR-5 **Bulk issue** | Time to issue a valid 500-row CSV, off-chain | Not measured | 5 min | 2 min | 1 min | Timed run on the reference stack, before each release | E07 |

On-chain confirmation time depends on the chain, so no key result covers it. INV-8 already fixes revocation latency.

**Counter-metrics.** [ASSUMPTION: my proposal, not yet reacted to.]

| Keeps honest | Counter-metric | Limit |
| --- | --- | --- |
| OKR-3, OKR-4 | Verify calls that report a revoked certificate as valid after the revoke returns | 0 |
| OKR-5 | Duplicate certificates after a CSV is uploaded twice | 0 |
| OKR-1, OKR-2 | Open critical or high security findings at the phase 2 gate | 0 |

## Scope and non-goals

**In now.** The eleven capabilities (CAP-1 to CAP-11). These product calls settle what the recipient gets:

- A recipient gets a **share URL** (the public verify page) and a **signed credential file**. The operator hands both over. The credential file holds the recipient's name and identifier, so only the operator's dashboard, API and bulk result return it. The public page never does (INV-10).
- The verify page has a **print-friendly layout** and shows the template's badge image.
- A template defines its fields (see E06). A recipient's name and identifier are fixed fields at issue time. Templates define no custom per-recipient fields.

**Later, with what brings it in.**

| Item | What brings it in |
| --- | --- |
| Email delivery of the link (needs SMTP in every setup) | First self-host feedback |
| Server-rendered PDF or PNG export | A way to produce it without a headless renderer or unerasable files |
| Certificate expiry date | Operators ask, and a verify state for expired is decided |
| Generic OIDC login, for companies without Google | Company adopters ask |
| KMS signer, automatic recipient-data expiry, S3 badge storage with image re-encoding, docs site | E10 decides each one before 1.0 ([spine](../arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md#explicitly-deferred-decisions)) |
| Named alert channels, higher CSV limits | First self-host feedback, or adopters hitting the 500-row limit |

**Never in phase 1.**

- Hosted SaaS, subscription tiers, billing webhooks, quotas and the `get_subscription_quota` MCP tool. Parked to phase 2.
- Issuing under `sourabhtashildar.u` for third parties, or the maintainers paying gas for others.
- Organisations, several issuer identities per deployment, Supabase Auth and password login.
- Issuer identities other than Unstoppable Domains.
- Platform-specific deployments (Amplify, Vercel, Supabase, ECS, Kubernetes) and deployment pipelines for operators.
- External badge image URLs, SVG badges and un-revoking a certificate.
- An issuance cap. Phase 2 revisits caps.

**First release.** The repository is public from the design stage, and nothing is released before 1.0 (user, 2026-12-25). All eleven epics and the hardening ship in that first release. E07 (bulk CSV) and E08 (MCP) could have waited without breaking the core journey. The cost of keeping them is that feedback from other self-hosters arrives only after 1.0.

## Invariants

Carried from [the initiative](../initiative-self-hosted-certificate-issuer.md#invariants). No new invariant came out of this PRD's product calls. The user approved new wording for INV-5 on 2026-12-25.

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

## Shared nouns and seams

| Noun | What it is | States | Record held by |
| --- | --- | --- | --- |
| Certificate | One issued certificate, off-chain or on-chain | queued (on-chain, awaiting relayer), issued, revoked. E01 fixes these names, and E04 and E05 reuse them | Postgres |
| Credential | A signed EIP-712 document with a version and no personal data, plus the personal part it commits to. It is the source of truth | immutable | Postgres `certificate` row (signed document) and `recipient` row (personal part), and the recipient's file (both) |
| Recipient | The person's name, identifier, lookup hash, salt and metadata | present, erased | Postgres `recipient` row |
| Template | Name, title, description, badge image and default public metadata | active | Postgres |
| Badge image | An uploaded PNG, JPEG or WebP, stored by content hash | immutable | Postgres |
| Issuer identity | The operator's domain and its signing address. Past ones stay on record | active, retired, compromised | Postgres, the environment (active one) and Unstoppable Domains |
| Attestation | The EAS record of hashes only, with its attempt history (ChainTx) | pending, submitted, confirmed, failed, replaced | Chain, and Postgres |
| API key | A scoped key (`read`, `issue`, `revoke`, `admin`), stored as a hash | active, revoked | Postgres |
| Operator | An allow-listed Google account | allowed, removed | Environment allow-list, and Postgres |
| Verification result | `valid`, `invalid` or `indeterminate` | computed on every call | Not stored |
| Audit event | An id-only record of an issue, revoke or key change | immutable | Postgres |

```mermaid
erDiagram
  ISSUER_IDENTITY ||--o{ CERTIFICATE : "signs"
  CERTIFICATE ||--|| RECIPIENT : "personal data of"
  CERTIFICATE }o--o| TEMPLATE : "issued from"
  TEMPLATE }o--o| BADGE_IMAGE : "shows"
  CERTIFICATE ||--o{ ATTESTATION : "attempts"
  API_KEY ||--o{ AUDIT_EVENT : "acts in"
  OPERATOR ||--o{ AUDIT_EVENT : "acts in"
  CERTIFICATE ||--o{ AUDIT_EVENT : "subject of"
```

**Seams.**

| System outside this work | What crosses | Other side owned by |
| --- | --- | --- |
| Unstoppable Domains resolution | Reverse lookup of the signing address to the domain | Unstoppable Domains |
| EVM chain and EAS contracts | Attestations, revocations and reads | The operator's RPC provider, and EAS |
| Google OAuth | Operator sign-in | The operator's own OAuth client |
| Postgres and two Redis instances | State, queue, cache | The operator |
| Alert webhook | A low-balance JSON POST | The operator's chosen channel |
| AI agents through MCP | Tool calls with a scoped key. Agents are untrusted | The operator |
| GitHub and GHCR | Star and download counts | GitHub |

```mermaid
flowchart LR
  OP["operator, agent, verifier"] --> API["api and web"]
  API --> DB[("Postgres and Redis")]
  API --> UD["Unstoppable Domains"]
  API --> CH["EVM chain with EAS"]
  REL["relayer"] --> CH
  REL --> DB
  API --> G["Google OAuth"]
  REL --> WH["alert webhook"]
```

## Journeys

**UJ-1 — Course provider issues its first certificates.** The operator starts with a clone of the repository, an Unstoppable Domains name, a funded wallet, and a DNS hostname that points at their server. The hostname serves the public verify page over HTTPS. The Unstoppable Domains name proves who issued the certificate and cannot replace the hostname. They end with certificates in their learners' hands.

| Step | Epic |
| --- | --- |
| Follow the README to a running stack with their own domain and wallet | E09 |
| Sign in with an allow-listed Google account, or the first admin key | E01, E02 |
| Create a template with a badge image | E06 |
| Issue one certificate, then a CSV of up to 500 rows | E06, E07 |
| Hand each learner a share URL and a signed credential file | E06, E07 |

**UJ-2 — A verifier checks a certificate.** A learner shares the URL. An employer or a system checks it with no account.

| Step | Epic |
| --- | --- |
| Open the verify page and read valid, invalid or indeterminate, with the issuer's domain | E03 |
| Follow the chain link for an on-chain certificate | E05 |
| Print the page | E03 |
| A developer validates the credential file offline with the `verify` package, which cannot see revocations and says so | E01 |

**UJ-3 — The operator corrects a mistake.**

| Step | Epic |
| --- | --- |
| An admin revokes a certificate, and the next verify call reports revoked | E04 |
| An on-chain certificate also gets an EAS revoke | E05 |
| A recipient asks for deletion, and an admin erases their personal data | E11 |
| The operator changes key or domain, or a key leaks, and records it so that older certificates keep the right result | E04 |

**UJ-4 — A company developer wires an internal system or an AI agent to the issuer.**

| Step | Epic |
| --- | --- |
| Create a scoped key with `issue` and `read` | E02 |
| Call REST or an MCP tool to issue and verify | E01, E08 |
| Receive a low-balance alert on the generic webhook | E05 |

## Capabilities Matrix

| ID | Capability | Owning Epics | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | Off-chain issuance | E01 | — |
| CAP-2 | On-chain issuance | E05 | — |
| CAP-3 | Verification: REST and public page | E01, E03, E04 (past issuer identities), E05 (chain link) | OKR-3, OKR-4 |
| CAP-4 | Operator dashboard: templates, single and bulk issuance, revoke, erase | E04 (revoke), E06, E07, E11 (erase) | OKR-5 |
| CAP-5 | MCP server | E08 | — |
| CAP-6 | Self-host deployment | E09 | OKR-2 |
| CAP-7 | Open source readiness | E10 | OKR-1, OKR-2 |
| CAP-8 | Revocation | E04, E05 | — |
| CAP-9 | Standalone `verify` package | E01 | — |
| CAP-10 | Operator access | E01 (bootstrap admin key), E02 | — |
| CAP-11 | Recipient data erasure | E11 | — |

## Epic map

Take E01 first. It is the riskiest path: sign a credential, verify it, and prove the domain through reverse resolution. It also proves the domain lookup against a real domain.

```mermaid
flowchart LR
  E01["E01 sign and verify"] --> E02["E02 access"]
  E01 --> E03["E03 verify page"]
  E02 --> E04["E04 revocation and past identities"]
  E03 --> E04
  E04 --> E05["E05 on-chain"]
  E02 --> E06["E06 templates"]
  E06 --> E07["E07 bulk CSV"]
  E06 --> E08["E08 MCP"]
  E02 --> E11["E11 erasure"]
  E03 --> E11
  E05 --> E09["E09 self-host stack"]
  E06 --> E09
  E07 --> E10["E10 readiness and 1.0"]
  E08 --> E10
  E09 --> E10
  E11 --> E10
```

*An arrow means "is needed by".*

### E01: Sign and verify one credential
Owns CAP-1, CAP-9, the REST part of CAP-3 and the bootstrap admin key of CAP-10. An operator with a domain and a wallet issues one off-chain certificate through the REST API and verifies it as signed by their domain. A developer validates the credential file offline with the standalone package. Check: the certificate verifies as valid, an altered one is invalid, and an unreachable resolver gives indeterminate. Moves OKR-4. Needs nothing.

Saved for this epic:
- The operator signs a document that holds no personal data, only a salted fingerprint of it. The certificate record keeps that document and its signature from the first issuance, so the proof survives erasure (spine AD-2 and AD-3).
- Each certificate stores the domain and signing address it was issued with, and the issuer identity list starts with the active one (spine AD-21).

### E02: Operator access
Owns CAP-10. An allow-listed Google account signs in to the dashboard, any other account is refused, and an operator creates, views and revokes scoped API keys. Check: a key shows once, and a revoked key is rejected at the next call. Needs E01.

### E03: Public verify page
Owns the page part of CAP-3. Anyone opens `/verify/[certId]` and reads the three results with the issuer's domain and no recipient identifier. The page has a print layout and shows the badge image. Check: an altered certificate is invalid and a contract test fails if any field outside the allow-list appears. Moves OKR-3 and OKR-4. Needs E01. The badge image appears once E06 lands, and the chain link once E05 lands.

Saved for this epic:
- A print-friendly layout, with no server-rendered PDF or PNG in 1.0.

### E04: Revocation and past issuer identities
Owns CAP-8 for off-chain certificates, the revoke action of CAP-4 and the past issuer identities of CAP-3. An admin revokes a certificate in the dashboard or the API, and every later verify call reports revoked. Check: after the revoke returns, the next verify call reports revoked and nothing cached contradicts it. After a recorded key change, an older certificate stays valid. After a key is marked compromised, a certificate recorded since the leak is invalid. Needs E01, E02 and E03.

Saved for this epic:
- Two command-line steps, one to retire an issuer identity and one to mark it compromised, with no dashboard screen in 1.0. Results for each case are in spine AD-21.

### E05: On-chain issuance
Owns CAP-2, the on-chain part of CAP-8 and the chain link of CAP-3. The operator issues a certificate that becomes an EAS attestation of hashes only, on Base or Polygon, sent by one sequential relayer with retry. A revoke also sends an EAS revoke. The relayer sends a low-balance webhook. Check: decoding one attestation per chain shows no personal data, and a relayer killed mid-job does not attest twice. Needs E01 and E04. Gated by the user confirming AD-7 (OQ-1). The dashboard and MCP must also issue on-chain (initiative, Done when). [ASSUMPTION: whichever of E05, E06 and E08 lands last connects them.]

### E06: Templates and single issuance in the dashboard
Owns the first part of CAP-4. An operator creates a template with an uploaded badge image, issues one certificate from it, and gets back the share URL and the signed credential file. Check: a certificate issued from a template verifies, and the image carries a content hash. Needs E01 and E02.

Saved for this epic:
- Template fields. Required: name and certificate title. Optional: description, one uploaded badge image, and default public metadata.
- A recipient's name and identifier are fixed fields at issue time. Templates define no custom per-recipient fields.
- The operator hands over the share URL and the signed credential file.

### E07: Bulk CSV issuance
Owns the bulk part of CAP-4. An operator uploads a CSV of up to 500 rows and 512 KB and gets one certificate and one share link per row. Check: a valid file issues every row, an invalid file issues none, and a second upload issues no duplicates. Moves OKR-5. Needs E06.

### E08: MCP server
Owns CAP-5. An operator's AI agent issues and verifies certificates and lists templates through `/mcp`, with a scoped key. Check: MCP Inspector completes each tool call, and a key without `issue` is refused. Needs E02 and E06.

### E09: Self-host stack and guide
Owns CAP-6. A clean checkout, following only the README, reaches a running stack with the operator's own wallet and domain. The guide covers the DNS hostname and HTTPS, reverse resolution, the EAS schema, wallet funding, backups, and changing or losing a signing key or domain. It says to keep retired keys offline, and that a leaked key can also cost the operator the domain if the same wallet owns it. The compose stack on a Docker host is the only supported deployment. Check: that run, on a fresh AWS EC2 server, before each release. The run issues and verifies one off-chain certificate and one on-chain certificate on a public testnet, and measures OKR-3 to OKR-5. Moves OKR-2. Needs E01 to E06.

### E10: Open source readiness and hardening to 1.0
Owns CAP-7. The repository, already public under Apache-2.0 with a README, gains contributing and security policies, DCO sign-off, signed releases with an SBOM, and a tagged v1.0.0. Hardening leaves no known critical or high finding. Moves OKR-1 and OKR-2. Needs all other epics.

### E11: Recipient data erasure
Owns CAP-11 and the erase action of CAP-4. An admin deletes a recipient's personal data and its cached copies, and verify then shows the fixed text "recipient details erased". Erasure does not change the result: a valid certificate stays valid, with a notice that the page no longer shows who holds it. Check: after an erase, no personal data of that recipient remains in the database or cache, and the certificate still verifies. Needs E01, E02 and E03.

## Deferred decisions and risks

| ID | Question | Owner | Needed by |
| --- | --- | --- | --- |
| OQ-1 **Chain layer** | Confirm delegated attestations (spine AD-7). The user confirmed viem as the only chain library (AD-8) on 2026-12-25 | The user | Before E05 starts |
| OQ-4 **MCP revoke tool** | Does MCP expose a revoke tool? | E08 | E08 |
| OQ-5 **Reference stack** | Which EC2 instance size, test data and load-test tool the OKR-3 to OKR-5 measurements use. The user chose the release-check EC2 server on 2026-12-25 | E09 | Before the first release candidate |
| OQ-7 **Confirmation depth** | Block depth per chain that counts as confirmed | E05 | The relayer story |
| OQ-8 **Access details** | The scope matrix, CSRF handling, session lifetimes | E02 | The dashboard login story |
| OQ-9 **Verify limits** | Rate limits and the TTLs of cached proof facts | E03 | The verify story |
| OQ-10 **Screens and columns** | Dashboard screens and CSV column layout | Sally, with E06 and E07 | Epic inception |
| OQ-11 **Queued result** | What verify reports for an on-chain certificate that the relayer has not confirmed yet | E05, with E03 | The verify story |
| OQ-14 **Retired keys on the chain** | Only the key that made an attestation can revoke it. How the relayer revokes one made with a retired key, and what happens to on-chain jobs still queued when a key is retired | E05 | The on-chain revoke story |

**Closed.** Ids are not reused.

| ID | Answer | Decided |
| --- | --- | --- |
| OQ-2 **Node floors** | Confirmed (spine AD-18) | The user, 2026-12-25 |
| OQ-3 **Legal statement** | The README says the operator is the data controller for the recipient data they hold, and that nothing in the project is legal advice. The user approved the wording | The user, 2026-12-25 |
| OQ-6 **Credential fields** | The signed fields, with an optional description, and the version rules are in the [E01 Epic PRD](../tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md#credential-version-1). | The user, 2026-12-27 |
| OQ-12 **Proof after erasure** | The signed document, its hash, the signature and the signing address stay on the certificate. None of it holds personal data or lets anyone test guessed names. The result stays valid, and a file the recipient kept still validates (spine AD-2, AD-3 and AD-19) | The user, 2026-12-25 |
| OQ-13 **Key or domain change** | Certificates are checked against a list of issuer identities. A recorded change keeps older certificates valid. After a leak, only certificates recorded before it stay valid (INV-5, spine AD-21) | The user, 2026-12-25 |

**Risks to the whole.**

| Risk | What is done |
| --- | --- |
| A leaked signing key lets an attacker issue as the operator, revoke genuine on-chain certificates, and take the domain if the same wallet owns it | INV-1 and scoped keys now. The operator marks the key compromised, and certificates recorded since the leak turn invalid (spine AD-21). AD-7 (a separate gas wallet) and a KMS signer are proposed or deferred |
| Unstoppable Domains no longer gives new operators an API key, and could move or replace its contracts | The lookup reads its registry contracts through the operator's RPC endpoints, with no key. Two published sources agree on the addresses. If a contract stops answering, verify reports `indeterminate` and issuing stops until a release updates the address |
| TypeScript 7 does not work with the lint and test tools yet | The project uses TypeScript 6.0.3 until they support it |
| Delegated attestations may not work on Base or Polygon | E05's first story proves it on a local node before the epic builds on it |
| A company deploys behind a firewall, and verify cannot reach Unstoppable Domains or the RPC | Verify reports indeterminate (INV-7). The guide lists the outbound hosts the stack needs |
| After a key or domain change, verifiers rely on the operator's record that the old link was once proven | The verify result says the key is retired or compromised. Recorded proof is the only option, because Unstoppable Domains wipes the old link |
| A signed credential file already in a recipient's hands survives erasure, and still validates | The docs state it. The erase tool covers only the operator's database and cache |
