# Project Blueprint: Open Source Verifiable Certificate Issuer

An open source, self-hostable service that issues verifiable certificates and badges signed by the operator's own Unstoppable Domains identity. A hosted version, signing with `sourabhtashildar.u` for people who have no domain of their own, follows later.

> **Original input, kept for history.** This was the first requirement for the project. It became [the initiative](_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md) and then [the PRD](_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md), which is now the source of truth for product requirements. [The architecture spine](_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md) holds the technical decisions. If this file disagrees with them, they win. New decisions go there, not here. Two parts still live only here: the proposed environment variable names (section 5) and the phase 2 starting point (section 7).

## 1. Vision and phases

Open source first. The open source project is the product, stays free and stays full-featured.

| Phase | What | Gate to start |
|---|---|---|
| **1. Open source MVP, then hardening to 1.0** | Anyone with an Unstoppable Domains name and a funded wallet self-hosts it and issues certificates from their own identity. Hardening makes it production-ready with no known security issues. | None |
| **2. Hosted service** | We sign with `sourabhtashildar.u` for people without a domain, absorb the gas, and charge a subscription priced to cover it. It adds a subscription, not features. | Both adoption targets at "Good" (see below) and no open critical or high security finding. A human decision, with no fixed date. |

Adoption targets (GitHub only for now): stars 100 / 500 / 1,500 and downloads (GHCR pulls plus release-asset downloads since v1.0.0) 250 / 1,000 / 5,000 as passable / good / excellent.

## 2. System architecture (phase 1)

```text
        Operator (browser)            AI agents / scripts            Public verifier
               │ Google sign-in             │ scoped API key               │
               ▼                            ▼                              ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│  Caddy reverse proxy (TLS, compression; no caching of verify responses)            │
└───────────────┬──────────────────────────────┬───────────────────────────────────┘
                ▼                              ▼
       ┌─────────────────┐            ┌──────────────────────────────┐
       │  web (Next.js)  │───────────▶│  api (NestJS, stateless)     │
       │  dashboard,     │            │  REST /api/v1, MCP /mcp      │
       │  /verify/[id]   │            └───┬──────────┬──────────┬────┘
       └─────────────────┘                │          │          │
                                          ▼          ▼          ▼
                                   Postgres    Redis cache   Redis queue
                                (app, migrations) (allkeys-lru) (noeviction)
                                          ▲                     │
                                          │       ┌─────────────┘
                                   ┌──────┴───────▼──┐
                                   │ relayer (one    │──▶ EVM chain (EAS) · Unstoppable Domains
                                   │ replica)        │
                                   └─────────────────┘
        migrator: one-shot job that applies database migrations
```

Everything runs as one process per container from one compose file. That stack, on any Docker host, is the only supported deployment. Operators choose their own host and pipeline, and each release is checked on a fresh AWS EC2 server. The api scales horizontally. The relayer does not (it needs one nonce sequence). The project calls no service run by the maintainers.

## 3. Setup an operator does once

1. **Unstoppable Domains.** Own a domain, create the issuer identity wallet, and enable reverse resolution from that address to the domain.
2. **Wallets.** Fund a gas wallet with the chain's native token. With delegated attestations (proposed, spine AD-7) the identity key signs and the gas wallet pays. Otherwise one wallet does both.
3. **EAS schema.** Register this schema on the chosen chain as **revocable**, and keep its UID. Nothing personal goes on-chain, only hashes:
   ```text
   bytes32 contentHash, bytes32 recipientCommitment, uint64 issuedAt
   ```
   The earlier schema that held the recipient's name and email in plaintext is rejected.
4. **Google sign-in.** Create a Google OAuth client and list the operators' emails in `OPERATOR_GOOGLE_EMAILS`. Without Google configured, the first admin API key signs the dashboard in.
5. **Configure and start.** Fill `.env`, run the compose stack, and create the first admin key from the CLI.

## 4. Data model

Plain Postgres, no Supabase. Tables live in schema `app` and migration history in schema `migrations`. Primary keys are UUIDv7. Exact columns and indexes are decided per epic, not here.

| Entity | Holds personal data | Note |
|---|---|---|
| Certificate | No | Status, hashes, issuer, chain, dates |
| Recipient | Yes | Name, identifier, lookup hash, salt, signed credential, metadata. Deleted on erasure. |
| Template | No | Optionally one uploaded badge image |
| BadgeImage | No | PNG, JPEG or WebP, up to 256 KB, stored by content hash |
| ChainTx | No | One row per on-chain attempt, with its lifecycle state |
| ApiKey | No | Hash and display prefix, with scopes |
| Operator | Yes | Allow-listed Google email and `sub` |
| AuditEvent | No | Ids and actions only |

There is no Row Level Security. Access control lives in the api, and the public verify response is an explicit allow-list that never includes a recipient identifier or private metadata.

## 5. Backend architecture

Onion architecture in a TypeScript monorepo (npm workspaces). Dependencies point inward. The domain imports no framework.

