---
title: "Epic Technical Design: Sign and verify one credential (E01)"
template: arch-epic
label: "Epic Technical Design"
version: 1.1.0
category: delivery
status: final
companions:
  - contract.yaml
created: 2026-12-27
updated: 2026-12-27
sources:
  - ../epic-sign-and-verify-one-credential.md
  - ../prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md
  - ../../../initiative-self-hosted-certificate-issuer.md
  - ../../../prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md
  - ../../../arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md
---

# Epic Technical Design: Sign and verify one credential (E01)

## Table of Contents

- [Context and inherited spine](#context-and-inherited-spine)
- [Codebase grounding](#codebase-grounding)
- [Story seam contracts](#story-seam-contracts)
- [Data schema and migrations](#data-schema-and-migrations)
- [Component and state flows](#component-and-state-flows)
- [Invariants and decisions](#invariants-and-decisions)
- [Stack](#stack)
- [Spine impact and deferred](#spine-impact-and-deferred)
- [Open questions](#open-questions)

## Context and inherited spine

This design fixes what the seven stories of [the epic](../epic-sign-and-verify-one-credential.md) must share. [The Epic PRD](../prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md) leads on behaviour (E01-REQ-01 to E01-REQ-63), and [the architecture spine](../../../arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md) leads on technical rules.

| What | This epic |
| --- | --- |
| Capabilities | Off-chain issuance (CAP-1), the REST part of verification (CAP-3), the `verify` package (CAP-9), the first admin key (CAP-10) |
| Target | Cold verify (OKR-4): p95 Passable 5 s, Good 3 s. The user chose Good |
| Invariants | Key secrecy (INV-1), credential storage (INV-2), authenticated issuance (INV-3), issuer proof (INV-5), standalone (INV-6), unknown is not valid (INV-7), minimum disclosure (INV-10) |

**Binding spine decisions:** onion layering (AD-1), signed credential as source of truth (AD-2), erasable personal data (AD-3), three-state verification (AD-5), viem only (AD-8), API keys (AD-9), minimum disclosure (AD-10), persistence (AD-12), HTTP conventions (AD-13), test gates (AD-16), supply chain (AD-17), Node floors (AD-18), issuer identity history (AD-21).

## Codebase grounding

The repository holds no application code, so there is nothing to extend. These facts were checked on 2026-12-27 against published packages, documentation and a scratch project.

| Checked | Found |
| --- | --- |
| TypeScript 7 | Outside the declared range of `ts-jest` 29.4.16 (`<7`) and `typescript-eslint` 8.77.0 (`<6.1.0`). `@nestjs/cli` 12.1.0 itself depends on `~6.0.2` |
| TypeScript 6.0.3 with NestJS 12.7.6 and Jest 30.5.2 | A NestJS test passes on Node 24.21.0 when the workspace is ESM and Jest runs with `--experimental-vm-modules`. The same test compiled to CommonJS fails, because NestJS 12 ships as ESM only |
| `@unstoppabledomains/resolution` 9.3.3 | Has `reverse(address)`. It falls back to ENS, so it can return a name that is not an Unstoppable Domains name. It depends on `elliptic`, which has an open advisory (GHSA-848j-6mx2-7j84) with no non-breaking fix |
| Unstoppable Domains REST API | Reverse lookup exists for one address (`GET /resolve/reverse/{address}`) and for a list (`POST /resolve/reverse/query`). Documented limit: 20 calls per second per key. The documentation does not state the answer for an address with no reverse record. Only the list call is documented as limited to Unstoppable Domains names |

## Story seam contracts

[contract.yaml](contract.yaml) is the machine-readable REST contract, with every request, response and field. The OpenAPI file that the api generates must match it. This section holds what OpenAPI cannot say.

### Credential format, version 1

Settled in [Issue a certificate](../tickets/story-issue-a-certificate.md), then read by both verify paths. It cannot change for a certificate that is already signed.

**Signing domain:** `name` is `Pourover` and `version` is `1`. It has no `chainId`, `verifyingContract` or `salt`.

| Signed document (`Credential`), in this order | Type | Value |
| --- | --- | --- |
| `credentialVersion` | `uint16` | `1` |
| `certificateId` | `string` | UUIDv7, lower case with hyphens |
| `title` | `string` | As sent |
| `description` | `string` | As sent, or the empty string |
| `issueDate` | `string` | `YYYY-MM-DD`, a UTC calendar date |
| `issuerDomain` | `string` | Lower case |
| `issuerAddress` | `address` | Signing address |
| `badgeImageHash` | `bytes32` | 32 zero bytes means "no image" |
| `recipientCommitment` | `bytes32` | See below |

| Personal part (`RecipientData`), in this order | Type | Value |
| --- | --- | --- |
| `name` | `string` | As sent |
| `identifier` | `string` | As sent |
| `publicMetadata` | `string` | Canonical JSON text, `{}` when absent |
| `privateMetadata` | `string` | Canonical JSON text, `{}` when absent |
| `salt` | `bytes32` | 32 bytes from a CSPRNG |

- **Recipient commitment:** the EIP-712 `hashStruct` of `RecipientData`.
- **Document hash:** the full EIP-712 digest of `Credential` with the signing domain. It is what the key signs, what verify returns, and the `contentHash` of spine AD-3.
- **Signature:** 65 bytes, from the operator's key over the document hash.
- **Canonical JSON:** RFC 8785.

**Golden vector.** It uses Anvil's public first test account. viem 2.58.15 and ethers 6 gave the same three values on 2026-12-27. Commit it as a permanent test.

| Input | Value |
| --- | --- |
| Name, identifier | `Maya Rao`, `maya@example.com` |
| Public metadata, private metadata | `{"cohort":"2026-11"}`, `{}` |
| Salt | byte `0x11`, 32 times |
| Certificate id | `019b5f3a-7c00-7000-8000-000000000001` |
| Title, description, issue date | `Watercolour Basics`, empty, `2026-11-30` |
| Issuer domain, address | `example-academy.u`, `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266` |
| Badge image hash | 32 zero bytes |

| Output | Value |
| --- | --- |
| Commitment | `0x1121449d74c27078802e68ddd0536437eefc2df4d9e102c8639142b26c6f930f` |
| Document hash | `0x2d4f1297c9550ff740346cb0d5961d84123b2458b00ef9f4c3f5d9b068806a7f` |
| Signature | `0xe45b3894607f690024b73f17f8d302764f377b6ebb2cb0a771437f7ad75688816976827bc9d91f5f81169b9cfb46bfbdb628280ff7ae93e8b3930b60810a02831b` |

### Credential file

```json
{
  "format": "pourover-credential",
  "document": { "credentialVersion": 1, "certificateId": "…", "title": "…" },
  "recipient": { "name": "…", "identifier": "…", "publicMetadata": {}, "privateMetadata": {}, "salt": "0x…" },
  "signature": "0x…"
}
```

`document` holds all nine signed fields. Metadata is a JSON object here, and the reader rebuilds the canonical text. The file holds no document hash, because a reader must compute it.

| The package reads | Outcome |
| --- | --- |
| Not JSON, not an object, or `format` is not `pourover-credential` | Error `CREDENTIAL_FORMAT_INVALID` |
| `document.credentialVersion` is a positive integer the package does not know | Error `CREDENTIAL_VERSION_UNSUPPORTED`, before any other field is checked |
| A missing, mistyped or unknown field inside `document` or `recipient` | Error `CREDENTIAL_FORMAT_INVALID` |
| An unknown field at the top level | Ignored, and never returned |

An unknown field inside `document` is an error because the signature does not cover it. Ignoring it could make an added "grade" look signed.

### `packages/credential`

| Export | Used by |
| --- | --- |
| `canonicalJson`, `commitRecipient`, `hashDocument`, `credentialTypedData` | Issue a certificate |
| `checkSignature`, `checkRecipient` | Verify by id, and `verifyCredential` |
| `verifyCredential(file, options?)` | Developers |

```ts
interface VerifyOptions {
  /** Resolves to null when the address definitely has no domain. Rejects when there is no answer. */
  resolveDomain?: (address: string) => Promise<string | null>;
  /** The operator's API base address, for example https://certs.example.com/api/v1 */
  operatorApiUrl?: string;
}

type CheckOutcome = 'passed' | 'failed' | 'no_answer' | 'not_requested';

interface CredentialVerification {
  result: 'valid' | 'invalid' | 'indeterminate';
  checks: { signature: CheckOutcome; recipient: CheckOutcome; issuer: CheckOutcome; operator: CheckOutcome };
  issuerChecked: boolean;      // true only for passed or failed
  revocationChecked: boolean;  // true only when the operator returned a status for this exact document
  revoked: boolean | null;     // null when not checked
  documentHash: string;
  document: CredentialDocument;
  recipient: RecipientData;
}
```

A failed check or `revoked: true` gives `invalid`. Otherwise `no_answer` on a requested check gives `indeterminate`. Otherwise the result is `valid`.

| Operator's answer | `operator` check |
| --- | --- |
| Same document hash, and result `valid` or `indeterminate` | `passed` |
| Same document hash, and result `invalid` (the package follows the operator's own negative result, accepted by the user on 2026-12-27) | `failed` |
| Another document hash | `failed` |
| `404` with the problem code `CERTIFICATE_NOT_FOUND` | `failed` |
| Any other status, body, redirect or timeout | `no_answer` |

A plain `404` is `no_answer`, because a wrong address or a proxy can also send one.

### Ports

| Port | Contract | Stories |
| --- | --- | --- |
| `IdentityResolver` | `reverse(address)` returns `{ kind: 'domain', domain }`, `{ kind: 'none' }` or `{ kind: 'unreachable', reason }`. It never throws for a network or provider failure | Prove my domain, Issue a certificate, Verify by id |
| `Signer` | `address()` and `signDocument(document)`. No method returns the key | Prove my domain, Issue a certificate |
| `CredentialScheme` | Commit, hash and check, implemented with `packages/credential` | Issue a certificate, Verify by id |
| `Authenticator` | Bearer value in, `{ apiKeyId, scopes }` or a rejection out | Get my first admin key onward |
| `UnitOfWork` | Runs several repository writes in one transaction | Get my first admin key onward |

### Error catalogue

| Code | Status | When |
| --- | --- | --- |
| `REQUEST_INVALID` | 400 | Validation fails. `errors[]` lists each field with a code and its limit, never the value |
| `CERTIFICATE_ID_INVALID` | 400 | The id is not a UUIDv7 |
| `UNAUTHENTICATED` | 401 | No key, a malformed key or an unknown key. The body does not say which |
| `FORBIDDEN` | 403 | The key lacks the scope |
| `CERTIFICATE_NOT_FOUND` | 404 | No certificate has this id |
| `METHOD_NOT_ALLOWED` | 405 | Anything but `GET` on the verify path, so a posted credential file is refused |
| `ISSUER_NOT_PROVEN` | 409 | The lookup returned another domain or none |
| `ISSUER_CHANGED` | 409 | The settings differ from the active issuer identity |
| `IDEMPOTENCY_KEY_REUSED` | 422 | Same key, different content |
| `INTERNAL_ERROR` | 500 | Anything unexpected |
| `RESOLVER_UNAVAILABLE` | 503 | No usable answer while issuing. Sends `Retry-After` |
| `DATABASE_UNAVAILABLE` | 503 | The database cannot be read or written |

Verify notices use fixed codes: `SIGNATURE_MISMATCH`, `RECIPIENT_MISMATCH`, `ISSUER_NOT_RECOGNISED`, `ISSUER_DOMAIN_MISMATCH` and `ISSUER_CHECK_UNAVAILABLE`.

### Settings

| Name | Rule | Secret |
| --- | --- | --- |
| `PORT`, `METRICS_PORT` | Port number, defaults 4000 and 9464. They must differ | No |
| `DATABASE_URL` | Postgres address with the app role | Yes |
| `MIGRATOR_DATABASE_URL` | Postgres address with the owner role. Only the migrator reads it | Yes |
| `ISSUER_DOMAIN` | Trimmed and lower-cased | No |
| `ISSUER_PRIVATE_KEY` | 32-byte hex, a valid secp256k1 key | Yes |
| `RECIPIENT_LOOKUP_KEY` | At least 32 bytes, hex | Yes |
| `UNSTOPPABLE_API_KEY` | Not empty | Yes |
| `UNSTOPPABLE_API_URL` | HTTPS address, default `https://api.unstoppabledomains.com/resolve`. HTTP only for localhost, so tests can use a stub | No |

The first-key command reads only `DATABASE_URL`.

## Data schema and migrations

```mermaid
erDiagram
  ISSUER_IDENTITY {
    uuid id PK
    text domain
    text address
    text status "active, retired, compromised"
    timestamptz proven_at
    timestamptz trusted_until "null while active"
  }
  API_KEY {
    uuid id PK
    text key_prefix
    text key_hash UK
    text_array scopes
  }
  AUDIT_EVENT {
    uuid id PK
    text action
    text actor_type "api_key, cli"
    uuid actor_id "null for cli"
    text subject_type
    uuid subject_id
    timestamptz occurred_at
  }
  CERTIFICATE {
    uuid id PK
    text status "queued, issued, revoked"
    smallint credential_version
    jsonb signed_document
    text document_hash UK
    text signature
    text issuer_domain
    text issuer_address
    timestamptz recorded_at "database time"
  }
  RECIPIENT {
    uuid certificate_id PK
    text name
    text identifier
    text lookup_hash
    text salt
    text public_metadata "canonical JSON"
    text private_metadata "canonical JSON"
  }
  IDEMPOTENCY_KEY {
    text key PK
    uuid certificate_id UK
    boolean issue_date_defaulted
  }
  CERTIFICATE ||--o| RECIPIENT : "personal data of"
  CERTIFICATE ||--o| IDEMPOTENCY_KEY : "first issued with"
```

*All tables are in schema `app`. Every table has `created_at`, and the mutable ones also have `updated_at`. No table links to `issuer_identity`: verification compares the domain and address pair.*

| Migration | Story | Creates | App role may |
| --- | --- | --- | --- |
| 1 | Prove my domain | Schema `app`, `issuer_identity`, unique index on `status` where `active` | Select, insert, update |
| 2 | Get my first admin key | `api_key`, `audit_event` | `api_key`: select, insert, update. `audit_event`: select, insert |
| 3 | Issue a certificate | `certificate`, `recipient`, index `ix_recipient_lookup_hash` | `certificate`: select, insert, update. `recipient`: select, insert |
| 4 | Repeat a request safely | `idempotency_key` | Select, insert |

- **Rights are given per table.** E11 adds the delete right on `recipient` when it builds erasure.
- **Metadata is text, not `jsonb`.** The stored text is exactly what was hashed. `signed_document` is `jsonb`, because its hash does not depend on key order.
- **Hex values are lower case**, including addresses. The api adds the checksum form when it responds.
- **`recorded_at` comes from the database** (`now()`), not from the `Clock` port, as spine AD-21 requires.
- **API key format:** `pvr_` and 32 CSPRNG bytes in base64url. `key_hash` is the SHA-256 of the whole key, and `key_prefix` is its first 12 characters.
- **Lookup hash:** HMAC-SHA-256 of the trimmed, lower-case identifier, with `RECIPIENT_LOOKUP_KEY`.
- **Audit actions in E01:** `api_key.created` and `certificate.issued`.
- **Rollback:** each migration only adds tables, and has a down step for development. After 1.0, the fix for a bad migration is a new one.

The tables, both unique rules and the rights ran on PGlite (Postgres in WebAssembly) on 2026-12-27. A second active identity, a table change and an audit delete were all refused.

## Component and state flows

**Issue.** Each step runs only if the one before it passes.

```mermaid
sequenceDiagram
  participant C as Caller
  participant H as REST controller
  participant I as Issue use case
  participant R as IdentityResolver
  participant S as Signer
  participant P as Postgres
  C->>H: POST /certificates
  H->>P: Find the API key by its hash
  H->>I: Authenticated request
  I->>I: Validate every field
  opt Idempotency-Key was sent
    I->>P: Find the earlier certificate
    Note over I,P: Same content returns it now, with no lookup or signature
  end
  I->>P: Read the active issuer identity
  Note over I: Settings differ, stop with ISSUER_CHANGED
  I->>R: Reverse lookup, 5 s limit
  Note over I: No match or no answer, stop
  I->>P: Record the identity if none is active yet
  I->>S: Sign the document
  I->>P: One transaction: certificate, recipient, idempotency key, audit event
  I-->>C: 201 with certificate id and credential file
```

**Two requests with one idempotency key at the same moment.** Both may sign. The primary key on `idempotency_key` lets one transaction commit. The other rolls back completely, reads the first certificate, compares the content and returns it with `200`.

**Comparing content.** The api compares the new request with the stored signed document and recipient row, field by field. The idempotency record holds only `issue_date_defaulted`, so a repeat without a date still matches on a later day. A request that adds an explicit date is different content.

**Verify.** Local checks run first, and the lookup runs only when they pass.

```mermaid
flowchart TD
  A["GET /certificates/{id}/verify"] --> B{"UUIDv7?"}
  B -- no --> B1["400"]
  B -- yes --> C{"Read certificate, recipient and active identity"}
  C -- "database down" --> C1["503"]
  C -- "no such id" --> C2["404"]
  C -- found --> D{"Document matches its row, and signature matches the address?"}
  D -- no --> X["invalid"]
  D -- yes --> E{"Recipient data gives the commitment?"}
  E -- no --> X
  E -- yes --> F{"Domain and address are the active identity?"}
  F -- no --> X
  F -- yes --> G{"Reverse lookup, 5 s limit"}
  G -- "other domain or none" --> X
  G -- "no answer" --> U["indeterminate"]
  G -- "same domain" --> V["valid"]
```

A known failure therefore wins over an outage (E01-REQ-40) and spends no Unstoppable Domains call. "Document matches its row" means that the id, domain, address and hash in the row equal those in the document, so a document copied to another row fails.

**Start-up.** The api checks its settings, does one reverse lookup, records the identity if it is the first proof, then listens. A failed lookup is logged and does not stop the start. The api keeps no "proven" flag in memory, because each issue request checks again.

**First admin key.** The command reads for an admin key and inserts the new one in a single `SERIALIZABLE` transaction. If two runs collide, Postgres aborts one. That run retries once, finds the key and refuses.

## Invariants and decisions

### AD-22 — The credential format is frozen per version [ADOPTED]
- **Binds:** CAP-1, CAP-2, CAP-3, CAP-9; E05, E06
- **Prevents:** a signer and a checker that hash different bytes, which would make genuine certificates fail for good.
- **Rule:** `packages/credential` is the only code that builds typed data, commitments and document hashes. It uses the types, order and signing domain in [Credential format, version 1](#credential-format-version-1). The signing domain's `version` always equals the credential version. Renaming the project does not change the signing name `Pourover`. The golden vector is a permanent test.
- **Why:** The user confirmed the name and format on 2026-12-27. Off-chain certificates belong to no chain, so there is no `chainId`.

### AD-23 — Recipient text is hashed exactly as stored [ADOPTED]
- **Binds:** CAP-1, CAP-3, CAP-9, CAP-11; E06, E07, E08
- **Prevents:** a certificate that turns `invalid` because one path trimmed a name or reordered metadata.
- **Rule:** The api stores and hashes the title, description, name and identifier as received, without trimming or Unicode normalisation. Metadata is a JSON object, stored and hashed as RFC 8785 text. The api rejects U+0000 and unpaired surrogates in any text, because Postgres and UTF-8 cannot carry them. A character limit counts Unicode code points. The 16 KB limit counts the UTF-8 bytes of the canonical text. A required field that holds only white space counts as missing.
- **Why:** The user chose canonical JSON on 2026-12-27. The package has its own small implementation, which gave the same output as the `canonicalize` package on test input.

### AD-24 — Reverse lookup uses the Unstoppable Domains REST API [ADOPTED]
- **Binds:** CAP-1, CAP-3; E03, E04, E07
- **Prevents:** an ENS name accepted as an issuer domain, an open advisory next to the signing key, and an outage read as "no domain".
- **Rule:**
  - The adapter sends `POST /reverse/query` with one address and the operator's key. It does not depend on `@unstoppabledomains/resolution`.
  - One 5-second limit covers the whole call, including the body. There is no retry.
  - `domain` needs status 200, a body that passes the zod schema, and exactly one item with `meta.reverse` true, a type other than `Ens`, and an owner equal to the address when an owner is present.
  - `none` needs status 200, a body that passes the schema, and no item. Everything else is `unreachable`, including 401, 403, 404, 429 and 5xx.
  - Domains are compared in lower case.
  - [ASSUMPTION: an address with no reverse record gives an empty list. The live lookup in Prove my domain confirms it for one address with a record and one without, and saves both answers as test fixtures.]
- **Why:** The user chose the REST API on 2026-12-27. The list call is used for a single address because its documentation limits it to Unstoppable Domains names. A wrong `none` would mark genuine certificates `invalid`, so every unclear answer counts as an outage.

### AD-25 — Verify runs local checks before the lookup
- **Binds:** CAP-3; E03, E04, E05
- **Prevents:** anonymous traffic using up the operator's lookup quota on certificates that already failed.
- **Rule:** The verify use case checks the signature, the recipient data and the issuer pair first. It calls `IdentityResolver` only if all three pass. The api does not cache or store a verification result.
- **Why:** A cold verify costs one database read and at most one outside call, which leaves almost the whole 3-second target (OKR-4, Good) to the lookup. The two metrics show which part is slow.

### AD-26 — Idempotency keys belong to the deployment
- **Binds:** CAP-1; E02, E05, E07, E08, E11
- **Prevents:** a second certificate when another API key repeats a request, and recipient data in the idempotency record.
- **Rule:** An `Idempotency-Key` is 1 to 255 visible ASCII characters and is unique across the deployment, not per API key. It is written in the same transaction as the certificate. The api compares content against the stored certificate and stores no hash of the request. A replay returns `200`, runs before the issuer checks, and needs the same scope as issuing. "Refuse every issue request" in E01-REQ-06 means every request that would sign, so a replay still works after a settings change (accepted by the user on 2026-12-27). The API documentation says not to put personal data in the key.
- **Why:** A CSV uploaded again by another operator must issue nothing twice. A replay signs nothing, so it works during an outage and after a settings change.

### AD-27 — Metrics listen on their own port
- **Binds:** CAP-3, CAP-6; E05, E09
- **Prevents:** traffic figures on the public hostname.
- **Rule:** The api serves Prometheus metrics at `/metrics` on `METRICS_PORT`, never on `PORT`. The reverse proxy does not route to `METRICS_PORT`. Verify records `pourover_verify_duration_seconds` and `pourover_domain_lookup_duration_seconds`. Labels hold only the outcome and the purpose, never an id, a domain or an address.

### AD-28 — ES modules throughout
- **Binds:** all
- **Prevents:** packages that cannot load each other or run under the test runner.
- **Rule:** Every workspace sets `"type": "module"` and compiles with `module: nodenext`. Jest runs with `--experimental-vm-modules`. TypeScript is 6.0.x until `ts-jest`, `typescript-eslint` and `@nestjs/cli` all support 7.
- **Why:** NestJS 12 ships only as ES modules. The [codebase checks](#codebase-grounding) show the CommonJS build failing.

**Check against targets and invariants.**

| Item | How this design clears it |
| --- | --- |
| Cold verify (OKR-4): Passable 5 s, Good 3 s | One database read and one lookup (AD-25). The lookup time is not measured yet. If it alone exceeds 3 s at p95, Good is out of reach for a cold call, and the user decides whether to accept Passable |
| Key secrecy (INV-1) | `Signer` never returns the key. Setting errors name the setting, not the value |
| Credential storage (INV-2) | `api_key` holds a SHA-256 hash and a prefix |
| Authenticated issuance (INV-3) | The key check runs before validation, lookup and signing |
| Issuer proof (INV-5) | Pair check, then live lookup (AD-24, AD-25) |
| Standalone (INV-6) | The only outside call goes to Unstoppable Domains |
| Unknown is not valid (INV-7) | Any unclear lookup answer is `unreachable` (AD-24) |
| Minimum disclosure (INV-10) | `contract.yaml` closes the verify response with `additionalProperties: false` |

## Stack

New or changed against the spine, checked in the npm registry on 2026-12-27. Everything else keeps the spine's version.

| Name | Version | Change |
| --- | --- | --- |
| `typescript` | 6.0.3 | Replaces 7.1.2 |
| `@unstoppabledomains/resolution` | — | Removed (AD-24) |
| `@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`, `@nestjs/testing` | 12.7.6 | Was 12.7.3 |
| `@nestjs/cli` | 12.1.0 | New |
| `@nestjs/swagger` | 12.2.0 | Was 12.1.3 |
| `@nestjs/typeorm` | 12.0.4 | Was 12.0.3 |
| `viem` | 2.58.15 | Was 2.58.14 |
| `ts-jest` | 29.4.16 | New |
| `typescript-eslint` | 8.77.0 | New |
| `prom-client` | 15.1.3 | New |

## Spine impact and deferred

**Applied to the spine on 2026-12-27:**

| Spine part | Change |
| --- | --- |
| AD-2 | `packages/credential` also uses `uuid`, which has no dependencies. The package must validate the id from a file before it puts it in an address |
| AD-13 | An idempotency key is unique per deployment (AD-26) |
| Ports | Adds `CredentialScheme` and `UnitOfWork` |
| Stack | The table above. Both scaffold assumptions are answered, except the live lookup |
| Contract index | Credential format, REST API and verify response point to this design |

**For other epics.**

| Epic | What it must know |
| --- | --- |
| E02 | In E01 only the `admin` scope exists in practice, and it includes the others. E02 decides which scopes may issue and fetch a file |
| E03 | Until its cache and rate limits exist, anonymous verify traffic can use up the operator's 20 lookups per second. Every certificate of one issuer needs the same lookup, so sharing one in-flight call would help |
| E05 | The signed issue date is a calendar date, and the EAS field `issuedAt` is in seconds. E05 fixes the conversion |
| E07 | At 20 lookups per second, 500 rows that each check the domain need at least 25 seconds. That fits the 2-minute target (OKR-5, Good). Its derived row keys must hold no recipient data and no hash of it (E01-REQ-30) |
| E09 | Load tests of cold verify must stay below 20 requests per second, or they measure the provider's limit |
| E11 | In E01 a missing recipient row gives `invalid`, because nothing can be erased yet. E11 changes it to "erased", and decides what a repeated idempotency key returns |

**Left to the stories:** file and class layout, zod schemas, log field names, histogram buckets, English message texts, the CI workflow, and the Postgres image digest.

**For Sofia:** add this document to the epic's companions, and close both open questions in [Issue a certificate](../tickets/story-issue-a-certificate.md). The format and the tables above answer them.

## Open questions

| Question | Who answers | Needed by |
| --- | --- | --- |
| What does the list call return for an address with no reverse record, and does a real `.u` name come back with `meta.reverse` true? | The user supplies a key, a domain and a wallet for the live lookup in Prove my domain | Before that story closes |
| How long does the lookup take at p95? | Verify by id, from its early load test | Before that story closes |
