# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repo is pre-implementation. It has no source code, `package.json` or tests yet. It holds planning documents only, and they define the intended design:

- `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`: the PRD, and the source of truth for product requirements: scope, OKRs, journeys and the epic map (E01 to E11).
- `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`: the architecture spine, and the source of truth for technical decisions: `AD-1` to `AD-21`, the verified stack and conventions.
- `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`: the phase 1 initiative ticket with its capabilities (`CAP-n`), invariants (`INV-n`), done-when checks and dated decisions. It follows the PRD and spine.
- `PROJECT_PLAN.md`: the original requirement, kept for history. It is not a source of truth, and new decisions do not go there.

If these disagree, the PRD wins on what is built and the spine wins on how. Update the PRD, spine and initiative when decisions change. There are no build, lint or test commands yet.

`.agents/skills/`, `.claude/skills/`, `_bmad/` and `skills-lock.json` hold installed BMAD-METHOD tooling (`bmad-*` skills and their config). They are tooling, not application code. `_bmad-output/` holds the planning tickets.

## Starting work: a new branch every time

Do this for every new task that changes files, without being asked. `main` is protected, so every change reaches it through a pull request.

1. **Look first.** Run `git fetch --prune origin`, `git status -sb` and `git worktree list`.
2. **Branch from the latest `origin/main`,** never from another task's branch or a stale local `main`:
   - If the folder is on `main` with no uncommitted changes: `git switch --no-track -c <type>/<short-name> origin/main`.
   - If it is on another branch or has uncommitted changes, another session may be using it. Do not switch, stash or commit there. Work in a separate worktree: `git worktree add --no-track -b <type>/<short-name> <new-folder> origin/main`.
3. **Name the branch** with a Conventional Commits type, such as `docs/epic-prd-verify-page` or `feat/sign-credential`. Use one branch per task.
4. **Finish** by committing with `git commit -s`. Push and open a pull request into `main` when the user asks for it or has approved it. The user decides when to merge.

Stay on the current branch when continuing the same task, including fixes to its open pull request. If that pull request is already merged, start a new branch. Questions and read-only work need no branch.

## Product shape

An open source, self-hostable certificate issuer, built in two phases:

