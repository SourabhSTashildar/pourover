---
title: "Architecture Spine: Self-hosted open source certificate issuer (MVP)"
template: arch-spine
label: "Architecture Spine"
version: 1.4.0
status: final
created: 2026-12-20
updated: 2026-12-27
sources:
  - ../initiative-self-hosted-certificate-issuer.md
  - ../../../PROJECT_PLAN.md
---

# Architecture Spine: Self-hosted open source certificate issuer (MVP)

## Table of Contents

- [Context and inherited invariants](#context-and-inherited-invariants)
- [Design paradigm and boundaries](#design-paradigm-and-boundaries)
- [AI and probabilistic boundaries](#ai-and-probabilistic-boundaries)
- [Invariants and decisions](#invariants-and-decisions)
- [Consistency conventions](#consistency-conventions)
- [Stack](#stack)
- [Structural seed and operations](#structural-seed-and-operations)
- [Contract index](#contract-index)
- [Capability map](#capability-map)
- [Explicitly deferred decisions](#explicitly-deferred-decisions)
- [Open questions](#open-questions)

## Context and inherited invariants

Driving ticket: [the MVP initiative](../initiative-self-hosted-certificate-issuer.md). Product requirements: [the PRD](../prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md), which leads on what is built, while this spine leads on how. Original input: [PROJECT_PLAN.md](../../../PROJECT_PLAN.md), whose SaaS shape (Supabase, plan tiers, Vercel and Railway hosting) this spine supersedes wherever they conflict. The repo holds no code, so nothing is ratified from a codebase.

Stakes: public launch of a security-sensitive open source project (it holds a signing key and a funded wallet). Phase 2, a hosted signing identity sold by subscription, is a separate later initiative. The domain model must not rule it out, and the MVP builds none of it.

**Adoption targets** ([OKRs](../initiative-self-hosted-certificate-issuer.md#okrs)). Both are read from GitHub only; no AD constrains them.

| Target | Passable | Good | Source |
| --- | --- | --- | --- |
| OKR-1 GitHub stars | 100 | 500 | Winston's call, delegated by the user on 2026-12-20; adopted in the ticket and the PRD |
| OKR-2 GHCR pulls plus release-asset downloads since v1.0.0 | 250 | 1,000 | Same |

**Inherited invariants** ([Invariants](../initiative-self-hosted-certificate-issuer.md#invariants)), with the decisions that enforce them. Every AD below clears these.

| Invariant | Short handle | Enforced by |
| --- | --- | --- |
| INV-1 | Key secrecy | AD-7, AD-9, AD-13 |
| INV-2 | Credential storage | AD-9 |
| INV-3 | Authenticated issuance | AD-9, AD-15 |
| INV-4 | Sequential nonces | AD-6 |
| INV-5 | Issuer proof (amended, see below) | AD-2, AD-5, AD-21 |
| INV-6 | Standalone | AD-3, AD-14, AD-16 |

**Decisions here that override the driving ticket, for Sofia to fold in:**

- INV-5 says an unresolved issuer reads as "unverified". AD-5 splits this into `valid`, `invalid` and `indeterminate`, because an unreachable Unstoppable Domains API or RPC is not a forged certificate.
- INV-5 is reworded so that a key or domain change does not turn older certificates invalid (user decision, 2026-12-25, AD-21). The ticket and the PRD carry the new wording.
- New capabilities: certificate revocation (AD-4) and a standalone `verify` package (AD-2).
- Revocation is instant (user decision, 2026-12-20, AD-4). Suggested requirement for Sofia: "WHEN an admin revokes a certificate, the api shall report it as revoked on every later verify request." This closes the open question on revocation latency.
- Decided by the user's delegation on 2026-12-20, and recorded here for Sofia: no issuance cap in the MVP (phase 2 revisits it), badge images as uploads (AD-20), bulk CSV limits of 500 rows and 512 KB (conventions), the recipient erasure policy (AD-19), the Google allow-list in the environment only (AD-9), and the generic low-balance webhook (conventions).
- Google login for dashboard operators (AD-9, decided by the user on 2026-12-20). This overrides the ticket's assumption that the dashboard signs in with the API key alone, and its non-goal of "multi-user accounts". The deployment still has one issuer identity and no organisations.
- The OKR bounds above, Apache-2.0 with a DCO sign-off, and the Phase 2 wording (a paid signing identity, no feature gating).
- `PROJECT_PLAN.md` and `CLAUDE.md` once described feature-gated tiers and a Supabase stack. Both have since been rewritten to match this spine.
- The EAS schema in the plan puts the recipient's name and email on-chain in plaintext. AD-3 replaces it. No schema is registered yet, so the change costs nothing.

## Design paradigm and boundaries

**Paradigm:** Onion architecture ([ADOPTED] by the user) with ports and adapters, in a TypeScript monorepo. Ports belong to the application layer. The domain imports no framework, ORM, chain library or HTTP type.

```mermaid
flowchart TD
  P["presentation: REST controllers, MCP tools, Next.js web"] --> A["application: use cases and ports"]
  I["infrastructure: TypeORM, viem, BullMQ, Redis, Unstoppable Domains resolver"] --> A
  A --> D["domain: entities, value objects, domain services"]
```

*Arrows mean "depends on". Infrastructure implements the ports that the application layer declares.*

**Ports** (each has a fake for unit tests): `Signer`, `ChainClient`, `IdentityResolver`, `Clock`, `IdGenerator`, `Authenticator`, `Cache`, `Notifier`, `CredentialScheme`, `UnitOfWork`, and one repository port per aggregate.

**Bounded contexts inside `apps/api`:** `credentials` (issue, verify, revoke), `identity` (issuer identity and reverse resolution), `relayer` (on-chain submission), `access` (API keys and sessions), `templates`.

**Entity ownership:**

| Entity | Owner context | Holds personal data |
| --- | --- | --- |
| Certificate | credentials | No: signed document, its hash, signature, signing address and domain (AD-2) |
| Recipient | credentials | Yes: name, identifier, lookup hash, salt, metadata |
| IssuerIdentity | identity | No: domain, address, status and dates, never a private key (AD-21) |
| BadgeImage | templates | No |
| Template | templates | No |
| ChainTx | relayer | No |
| ApiKey | access | No (hash and prefix only) |
| Operator | access | Yes: allow-listed Google email and `sub` |
| AuditEvent | access | No (ids and actions only) |

**Auth, tenancy and audit backbone:** one issuer identity per deployment, run by an allow-listed set of operators. People sign in with Google and programs use API keys, both behind an `Authenticator` port. Every issue, revoke and key change appends an `AuditEvent`. `org_id` is not added now, and the domain makes no single-global-issuer assumption, so it can arrive later by additive migration.

**Telemetry:** the adoption OKRs are measured on GitHub. The system sends nothing to maintainer-run services (INV-6). Local operations get structured logs, health endpoints and Prometheus metrics.

## AI and probabilistic boundaries

The system embeds no model. It exposes an MCP server, so external AI agents are callers. Treat them as untrusted: a prompt-injected agent could issue certificates and spend gas.

- MCP tools call the same application use cases as REST. They have no extra privileges (AD-15).
- Agent keys hold only the scopes they need, normally `issue` and `read` without `revoke` or `admin`.
- There is no issuance cap in the MVP (user decision, 2026-12-20). The operator bounds gas spend by how much they fund the gas wallet, and the low-balance alert warns them. Per-key rate limits remain as abuse protection. Phase 2 revisits caps for the hosted platform.
- Deterministic code owns signing, state changes and quota checks. No tool result is trusted without schema validation (zod).

## Invariants and decisions

### AD-1 — Onion layering and ports [ADOPTED]
- **Binds:** all
- **Prevents:** domain code importing Nest, TypeORM, viem or Express, which would make phase 2 and testing expensive.
- **Rule:** Dependencies point inward. Every external effect sits behind a port. `dependency-cruiser` fails CI on a violation.
- **Why:** Phase 2 adds a platform signer as a new adapter, not a domain rewrite.

### AD-2 — The signed credential is the source of truth
- **Binds:** CAP-1, CAP-3
- **Prevents:** a verifier that works only with this deployment's database.
- **Rule:**
  - A credential has two parts, both stored from the first issuance (user decision, 2026-12-25).

    | Part | Holds | Stored in |
    | --- | --- | --- |
    | Signed document (EIP-712) | `credentialVersion`, certificate id, title, optional description, issue date, issuer domain and address, `badgeImageHash`, and `recipientCommitment` (AD-3). No personal data | `certificate` row, with its hash, the signature and the signing address |
    | Personal part | Name, identifier, metadata and salt, which together reproduce the commitment | `recipient` row |

  - The credential file is both parts plus the signature. The api assembles it for the operator, and never accepts or stores one sent back to it.
  - A `packages/credential` library (viem as its only chain library, plus `uuid`, with no Nest and no database) validates a file offline: the signature covers the signed document, and the personal part reproduces the commitment.
  - Revocation and issuer checks are optional online steps. Without them the library reports `revocationChecked: false` and `issuerChecked: false`, because a leaked key can sign a file that passes offline.
  - An online check by certificate id also compares the document hash with the one in the verify response, so a forged file cannot borrow a genuine id.
- **Why:** Pipelines and serverless verifiers can adopt it. The database becomes an index. The issuer itself is not promised serverless. Signing a commitment instead of the name keeps the signature fully checkable after erasure (AD-19). The exact field list and version rules are in the [E01 Epic PRD](../tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md#credential-version-1), within this split (the optional description is a user decision, 2026-12-27).

### AD-3 — Personal data stays off-chain and erasable
- **Binds:** CAP-1, CAP-2, CAP-3
- **Prevents:** plaintext names or emails on a public chain, which can never be erased.
- **Rule:** The EAS attestation holds only `bytes32 contentHash` (the hash of the signed document, AD-2), `bytes32 recipientCommitment` and `uint64 issuedAt`. The commitment is a hash of the name, identifier and both metadata blocks with a random 32-byte salt from a CSPRNG, new for each certificate. The signed document carries the same commitment. The salt never leaves the `recipient` row and the credential file, and never appears in a log, cache or public response. The native EAS `recipient` stays the zero address. The schema is registered revocable. Personal data lives only in the `recipient` table: name, identifier, lookup hash, salt, and both metadata blocks (operator-supplied metadata may contain personal data).
- **Why:** Erasure is deleting the recipient row and purging the cache. Without the salt, nobody can test guessed names against the commitment, the document hash or the signature. An unsalted hash, or a signature over the name itself, would allow that. A wallet address can itself be personal data, so it stays off-chain too.

### AD-4 — Revocation model
- **Binds:** CAP-1, CAP-2, CAP-3, CAP-4
- **Prevents:** two sources of truth that disagree.
- **Rule:**
  - Revocation is instant for this deployment (user decision, 2026-12-20). WHEN an `admin` revokes a certificate, the api shall report it as revoked on every later verify request, with no cached copy of the status.
  - The revoke call writes the database flag in the same transaction as the request, and returns only after that commit. A verify request reads the flag live from Postgres (the primary, never a replica) on every call.
  - An on-chain certificate also gets an EAS `revoke` transaction through the relayer. The database flag is reported at once. The chain confirms seconds later. A verifier that reads the chain directly sees it after that confirmation.
  - Verification reports `revoked` if either the database flag or the chain says so. Revocation is never undone. [ASSUMPTION: no un-revoke in the MVP.]
  - If the on-chain revoke fails, the relayer retries (AD-6) and alerts. The certificate stays revoked in the database.
  - Only the address that made an attestation can revoke it on EAS. For a retired key, the database flag still works at once, but the chain part needs the old key (see [Open questions](#open-questions)).
  - Someone holding a leaked key can revoke genuine attestations on the chain. They report as revoked, and the operator reissues them.
- **Why:** Credential documents are immutable, so the status must be looked up online. A live primary read of one row by key costs little. Offline verification cannot see revocations, and the `verify` package says so (`revocationChecked: false`).

### AD-5 — Three-state verification
- **Binds:** CAP-3
- **Prevents:** an outage reading as a forgery, or worse, as valid.
- **Rule:** Verification returns `valid`, `invalid` or `indeterminate`. Only a definitive negative (bad signature, stored recipient data that does not reproduce the commitment, an issuer identity that fails AD-21, a missing or mismatched attestation, revoked) is `invalid`. Erased recipient details are not a negative and not an outage, so they do not change the result (AD-19). An unreachable dependency is `indeterminate`, is never cached, and is never shown as `valid`.
- **Why:** This amends INV-5, which has two outcomes.

### AD-6 — Relayer is a singleton with a recorded lifecycle
- **Binds:** CAP-2
- **Prevents:** nonce collisions (INV-4) and double attestation on retry.
- **Rule:** One relayer process runs at a time, held by a Redis lock. It exits if the lock is lost. The BullMQ `jobId` is the certificate id, so enqueue is idempotent. Each attempt is recorded as `pending`, `submitted`, `confirmed`, `failed` or `replaced` with its nonce and tx hash before it is sent. A retry first reconciles any unresolved attempt for the same job. A gas bump replaces the transaction at the same nonce.
- **Why:** The lock makes `concurrency: 1` safe across restarts and accidental extra replicas. What "confirmed" means (block depth per chain) is deferred.

### AD-7 — Delegated attestations separate identity from gas [PROPOSED]
- **Binds:** CAP-2
- **Prevents:** one funded hot key that is also the issuer identity.
- **Rule:** The identity key signs an EIP-712 delegated attestation. A separate gas wallet submits it, so the attester is the identity address. Reverse resolution (INV-5) applies to the identity address. A `Signer` port has an environment-key adapter now and a KMS adapter after the MVP.
- **Why:** A leaked gas wallet cannot impersonate the issuer, and phase 2's platform signer fits the same flow. Cost: a second wallet and a second signature flow. First story to prove it on Base and Polygon with a local node (AD-16). [ASSUMPTION: the EAS contracts on both chains support delegated attestation; verify in that story.]

### AD-8 — viem is the only chain library [ADOPTED]
- **Binds:** CAP-1, CAP-2, CAP-3
- **Prevents:** two web3 stacks and a larger supply-chain surface.
- **Rule:** All signing, contract calls and ABI encoding use viem behind `ChainClient`. The reverse lookup also uses viem, behind `IdentityResolver` (AD-21). The runtime does not depend on `@ethereum-attestation-service/eas-sdk`. A small EAS ABI wrapper is ours.
- **Why:** Verified: eas-sdk 2.10.0 depends on both ethers ^6.13.2 and viem ^2.19.2. Cost: we maintain schema encoding and the ABI wrapper.

### AD-9 — Operator access: Google login for people, API keys for programs
- **Binds:** CAP-3, CAP-4, CAP-5
- **Prevents:** stored passwords, raw keys at rest, a key kept in browser storage, and any Google account being able to sign in.
- **Rule:**
  - **People:** the dashboard signs operators in with Google through the OAuth 2.0 authorization-code flow with PKCE, run by the api behind the `Authenticator` port. No Supabase Auth, and no password login exists.
  - **Allow-list:** only Google accounts listed in the `OPERATOR_GOOGLE_EMAILS` environment variable, with a verified email, can sign in. There is no self sign-up. The first login binds the Google `sub` to the email, and later logins must match the `sub`, so a recycled email address cannot take over. Every allow-listed operator is an admin. Changing the list takes a restart, and the app cannot edit it, so a hijacked session cannot add attackers.
  - **Session:** a successful login issues an httpOnly, Secure, SameSite=Strict session cookie with CSRF protection.
  - **Programs:** REST callers and MCP agents use API keys. Keys come from a CSPRNG with at least 256 bits, are shown once, and are stored as a SHA-256 hash plus a display prefix, compared in constant time. Scopes are `read`, `issue`, `revoke` and `admin`.
  - **Bootstrap and fallback:** Google login is enabled only when the Google client id and secret are set. Without them, the first admin key (created once by a CLI command) signs the dashboard in through a key-to-session exchange. This keeps a fresh self-host working before Google is configured.
  - Failed authentication is rate limited.
- **Why:** The plan's `mcp_api_keys` becomes a general `api_keys` table with scopes. A hash suffices because the keys are high-entropy. Each self-hoster creates their own Google OAuth client, so INV-6 holds (Google is not a maintainer-run service). The login stores the allow-listed operators' email and Google `sub`, which is personal data, so it joins the erasure design (AD-3).

### AD-10 — Public read surface: minimum disclosure and bounded cost
- **Binds:** CAP-3
- **Prevents:** leaking `recipient_identifier` or private metadata, and unbounded RPC calls from anonymous traffic.
- **Rule:** The public DTO is an explicit allow-list: verification result, certificate id, title, description, recipient name, public metadata, issue date, status, issuer domain and address, issuer identity status with its trusted-until time, recorded time, proof (signed document, its hash, signature, and the attestation reference if on-chain), and fixed notices. A contract test fails if any other field appears. Metadata is split into `public` and `private`, with `private` the default. The verify path splits each result in two. The proof facts (signature check, attestation lookup, reverse resolution by address) are cached in Redis with cache-aside and a TTL, and are purged on erase. Reverse resolution can change, so its TTL bounds how long a stale match lasts, and any issuer identity change purges it. The status (revoked or not), the existence of the certificate, the recipient name, the public metadata and the issuer identity's status (AD-21) are never cached: each request reads them live from Postgres (AD-4, AD-19). Not-found results and `indeterminate` results are not cached either. Verify responses carry `Cache-Control: no-cache` with an `ETag`, so every client and CDN revalidates against the origin. The Next.js verify page renders dynamically and fetches status with caching off. The endpoint is rate limited per client.
- **Why:** Instant revocation (AD-4) rules out any cached status. Each cache miss on the proof facts can cost several RPC calls against the operator's quota, so those stay cached. A conditional request answered with `304` stays cheap. CDN caching is limited to static assets and badge images, and the CDN and proxy must bypass caching for `/api/v1/certificates/*/verify` and `/verify/*`.

### AD-11 — Two Redis instances
- **Binds:** CAP-2, CAP-3
- **Prevents:** cache eviction silently dropping queued jobs.
- **Rule:** One Redis serves BullMQ with `noeviction` and persistence. A second serves the cache with `allkeys-lru`. At boot, the api and relayer read the eviction policy and refuse to start if the queue instance is not `noeviction`.
- **Why:** BullMQ needs `noeviction`, and a cache needs eviction. One instance cannot be both.

### AD-12 — Persistence
- **Binds:** all
- **Prevents:** schema drift, raw SQL sprawl, and runtime code with schema-change rights.
- **Rule:** TypeORM with decorator-free `EntitySchema`, behind repository ports, with `synchronize` off. Tables live in schema `app`, migration history in schema `migrations`, managed by `node-pg-migrate` as a one-shot job. The app connects with a DML-only role and the migrator owns the schema. Primary keys are UUIDv7, generated in the domain through `IdGenerator` and validated with the `uuid` package, never a regex. Indexes follow query patterns: keyset pagination, unique indexes on attestation uid and tx hash, a partial index on unresolved chain attempts. No raw SQL outside migrations.
- **Why:** TypeORM is Nest's first-party option, and its last release was 2026-12-04, so maintenance looks healthy. The ports make a switch to MikroORM possible. UUIDv7 keeps B-tree inserts ordered.

### AD-13 — HTTP and API conventions
- **Binds:** all
- **Prevents:** inconsistent errors and endpoints across stories.
- **Rule:** Express is the Nest HTTP adapter, and Express types stay in `presentation/http`. Paths use `/api/v1`. Errors are RFC 9457 `application/problem+json` with a stable `code`. Error codes and English messages are constants in one catalogue, never string literals at throw sites. Issue endpoints honour an `Idempotency-Key` header, unique across the deployment ([E01 design](../tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md), AD-26). On-chain issuance returns `202` with a `Location` header to a status resource. Lists use cursor pagination, and rate limits return `429` with `Retry-After`. OpenAPI is generated, and a snapshot diff in CI flags breaking changes. Compression happens at the reverse proxy, with an app-level toggle.
- **Why:** Express is Nest's default and the MCP SDK's Streamable HTTP transport takes Node request and response objects. Throughput is not the limit here, because chain and signing latency dominate.

### AD-14 — Process and container topology [ADOPTED]
- **Binds:** all
- **Prevents:** a process manager multiplying the relayer, and unrepeatable self-host setups.
- **Rule:** Services are `api` (stateless, scalable), `relayer` (one replica, AD-6), `web`, `migrator` (one-shot), `postgres`, two Redis, and a TLS reverse proxy (Caddy, user decision, 2026-12-25), all in one compose file. Each container runs one process. On `SIGTERM` it finishes in-flight work, then exits. There is no PM2 in containers. The compose stack on a Docker host is the only supported deployment (user decision, 2026-12-25). The repo ships no platform-specific deployment (Amplify, Vercel, Supabase, ECS, Kubernetes) and no deployment pipeline for operators, who may build their own from the published images.
- **Why:** The orchestrator already restarts and scales processes, and PM2 cluster mode would break nonce order. One deployment path is simpler for operators and is the only one tested each release.

### AD-15 — MCP callers are untrusted
- **Binds:** CAP-5
- **Prevents:** an injected agent exceeding its mandate.
- **Rule:** MCP tools call the same use cases and guards as REST. Keys are scoped (AD-9) and rate limited per key. Tool inputs are validated with zod. The `get_subscription_quota` tool is removed. There is no issuance cap.
- **Why:** The MCP surface is a path to spending real gas. The user chose no cap, so the funded wallet balance and the low-balance alert are the bound.

### AD-16 — Test and quality gates [ADOPTED]
- **Binds:** all
- **Prevents:** untested chain behaviour and mock-only confidence.
- **Rule:** TDD. Unit coverage is at least 95% on domain and application code (lines, statements, functions, branches), with `main.*` entrypoints, migrations and config excluded. Infrastructure runs integration tests against Testcontainers (Postgres, Redis) and a local Anvil node with EAS deployed. Playwright covers the dashboard and verify page, with `playwright-bdd` for Gherkin, one feature file per capability. A nightly smoke test runs against a public testnet. Before each release, a fresh AWS EC2 server is set up from the README alone, issues and verifies one off-chain and one on-chain certificate, and is then deleted. The on-chain certificate uses a public testnet, so no release check spends real funds on gas (user decision, 2026-12-25). The same server, always at one fixed instance size, measures the PRD's time budgets (OKR-3 to OKR-5) before it is deleted (user decision, 2026-12-25). [ASSUMPTION: "above 95%" applies to all four coverage metrics.]
- **Why:** Mocking the chain proves little. The real risk is in the contract calls.

### AD-17 — Supply chain and release integrity
- **Binds:** all
- **Prevents:** a poisoned dependency reaching a signing key.
- **Rule:** The lockfile is committed. CI runs `npm ci --ignore-scripts`, `osv-scanner` (on pull requests and daily), `gitleaks` and CodeQL as the gate. Base images are pinned by digest. Releases publish a CycloneDX SBOM and cosign-signed images. Aikido (secrets hook, Safe Chain) is optional on the maintainer's machine and is never required of contributors.
- **Why:** A pre-commit hook can be skipped, so CI is the real gate.

### AD-18 — Node runtime floor
- **Binds:** all
- **Prevents:** shipping on a runtime with known vulnerabilities.
- **Rule:** `engines` is `>=24.24.0 <25 || >=26.15.1`. CI runs both lines. Docker images pin a digest of a version inside that range.
- **Why:** Verified: the December 2026 security release shipped 24.24.0 and 26.15.0 together (17 CVEs per secondary coverage). The user set 26.15.1 as the Node 26 floor. The same release also patched Node 24, so it needs a floor too. The user confirmed both floors on 2026-12-25.

### AD-19 — Recipient erasure policy
- **Binds:** CAP-1, CAP-3, CAP-4
- **Prevents:** personal data surviving in caches, logs or lookups after a deletion request, and erasure that breaks other certificates.
- **Rule:**
  - An `admin` erases a recipient by certificate id or by identifier. [ASSUMPTION: the operator is the data controller, and the project ships tooling and guidance, not legal advice.]
  - Erasure hard-deletes the `recipient` row (name, identifier, lookup hash, salt, metadata) and purges its cache entries.
  - The certificate row keeps the signed document, its hash, the signature and the signing address (AD-2). Verify then shows issuer, dates, status and proof, and the fixed text "recipient details erased" in place of the name, with a notice that the page no longer shows who holds the certificate.
  - The result after erasure (user decision, 2026-12-25):

    | Case | Result |
    | --- | --- |
    | Off-chain | `valid` if the signature, issuer (AD-21) and revocation checks pass |
    | On-chain | `valid` if those pass, and the attestation exists, comes from the signing address and matches the kept document hash |
    | A credential file the recipient kept | Still validates in the `verify` package, because it holds the name, salt and signature. An online check adds the revocation status and that the issuer erased its copy |

  - Erasure does not revoke. Revocation is a separate action.
  - Find-by-identifier uses a keyed HMAC lookup hash (secret `RECIPIENT_LOOKUP_KEY`), never a plaintext index. The hash is never written on-chain.
  - Audit events, logs and metrics hold no personal data, so they survive erasure.
  - Backups keep erased data until they rotate, and the docs say so. The docs also say that erasure cannot recall a credential file or a post that links a name to a share URL, and that a name typed into a certificate title or description survives erasure.
  - Removing an operator from the allow-list deletes their `operator` row.
- **Why:** After erasure the commitment no longer identifies anyone from what this deployment holds (AD-3), while the proof still checks in full. `indeterminate` would wrongly suggest an unreachable service. There is no automatic expiry in the MVP.

### AD-20 — Badge images are content-addressed uploads
- **Binds:** CAP-3, CAP-4
- **Prevents:** server-side URL fetching (SSRF), images that change after issuance, and extra paid storage.
- **Rule:** Operators upload a badge image to a template, and external image URLs are not accepted. The upload allows PNG, JPEG and WebP only (no SVG), at most 256 KB and 1024 × 1024 px, checked by magic bytes and header dimensions. It is stored in Postgres keyed by its SHA-256, and the credential carries `badgeImageHash`. The image is served at an immutable content-hash URL with `Cache-Control: public, max-age=31536000, immutable`, `X-Content-Type-Options: nosniff` and a locked-down Content-Security-Policy. A `BadgeStore` port allows an S3-compatible adapter later.
- **Why:** Self-hosters need no extra service or cost. The hash makes a badge tamper-evident and perfectly cacheable. Badges attach to templates, so the stored count stays small. Re-encoding to strip image metadata is deferred.

### AD-21 — Issuer identity history
- **Binds:** CAP-1, CAP-2, CAP-3, CAP-8, CAP-9
- **Prevents:** a planned key or domain change turning every older certificate invalid, and a leaked key being used to backdate certificates.
- **Rule** (user decision, 2026-12-25):
  - **History:** the `identity` context keeps a list of issuer identities. Each entry is a domain and signing address pair, when reverse resolution proved it, its status (`active`, `retired`, `compromised`) and a trusted-until time. At most one is active. The list never holds a private key.
  - **On the certificate:** each certificate stores the domain and signing address it was issued with, and is checked against that entry, not against the current configuration.
  - **Active entry:** checked by live reverse resolution. The lookup reads the Unstoppable Domains registry contracts on Ethereum, Polygon and Base, with no API key. A match on any chain passes. A mismatch needs an answer from all three and is `invalid`. No match with a silent chain means the resolver is unreachable, which is `indeterminate` (INV-7). Addresses and rules are in the [E01 design](../tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md), AD-24.
  - **Past entry:** not looked up live. The certificate passes only if its recorded time is before the entry's trusted-until time.
  - **Recorded time:** the database time at issuance for an off-chain certificate, and the EAS attestation time for an on-chain one. The issue date in the signed document is never used for this check.
  - **Changes:** two CLI commands retire an identity or mark it compromised. Each appends an audit event and purges cached reverse resolution. The trusted-until time is the moment of change for a retired identity, and the earliest possible leak for a compromised one. It can later move earlier, never later. Marking a key compromised applies to every entry with that address.
  - **Issuing** needs a proven active identity that matches the configuration. Every issue request checks it by live reverse resolution before signing, and is refused while the resolver is unreachable (user decision, 2026-12-27). [ASSUMPTION: the first boot records the configured pair, and a changed configuration never retires the old entry by itself.]
  - **`verify` package:** a live domain check reports a past key as `invalid`, unless the caller supplies the past identity and recorded time from the operator's verify response. The package never takes them, or the address to fetch them from, out of the credential file.

    | Situation | Result |
    | --- | --- |
    | Planned key change, recorded | `valid`, with the notice "signed with a retired key" |
    | Domain changed or no longer owned, recorded | `valid`, with the notice "domain no longer used by this issuer" |
    | Key or domain changed, not recorded | `invalid`, because the live check fails |
    | Leaked key, certificate recorded before the leak | `valid`, with a warning |
    | Leaked key, certificate recorded at or after the leak | `invalid`, also for genuine ones, which the operator reissues |
    | Forged certificate this deployment never recorded | Not found online. Offline, the signature passes with `issuerChecked: false` |

- **Why:** Verified on 2026-12-25: Unstoppable Domains wipes a reverse record when the domain changes owner, and an address has only one reverse record, so a live check alone fails after any change. EAS sets the attestation time itself, so it cannot be backdated. Cost: for a past identity, a verifier relies on the operator's record that the link was once proven. An operator who suspects the database was also altered sets the leak time to the key's first day, which makes all its certificates invalid.

## Consistency conventions

| Concern | Convention |
| --- | --- |
| Files and symbols | kebab-case files; PascalCase classes; ports named `*.port.ts`; one export per file where practical |
| Database | `app` schema, snake_case, `created_at` and `updated_at` as `timestamptz`; index names `ix_<table>_<columns>` |
| IDs | UUIDv7 from `IdGenerator`; validate with the `uuid` package |
| Time | UTC ISO-8601 in APIs; `uint64` seconds on-chain; `Clock` port, never `Date.now()` in domain code |
| Errors | `ErrorCode` constants plus an English catalogue; RFC 9457 body; internal and end-user messages are separate entries |
| Logging | `pino` JSON; redaction list for keys, tokens, recipient fields; no personal data in logs |
| Config | zod-validated environment at boot, fail fast; `.env.example` committed; secrets never in images |
| Mutation | State changes only in application use cases; controllers and MCP tools stay thin |
| Documentation | JSDoc/TSDoc descriptions only (no type tags) on exported symbols and non-obvious reasoning, linted; comments feed OpenAPI |
| Tests | `*.spec.ts` unit; `*.int-spec.ts` integration; `*.e2e-spec.ts` API e2e; `features/*.feature` for BDD |
| Git | Trunk-based: short-lived branches, protected `main`, Conventional Commits, DCO sign-off, release-please or changesets; release branches only to patch an old major |
| Bulk CSV | UTF-8 with a header row. At most 500 data rows and 512 KB per upload (`BULK_MAX_ROWS`, `BULK_MAX_BYTES`). The whole file is validated first, and nothing issues if any row fails, with errors listed by row number and code. A valid file runs as one background batch with a result per row. Each row has a derived idempotency key, so a re-upload cannot issue twice. Exported cells starting with `=`, `+`, `-` or `@` are neutralised. Limits start small and grow later. |
| Alert webhook | One `ALERT_WEBHOOK_URL`. The relayer sends a JSON POST when it can no longer pay for `RELAYER_LOW_BALANCE_ATTESTATIONS` more attestations (default 100) at the current gas price, then repeats every 24 hours while low. The same condition also writes a log line and sets a Prometheus gauge. A failed webhook never blocks issuance. |
| Packages | npm workspaces [ASSUMPTION: npm over pnpm, as the plan and most contributors use npm] |
| Licence | Apache-2.0 |

## Stack

Verified against the npm registry and the Node.js download index on 2026-12-20. Rows changed by the [E01 design](../tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md) were verified on 2026-12-27.

| Name | Version |
| --- | --- |
| Node.js | `>=24.24.0 <25 \|\| >=26.15.1` (24.24.0 and 26.15.1 both exist) |
| NestJS (`@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`, `@nestjs/testing`) | 12.7.6 |
| `@nestjs/cli` | 12.1.0 |
| `@nestjs/swagger` | 12.2.0 |
| `@nestjs/typeorm` / `typeorm` | 12.0.4 / 1.1.4 |
| `@nestjs/bullmq` / `bullmq` | 12.0.2 / 6.9.0 |
| `ioredis` | 6.2.0 |
| `express` | 5.3.0 |
| `viem` | 2.58.15 |
| `@modelcontextprotocol/sdk` | 1.32.3 |
| `node-pg-migrate` / `pg` | 9.0.1 / 8.23.1 |
| `uuid` | 14.0.3 |
| `zod` | 4.6.7 |
| `openid-client` (Google OAuth/OIDC) | 6.9.1 |
| `pino` | 10.4.0 |
| `prom-client` | 15.1.3 |
| `next` | 16.5.3 |
| `jest` / `ts-jest` | 30.5.2 / 29.4.16 |
| `typescript-eslint` | 8.77.0 |
| `@playwright/test` / `playwright-bdd` | 1.66.1 / 10.0.0 |
| `dependency-cruiser` | 18.9.1 |
| `typescript` | 6.0.3. TypeScript 7 is outside the supported range of `ts-jest` and `typescript-eslint` (E01 design, AD-28) |

Not pinned here: PostgreSQL major, the Redis or Valkey image, the Caddy image, and Docker base images. The scaffold story pins them by digest. Reverse lookup needs no library beyond viem. The project does not use `@unstoppabledomains/resolution` or the Unstoppable Domains REST API, whose keys new operators cannot get (E01 design, AD-24).

## Structural seed and operations

**Deployment:** one compose file for self-hosting on any Docker host, with a production profile (AD-14).

```mermaid
flowchart LR
  U["operator, agent, public"] --> X["Caddy reverse proxy: TLS, compression"]
  X --> W["web: Next.js"]
  X --> A["api: NestJS, stateless"]
  W --> A
  A --> PG[("Postgres: app and migrations schemas")]
  A --> C[("Redis cache: allkeys-lru")]
  A --> Q[("Redis queue: noeviction")]
  R["relayer: singleton"] --> Q
  R --> PG
  R --> CH["EVM chain with EAS"]
  A --> CH
  A --> UD["Unstoppable Domains registries on Ethereum, Polygon and Base"]
  M["migrator: one-shot job"] --> PG
```

**Environments:** local (compose plus Anvil), CI (Testcontainers plus Anvil), release check (a temporary EC2 server, AD-16), self-host production.

**Operational envelope:**

- Backups: the database holds personal data and salts, so operators back it up. The docs say how.
- Scaling: the api scales horizontally. The relayer does not, and its throughput is roughly one transaction per confirmation interval.
- Relayer wallet: the low-balance alert goes through one generic webhook, a log line and a metric (see the conventions table).
- Spend: no issuance cap in the MVP (AD-15). The operator bounds spend by what they fund.
- Performance targets: the PRD sets time budgets for warm verify (OKR-3), cold verify (OKR-4) and bulk issue (OKR-5), measured on the release-check EC2 server (AD-16, [PRD OKRs](../prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md#okrs)). It sets no uptime target, because the operator's infrastructure decides it.

**Directory scaffold:**

```text
apps/api/src/{domain,application,infrastructure,presentation}/
apps/api/src/main.http.ts   main.relayer.ts   main.cli.ts
apps/web/
packages/credential/        # published verify library
db/migrations/
features/                   # Gherkin
deploy/                     # compose, Caddyfile
docs/                       # setup: domain, wallet, schema, backups
```

**Core entities** (names and relationships only):

```mermaid
erDiagram
  ISSUER_IDENTITY ||--o{ CERTIFICATE : "signs"
  CERTIFICATE ||--|| RECIPIENT : "personal data of"
  CERTIFICATE }o--o| TEMPLATE : "issued from"
  TEMPLATE }o--o| BADGE_IMAGE : "shows"
  CERTIFICATE ||--o{ CHAIN_TX : "attempts"
  API_KEY ||--o{ AUDIT_EVENT : "acts in"
  OPERATOR ||--o{ AUDIT_EVENT : "acts in"
  CERTIFICATE ||--o{ AUDIT_EVENT : "subject of"
```

## Contract index

Owners are capabilities. Paths are planned, not yet created, except where a row links to a design.

| Contract | Status | Owning capability | Planned path |
| --- | --- | --- | --- |
| Credential document and EIP-712 typed data | [Designed in E01](../tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md#credential-format-version-1) | CAP-1 | `packages/credential/` |
| EAS schema (fields fixed in AD-3) | Stubbed | CAP-2 | `deploy/eas-schema.md` |
| REST API (OpenAPI) | E01 paths in [contract.yaml](../tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml), the rest stubbed | CAP-1, CAP-2, CAP-3, CAP-4 | `apps/api/openapi.json` |
| MCP tool definitions | Stubbed | CAP-5 | `apps/api/src/presentation/mcp/` |
| Verify response DTO | [contract.yaml](../tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml), `VerifyResponse` | CAP-3 | `apps/api/src/presentation/http/` |
| Configuration environment | Stubbed | CAP-6 | `.env.example` |
| Bulk CSV format | Stubbed | CAP-4 | `docs/bulk-csv.md` |
| Alert webhook payload | Stubbed | CAP-2 | `docs/alerts.md` |
| Badge image endpoint | Stubbed | CAP-4 | `apps/api/src/presentation/http/` |

## Capability map

| Capability | Location | Governing decisions |
| --- | --- | --- |
| CAP-1 Off-chain issuance | `credentials` context, `packages/credential` | AD-1, AD-2, AD-3, AD-9, AD-21 |
| CAP-2 On-chain issuance | `relayer` context | AD-3, AD-6, AD-7, AD-8, AD-11, AD-21 |
| CAP-3 Verification | `credentials` and `identity` contexts, `apps/web` verify page | AD-2, AD-4, AD-5, AD-10, AD-19, AD-20, AD-21 |
| CAP-4 Dashboard | `apps/web` | AD-9, AD-13, AD-19, AD-20 |
| CAP-5 MCP server | `apps/api` presentation | AD-9, AD-15 |
| CAP-6 Self-host deployment | `deploy/`, `docs/` | AD-11, AD-14, AD-18 |
| CAP-7 Open source readiness | repo root, CI | AD-16, AD-17 |
| CAP-8 Revocation | `credentials` and `relayer` contexts | AD-3, AD-4, AD-21 |
| CAP-9 Standalone `verify` package | `packages/credential` | AD-2, AD-8, AD-21 |
| CAP-10 Operator access | `access` context | AD-9 |
| CAP-11 Recipient data erasure | `credentials` context | AD-2, AD-3, AD-10, AD-19 |

## Explicitly deferred decisions

| Decision | Owner | Revisit when |
| --- | --- | --- |
| Table columns and index lists for on-chain attempts (E01 tables are [designed](../tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md#data-schema-and-migrations)) | CAP-2 epic | the epic is sliced |
| Attestation confirmation depth per chain | CAP-2 epic | the relayer story |
| API key scope matrix, CSRF details and Google callback and session lifetimes | CAP-4 epic | the dashboard login story |
| Rate-limit numbers and TTLs for the cached proof facts | CAP-3 epic | the verify story |
| Read replicas for the verify path | post-MVP | load needs it, and only with a way to keep the status read on the primary |
| Dashboard screens and CSV column layout | Sally and CAP-4 epic | the dashboard is sliced |
| Issuance caps and quotas | phase 2 initiative | the subscription plans are designed |
| Raising the bulk CSV limits | CAP-4 epic follow-up | adopters hit the 500-row limit |
| S3-compatible badge storage and image re-encoding | post-MVP hardening | a self-hoster needs it or before 1.0 |
| Named alert channels (Slack, Discord, Telegram, email) | post-MVP | after first self-host feedback |
| Automatic expiry of recipient data | post-MVP hardening | before 1.0 |
| KMS signer adapter | post-MVP hardening | before 1.0 |
| Organisations, a generic OIDC login, platform signer | phase 2 initiative | phase 2 gate passes |
| Managed Postgres (RDS, Supabase) as a documented option through the database URLs | CAP-6 epic | the self-host guide is written, and only once tested |
| Docs site beyond README and OpenAPI | CAP-7 epic | before 1.0 |
| Observability stack beyond logs, health and metrics | CAP-6 epic | after first self-host feedback |

## Open questions

- **Confirm AD-7.** Delegated attestations are a proposal, and the user may overrule them. Needed before the CAP-2 epic. (The user confirmed AD-8, viem only, on 2026-12-25.)
- **Retired keys on the chain.** How does the relayer revoke an attestation made with a retired key, and what happens to on-chain jobs still queued when a key is retired? Owner: the CAP-2 epic (E05), before its revoke story.
- **Operator legal obligations (closed).** AD-19 assumes the operator is the data controller and that the project gives tooling, not legal advice. The README says so, in wording the user approved on 2026-12-25. The self-host docs repeat it when they are written.
