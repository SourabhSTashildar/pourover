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
| Unstoppable Domains REST API | Needs an API key that new operators cannot get: the dashboard that issued keys answers 410 Gone |
| Unstoppable Domains registry contracts | `reverseNameOf(address)` needs no key. It returned `jim-unstoppable.x` on Polygon and a real `.u` name on Base. It returned an empty string for addresses with no record on Ethereum, Polygon and Base, as their documentation says. No Ethereum match was found to test |
| Registry addresses | [Their guide](https://docs.unstoppabledomains.com/web3/smart-contracts/quick-start/reverse-resolve-domains) and `uns-config.json` in `@unstoppabledomains/resolution` 9.3.3 give the same address on all three chains |
| Lookup time | 20 lookups, each asking all three chains at once, took 0.2 to 1.2 s through free public RPC endpoints from a development machine |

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
| `createRegistryResolver({ ethereum, polygon, base })`, which takes one RPC address per chain and returns a `DomainResolver` | Prove my domain, and developers who want the issuer check |
| `verifyCredential(file, options?)` | Developers |

```ts
type Chain = 'ethereum' | 'polygon' | 'base';

type DomainLookup =
  | { kind: 'match' }
  | { kind: 'mismatch'; found: string[] }        // every chain answered, none with this domain
  | { kind: 'unreachable'; silentChains: Chain[] };  // no match, and at least one chain gave no answer

/** Does this address resolve to this domain? A rejection counts as unreachable. */
type DomainResolver = (address: string, domain: string) => Promise<DomainLookup>;

interface VerifyOptions {
  resolver?: DomainResolver;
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
| `IdentityResolver` | `check(address, domain)` returns the `DomainLookup` above. It never throws for a network or provider failure. The adapter wraps `createRegistryResolver` | Prove my domain, Issue a certificate, Verify by id |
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
| `ISSUER_NOT_PROVEN` | 409 | All three chains answered, and none returned the domain |
| `ISSUER_CHANGED` | 409 | The settings differ from the active issuer identity |
| `IDEMPOTENCY_KEY_REUSED` | 422 | Same key, different content |
| `INTERNAL_ERROR` | 500 | Anything unexpected |
| `RESOLVER_UNAVAILABLE` | 503 | No match, and at least one chain gave no answer, while issuing. Sends `Retry-After` |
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
| `UNS_ETHEREUM_RPC_URL`, `UNS_POLYGON_RPC_URL`, `UNS_BASE_RPC_URL` | HTTPS addresses, all required. HTTP only for localhost, so tests can use a stub. `.env.example` suggests free public endpoints | Yes, because an RPC address often holds a provider key |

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
  participant R as IdentityResolver (three chains)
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
  I->>R: Does the address resolve to the domain? 5 s limit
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
  F -- yes --> G{"Ask all three chains, 5 s limit"}
  G -- "all answered, none with this domain" --> X
  G -- "no match, and a chain is silent" --> U["indeterminate"]
  G -- "any chain returns this domain" --> V["valid"]
```

A known failure therefore wins over an outage (E01-REQ-40) and spends no RPC call. "Document matches its row" means that the id, domain, address and hash in the row equal those in the document, so a document copied to another row fails.

**Domain lookup.** The adapter asks the three registries at the same moment and stops at the first match.

| Ethereum, Polygon and Base answer | Lookup | Issue | Verify |
| --- | --- | --- | --- |
| Any one returns the domain, whatever the others do | `match` | Goes on | `valid` |
| All answer, none with the domain | `mismatch` | Refused as not proven | `invalid` |
| None returns the domain, and one or more is silent | `unreachable` | Refused, retry later | `indeterminate` |

An outage on a chain that does not hold the operator's domain therefore changes nothing for genuine certificates.

A prototype of this rule gave the expected result in eight stubbed cases, and in four live ones that included a dead Base endpoint (2026-12-27).

**Start-up.** The api checks its settings, asks each RPC endpoint for its chain id, does one domain lookup, records the identity if it is the first proof, then listens. A failed lookup is logged and does not stop the start. An endpoint that answers with the wrong chain id does stop it, as a bad setting. A silent one does not. The api keeps no "proven" flag in memory, because each issue request checks again.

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

### AD-24 — Domain lookup reads three registry contracts, with no API key [ADOPTED]
- **Binds:** CAP-1, CAP-3, CAP-9; E03, E04, E05, E07, E09
- **Prevents:** a setup that new operators cannot complete, and a silent chain read as "no domain".
- **Rule:**
  - The resolver calls `reverseNameOf(address)` through viem on these contracts. The addresses are constants in `packages/credential`, not settings.

    | Chain | Chain id | Unstoppable Domains registry |
    | --- | --- | --- |
    | Ethereum | 1 | `0x049aba7510f45BA5b64ea9E658E342F904DB358D` |
    | Polygon | 137 | `0xa9a6A3626993D487d2Dbda3173cf58cA1a9D9e9f` |
    | Base | 8453 | `0xF6c1b83977DE3dEffC476f5048A0a84d3375d498` |

  - It asks all three at the same moment, at the latest block. One 5-second limit covers the whole lookup, and there is no retry.
  - A chain has answered only if its endpoint reported the right chain id and the call returned a string. An empty string means "no domain on this chain". A revert, empty data, an RPC error or a timeout is no answer.
  - Any match gives `match` at once. `mismatch` needs an answer from all three chains. Anything else is `unreachable`.
  - Domains are compared in lower case.
  - Logs name the chain and the kind of failure. They never hold the RPC address or viem's own message, because that message can contain the address and its key.
  - The project does not use the Unstoppable Domains REST API, `@unstoppabledomains/resolution` or ENS.
- **Why:** New operators cannot get the API key that the REST API needs, so this replaces the REST choice of earlier on 2026-12-27. An address can have one record on each chain, so a different name on one chain does not disprove the operator's domain on another. Asking every chain spares the operator from knowing which one holds their domain (`.u` is on Base). Cost: three RPC addresses to set, and trust in those providers. A provider that lies can change a result, so the operator chooses them.
- **Limit:** Unstoppable Domains also lists 13 endings on Solana and one on Sonic. An operator cannot issue with a domain on those chains.

### AD-25 — Verify runs local checks before the lookup
- **Binds:** CAP-3; E03, E04, E05
- **Prevents:** anonymous traffic using up the operator's RPC quota on certificates that already failed.
- **Rule:** The verify use case checks the signature, the recipient data and the issuer pair first. It calls `IdentityResolver` only if all three pass. The api does not cache or store a verification result.
- **Why:** A cold verify costs one database read and at most one lookup, which leaves almost the whole 3-second target (OKR-4, Good) to the lookup. The two metrics show which part is slow.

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
| Cold verify (OKR-4): Passable 5 s, Good 3 s | One database read and one lookup (AD-25). In an early test the slowest of 20 lookups took 1.2 s. A silent chain without a match takes the full 5 s, so an outage can miss Good. The reading that counts comes from the reference stack |
| Key secrecy (INV-1) | `Signer` never returns the key. Setting errors name the setting, not the value |
| Credential storage (INV-2) | `api_key` holds a SHA-256 hash and a prefix |
| Authenticated issuance (INV-3) | The key check runs before validation, lookup and signing |
| Issuer proof (INV-5) | Pair check, then live lookup on the chains (AD-24, AD-25) |
| Standalone (INV-6) | The only outside calls go to the three RPC endpoints that the operator chose |
| Unknown is not valid (INV-7) | Without a match, one silent chain makes the lookup `unreachable` (AD-24) |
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
| AD-8 | Reverse lookup also uses viem, behind `IdentityResolver` |
| AD-21 | The lookup reads three chains, and names when it counts as a match, a mismatch or an outage (AD-24) |
| Stack | The table above. Both scaffold assumptions are answered |
| Contract index | Credential format, REST API and verify response point to this design |

**For other epics.**

| Epic | What it must know |
| --- | --- |
| E02 | In E01 only the `admin` scope exists in practice, and it includes the others. E02 decides which scopes may issue and fetch a file |
| E03 | Until its cache and rate limits exist, anonymous verify traffic can use up the operator's RPC quota, at three calls each. Every certificate of one issuer needs the same lookup, so sharing one in-flight call would help |
| E05 | `RPC_URL` stays the chain for attestations and is separate from the three lookup endpoints. The signed issue date is a calendar date, and the EAS field `issuedAt` is in seconds. E05 fixes the conversion |
| E07 | If each of 500 rows checks the domain, a batch makes 1,500 RPC calls, which free endpoints may refuse. E07 decides whether a batch checks once. Its derived row keys must hold no recipient data and no hash of it (E01-REQ-30) |
| E09 | The guide explains the three RPC endpoints and lists them as outbound hosts. A load test of cold verify must stay below the RPC provider's limit, or it measures that limit |
| E11 | In E01 a missing recipient row gives `invalid`, because nothing can be erased yet. E11 changes it to "erased", and decides what a repeated idempotency key returns |

**Left to the stories:** file and class layout, zod schemas, log field names, histogram buckets, English message texts, the CI workflow, and the Postgres image digest.

**For Sofia:**

- Add this document to the epic's companions.
- [Issue a certificate](../tickets/story-issue-a-certificate.md): close both open questions. The format and the tables above answer them.
- [Prove my domain](../tickets/story-prove-my-domain.md): replace the library check and the REST fallback with the registry lookup (AD-24). It needs no API key. A person supplies only a domain whose reverse record points to a test wallet. The TypeScript check is answered.
- [Verify by id](../tickets/story-verify-by-id.md) and [Add online checks](../tickets/story-add-online-checks.md): add the case where one chain is silent and another matches.

## Open questions

| Question | Who answers | Needed by |
| --- | --- | --- |
| Does the operator's own domain match through the registry on Base? | The user supplies a domain whose reverse record points to a test wallet, in Prove my domain | Before that story closes |
| How long does the lookup take at p95 on the reference stack? | E09, with an early signal from Verify by id | The first release candidate |