1. **Phase 1 (this repo's scope):** anyone with an Unstoppable Domains name and a funded wallet self-hosts it and issues certificates signed by their own identity. It includes hardening to a production-ready 1.0 with no known security issues.
2. **Phase 2 (later, separate initiative):** a hosted service that signs with `sourabhtashildar.u` for people without a domain, for a subscription priced to cover gas. It adds a subscription, not features. Phase 1 builds none of it, but keeps the domain free of a single-global-issuer assumption.

## Planned architecture

Details are in the spine. The shape:

- **Onion architecture** in an npm-workspaces monorepo: `apps/api` (NestJS with the Express adapter, layers `domain`, `application`, `infrastructure`, `presentation`), `apps/web` (Next.js: dashboard and public `/verify/[certId]`), and `packages/credential` (a standalone `verify` library that needs no Nest app or database). Dependencies point inward, and external effects (signer, chain, identity resolver, clock, id generator, authenticator, cache, notifier, repositories) sit behind ports. `dependency-cruiser` enforces this in CI.
- **One process per container**, all in one compose file: `api` (stateless, scalable), `relayer` (exactly one replica), `web`, `migrator` (one-shot), `postgres`, two Redis instances, and Caddy as the TLS reverse proxy. No PM2 in containers. This compose stack on a Docker host is the only supported deployment: add no Amplify, Vercel, Supabase, ECS or Kubernetes deployment. Each release is checked on a fresh EC2 server.
- **Two Redis instances.** BullMQ needs `noeviction`, and the cache needs `allkeys-lru`. The api and relayer refuse to start if the queue instance is not `noeviction`.
- **Relayer singleton.** A Redis lock keeps one relayer running, jobs are keyed by certificate id, and each attempt's state (pending, submitted, confirmed, failed, replaced) is recorded before it is sent. This avoids nonce collisions and double attestation.
- **Operator access.** Dashboard operators sign in with Google through an env allow-list (`OPERATOR_GOOGLE_EMAILS`). REST and MCP callers use scoped API keys, stored only as SHA-256 hashes. There is no Supabase and there are no passwords.
- **MCP** is served by the api at `/mcp` (Streamable HTTP) with the tools `issue_certificate`, `verify_certificate` and `list_templates`. The tools call the same use cases as REST. There is no quota tool.

## Decisions that are easy to get wrong

- **Revocation is instant.** The revoke call commits the database flag before it returns, and every verify call reads the flag live from Postgres. Never cache a certificate's status, and keep CDN and proxy caching off for `/api/v1/certificates/*/verify` and `/verify/*`. Only the proof facts (signature, attestation, reverse resolution) may be cached. Reverse resolution can change, so it has a TTL and is purged on any issuer identity change. Never cache an issuer identity's status.
- **No personal data on-chain.** The EAS attestation holds only `bytes32 contentHash, bytes32 recipientCommitment, uint64 issuedAt`, and the schema is registered revocable. Changing the schema means registering a new `EAS_SCHEMA_UID`.
- **Verification has three results:** `valid`, `invalid`, `indeterminate`. An unreachable resolver or RPC is `indeterminate`, never `valid`.
- **The public verify response is an allow-list.** It never contains `recipient_identifier` or private metadata. A contract test enforces this.
- **Personal data is erasable.** Recipient name, identifier, lookup hash, salt and metadata live only in the `recipient` table. An admin erasure deletes that row and purges its cache entries. It does not change the verify result.
- **Sign a commitment, never the personal data** (AD-2, AD-3). The signed document holds only a salted `recipientCommitment`. The document, its hash, the signature and the signing address live on the `certificate` row and survive erasure. Never log, cache or publish the salt. The credential file is the signed document plus the personal part.
- **The signed credential is the source of truth,** not the database. The database is an index.
- **Check the issuer against the identity list, not the current configuration** (INV-5, AD-21). The active identity is checked by live reverse resolution. A retired or compromised one passes only if the certificate's recorded time (database time, or EAS attestation time on-chain) is before its trusted-until time. Never use the issue date in the document for this.
- **viem is the only chain library** (AD-8, confirmed 2026-12-25). Do not add ethers or `eas-sdk`. **Delegated attestations (AD-7) are still unconfirmed:** do not build the on-chain epic before the user confirms them.

## Data model notes

Plain Postgres. Tables live in schema `app` and migration history in schema `migrations`, managed by `node-pg-migrate` as a one-shot job. The app connects with a data-changes-only role. Primary keys are UUIDv7, generated in the domain and validated with the `uuid` package, never a regex. TypeORM uses decorator-free `EntitySchema`, with `synchronize` off. Avoid raw SQL outside migrations. The plan's old Supabase SQL and Row Level Security policies are gone.

## Engineering standards

- Node.js `>=24.24.0 <25 || >=26.15.1`, with CI on both lines.
- Test-driven development. Unit coverage is at least 95% on domain and application code. Infrastructure uses integration tests (Testcontainers, and a local Anvil node with EAS deployed). End-to-end tests use Playwright, with Gherkin through `playwright-bdd`.
- Error codes and English messages are constants in one catalogue, returned as RFC 9457 `application/problem+json`. No string literals at throw sites.
- JSDoc/TSDoc descriptions on exported symbols, with no type tags.
- Trunk-based development, Conventional Commits, DCO sign-off, Apache-2.0 licence.
- CI is the security gate: `osv-scanner`, `gitleaks`, CodeQL, `npm ci --ignore-scripts`, images pinned by digest. Aikido is a maintainer-side extra and is never required of contributors.

## Setup (when scaffolding starts)

Versions are verified in the spine's Stack section. A starting point:

```bash
nest new apps/api
npm install @nestjs/typeorm typeorm pg @nestjs/bullmq bullmq ioredis viem @modelcontextprotocol/sdk openid-client uuid zod pino
npm install --save-dev node-pg-migrate dependency-cruiser
```

Use TypeScript 6.0.x and ES modules throughout, because the lint and test tools do not support TypeScript 7 yet. Reverse lookup reads the Unstoppable Domains registry contracts on Ethereum, Polygon and Base through viem, with no API key. Do not add `@unstoppabledomains/resolution` or call their REST API. The E01 technical design (`arch-epic-sign-and-verify-one-credential.md` in the epic folder) holds the credential format, tables and API contract. The first stories must confirm the lookup against a real domain, and that delegated attestations work on Base and Polygon.

## Configuration

Environment variables are listed in `PROJECT_PLAN.md` section 5 (names are proposals, until `.env.example` replaces them). They cover the database and migrator roles, the two Redis URLs, session and lookup secrets, the issuer domain and keys, chain settings (`RPC_URL`, `CHAIN_ID`, `EAS_CONTRACT_ADDRESS`, `EAS_SCHEMA_UID`), the three lookup endpoints that replace `UNSTOPPABLE_API_KEY` (`UNS_ETHEREUM_RPC_URL`, `UNS_POLYGON_RPC_URL`, `UNS_BASE_RPC_URL`), Google sign-in settings, the alert webhook and the bulk CSV limits. Configuration is validated with zod at boot, and the app stops if it is invalid.