```text
apps/api/src/{domain,application,infrastructure,presentation}/
apps/api/src/main.http.ts  main.relayer.ts  main.cli.ts
apps/web/                  # Next.js dashboard and verify page
packages/credential/       # standalone verify library
db/migrations/  features/  deploy/  docs/
```

Bounded contexts inside `apps/api`: `credentials`, `identity`, `relayer`, `access`, `templates`. External effects (signer, chain, identity resolver, clock, id generator, authenticator, cache, notifier, repositories) sit behind ports.

### Environment variables (proposed names)

```env
# Core
PORT=4000
DATABASE_URL=            # app role: data changes only
MIGRATOR_DATABASE_URL=   # migrator role: owns the schema
REDIS_QUEUE_URL=         # noeviction
REDIS_CACHE_URL=         # allkeys-lru
SESSION_SECRET=
RECIPIENT_LOOKUP_KEY=    # keyed hash for find-by-identifier
PUBLIC_VERIFY_BASE_URL=

# Issuer identity and chain
ISSUER_DOMAIN=           # the operator's Unstoppable Domains name
ISSUER_PRIVATE_KEY=
GAS_WALLET_PRIVATE_KEY=  # only with delegated attestations
RPC_URL=
CHAIN_ID=                # Base 8453 or Polygon 137
EAS_CONTRACT_ADDRESS=
EAS_SCHEMA_UID=
UNSTOPPABLE_API_KEY=

# Operator sign-in
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
OPERATOR_GOOGLE_EMAILS=  # comma-separated allow-list

# Alerts and limits
ALERT_WEBHOOK_URL=
RELAYER_LOW_BALANCE_ATTESTATIONS=100
BULK_MAX_ROWS=500
BULK_MAX_BYTES=524288
```

### Behaviour that cuts across features

- **Issuance.** Off-chain issuance signs an EIP-712 credential and returns `201`. On-chain issuance returns `202` with a status resource, and the relayer submits the attestation. Both honour an `Idempotency-Key`.
- **Verification.** Three results: `valid`, `invalid`, `indeterminate`. An unreachable resolver or RPC is `indeterminate`, never `valid`.
- **Revocation is instant.** The revoke call commits the database flag before it returns, and every verify call reads the flag live. On-chain certificates also get an EAS `revoke` transaction. Nothing caches a certificate's status.
- **Erasure.** An admin deletes a recipient's personal data and its cached copies. The certificate row stays with its non-personal fields.
- **Access.** Operators sign in with Google (allow-list). REST callers and MCP agents use scoped API keys, stored only as hashes.

## 6. MCP server

The api serves a Streamable HTTP endpoint at `/mcp`, authenticated by a scoped API key. MCP tools call the same use cases as the REST API. Agents are treated as untrusted callers.

Tools: `issue_certificate`, `verify_certificate`, `list_templates`. The earlier `get_subscription_quota` tool is removed, because phase 1 has no quotas. Whether a revoke tool exists is decided when the MCP epic is written.

## 7. Phase 2 starting point (not decided)

The old tier table is kept only as input for the phase 2 initiative. It must be redesigned, because tiers will price platform-signed certificates and will not lock features.

| Tier | Price / month | Off-chain | On-chain |
|---|---|---|---|
| Free | $0 | 50 | 0 |
| Creator | $15 / ₹1,299 | 1,000 | 100 |
| Organization | $49 / ₹3,999 | 10,000 | 1,000 |

Phase 2 will need organisations, billing webhooks (Razorpay or Stripe), quotas or caps, and a platform signer adapter behind the existing signer port. Phase 1 builds none of these, but keeps the domain free of a single-global-issuer assumption so an organisation id can be added later.

## 8. Engineering standards

| Area | Standard |
|---|---|
| Runtime | Node.js `>=24.24.0 <25 \|\| >=26.15.1`, CI on both lines |
| API | Express adapter, Swagger/OpenAPI, RFC 9457 problem responses, versioned `/api/v1` |
| Persistence | TypeORM (no raw SQL outside migrations), `node-pg-migrate`, UUIDv7 keys |
| Quality | Test-driven development, unit coverage at least 95% on domain and application code, Playwright end-to-end, Gherkin through `playwright-bdd` |
| Documentation | JSDoc/TSDoc descriptions on exported symbols |
| Errors | Error codes and English messages as constants, ready for later languages |
| Supply chain | Committed lockfile, `osv-scanner`, `gitleaks` and CodeQL in CI, images pinned by digest, signed releases with an SBOM |
| Process | Trunk-based development, Conventional Commits, DCO sign-off, Apache-2.0 licence |

## 9. Delivery order

Slicing into epics happens after the PRD. The riskiest path comes first: sign a credential, verify it, and prove the domain through reverse resolution. On-chain issuance, revocation, the dashboard, MCP and self-host packaging follow, then hardening to 1.0, then the phase 2 gate.
