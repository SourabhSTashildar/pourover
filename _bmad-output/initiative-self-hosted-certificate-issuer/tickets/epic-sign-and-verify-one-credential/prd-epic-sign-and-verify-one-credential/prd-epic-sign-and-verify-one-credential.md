---
title: "Epic PRD: Sign and verify one credential (E01)"
template: prd-epic
label: "Epic PRD"
version: 1.2.0
status: draft
created: 2026-12-27
updated: 2026-12-27
sources:
  - ../epic-sign-and-verify-one-credential.md
  - ../../../initiative-self-hosted-certificate-issuer.md
  - ../../../prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md
  - ../../../arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md
---

# Epic PRD: Sign and verify one credential (E01)

## Table of Contents

- [Context](#context)
- [Journeys and flows](#journeys-and-flows)
- [Requirements](#requirements)
- [Rules, edge cases and failure modes](#rules-edge-cases-and-failure-modes)
- [Instrumentation](#instrumentation)
- [Seams](#seams)
- [Product specifics](#product-specifics)
- [Changes to the parent](#changes-to-the-parent)
- [Chunky story slice map](#chunky-story-slice-map)
- [Open questions](#open-questions)

## Context

**Objective.** An operator issues one off-chain certificate through the REST API and verifies it as signed by their own domain, and a developer validates the credential file offline.

**Parent.** [The initiative PRD](../../../prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md#e01-sign-and-verify-one-credential) leads on product, and [the architecture spine](../../../arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md) leads on technical decisions. [The epic ticket](../epic-sign-and-verify-one-credential.md) holds the done-when checks. Nouns are the parent's [shared nouns](../../../prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md#shared-nouns-and-seams).

| What | This epic |
| --- | --- |
| Owns | Off-chain issuance (CAP-1), the `verify` package (CAP-9), the REST part of verification (CAP-3), the first admin key of operator access (CAP-10) |
| Moves | Cold verify (OKR-4 -> Good, 3 s) |
| Bound by | Key secrecy (INV-1), credential storage (INV-2), authenticated issuance (INV-3), issuer proof (INV-5), standalone (INV-6), unknown is not valid (INV-7), minimum disclosure (INV-10) |

**Out of this epic.**

| Not here | Owner |
| --- | --- |
| Google sign-in, more API keys, key revocation, the scope matrix | E02 |
| The public verify page, the proof-facts cache, rate-limit numbers | E03 |
| Revoking a certificate, retiring an issuer identity or marking it compromised | E04 |
| On-chain issuance | E05 |
| Templates, badge images, the dashboard, share URLs | E06, with the page from E03 |
| The compose stack and the operator's setup guide | E09 |

**Decided by the user on 2026-12-27.**

| Decision | Effect |
| --- | --- |
| Aim for the Good band of OKR-4 | Cold verify answers within 3 s at p95 |
| The operator may set a past issue date, never a future one | Verify also shows the recorded time, so a backdated certificate is visible as such |
| Issuing stops while the domain lookup is down | Every issue request checks the domain live |
| The signed document has an optional description | It is tamper-evident from version 1, and it is public |

## Journeys and flows

The people, domains and values below are examples.

**E01-UJ-1 — The operator issues a first certificate that carries their own domain.** Asha runs a small course provider. Asha owns `example-academy.u`, whose reverse record points to Asha's wallet, and has a server with Postgres.

1. Asha sets the domain, the signing key and the other settings, then starts the api. The api checks the settings and proves the domain (E01-REQ-01 to E01-REQ-05).
2. Asha runs the first-key command. It shows one admin key, once (E01-REQ-07 to E01-REQ-10).
3. Asha sends an issue request with the key: title "Watercolour Basics", recipient Maya Rao, identifier `maya@example.com`, issue date 30 November 2026 (E01-REQ-11 to E01-REQ-16).
4. The api checks the domain live, signs and stores the certificate, and records the action with no recipient data in the audit trail or logs (E01-REQ-17 to E01-REQ-24, E01-REQ-31, E01-REQ-32).
5. **Value moment:** the api returns the certificate id and the credential file, signed by `example-academy.u` (E01-REQ-25).

*Resolution:* Asha sends the credential file to Maya. If Asha loses it, Asha requests it again (E01-REQ-27).

**E01-UJ-2 — A verifier learns who issued a certificate, with no account.** Tomas builds hiring software and has a certificate id from a candidate.

1. Tomas's system sends a verify request with the id and no key (E01-REQ-33).
2. The api checks the signature, the recipient data and the live domain (E01-REQ-34 to E01-REQ-41).
3. **Value moment:** the response reads `valid`, issued by `example-academy.u` to Maya Rao, issue date 30 November 2026, recorded on 27 December 2026 (E01-REQ-43, E01-REQ-44).

*Resolution:* the system accepts the certificate. It never sees Maya's email address (E01-REQ-43). A later check is answered fresh, not from a stored copy (E01-REQ-42).

**E01-UJ-3 — A developer validates a credential file with no network.** Lin receives Maya's credential file and works in an environment with no outbound access.

1. Lin adds the `verify` package and passes it the file (E01-REQ-49).
2. The package checks the signature and the recipient data (E01-REQ-49, E01-REQ-50).
3. **Value moment:** the package reports `valid`, with `revocationChecked: false` and `issuerChecked: false`, so Lin knows what is still unproven (E01-REQ-51).
4. Later, with network access, Lin supplies a domain resolver and the operator's verify address. The package adds both checks (E01-REQ-54 to E01-REQ-60).

*Resolution:* Lin decides which checks the use case needs.

**Alternate flows.**

| Flow | What the person sees |
| --- | --- |
| Asha's domain does not point to the wallet yet | The api starts, and every issue request is refused with a message that says the domain is not proven (E01-REQ-18) |
| Unstoppable Domains is down while Asha issues | The request is refused with a message to retry, and nothing is signed (E01-REQ-19) |
| Unstoppable Domains is down while Tomas verifies | `indeterminate`, never `valid` (E01-REQ-39) |
| Asha's network drops after sending the request | Asha repeats it with the same idempotency key and gets the first certificate, not a second one. The same key with different content is refused (E01-REQ-28 to E01-REQ-30) |

**Who may do what in this epic.**

| Caller | Issue | Fetch a credential file | Verify |
| --- | --- | --- | --- |
| Holder of the first admin key | Yes | Yes | Yes |
| Anyone else | No | No | Yes |

```mermaid
flowchart TD
  V["Verify request with a certificate id"] --> F{"Certificate exists?"}
  F -- no --> N["Not found, no result"]
  F -- yes --> S{"Signature and recipient data match?"}
  S -- no --> I["invalid"]
  S -- yes --> A{"Issued by the active issuer identity?"}
  A -- no --> I
  A -- yes --> D{"Live domain lookup"}
  D -- "other domain or none" --> I
  D -- "no answer in time" --> U["indeterminate"]
  D -- "same domain" --> OK["valid"]
```

*How a verify request reaches its result. E04 adds revocation and past issuer identities.*

## Requirements

**Start and issuer identity**

- **E01-REQ-01 — Settings check:** WHEN the api starts, the api shall validate its configuration before it accepts a request.
- **E01-REQ-02 — Bad settings:** IF the configuration is invalid, THEN the api shall stop with an error that names each invalid setting.
- **E01-REQ-03 — Secrets in errors:** The api shall never show the value of a secret setting in an error.
- **E01-REQ-04 — Unproven start:** IF the configured domain is not proven at start, THEN the api shall start with issuing refused. [ASSUMPTION: the api still starts, so that verify keeps working.]
- **E01-REQ-05 — Identity record:** WHEN reverse resolution first proves the configured domain and signing address, the api shall record the pair as the active issuer identity with the time of proof.
- **E01-REQ-06 — Changed settings:** IF the configured domain and signing address differ from the active issuer identity, THEN the api shall refuse every issue request without changing the recorded identity.

**First admin key**

- **E01-REQ-07 — First key:** WHEN the operator runs the first-key command and no admin key exists, the command shall create one API key with the `admin` scope.
- **E01-REQ-08 — Shown once:** The first-key command shall show the full key only at creation.
- **E01-REQ-09 — Second run:** IF an admin key already exists, THEN the first-key command shall refuse to create a key.
- **E01-REQ-10 — Key audit:** WHEN the first-key command creates a key, the command shall append an audit event that holds the key's id and not the key.

**Issue**

- **E01-REQ-11 — No valid key:** IF an issue request has no valid API key, THEN the api shall reject the request before it checks the domain or signs.
- **E01-REQ-12 — Missing fields:** IF an issue request lacks the title, recipient name or recipient identifier, THEN the api shall reject the request with an error that lists each missing field.
- **E01-REQ-13 — Field limits:** IF a field exceeds its limit in [Credential version 1](#credential-version-1), THEN the api shall reject the request with an error that lists each such field.
- **E01-REQ-14 — Default date:** WHEN an issue request has no issue date, the api shall use the current UTC date.
- **E01-REQ-15 — Past date:** WHEN an issue request has a past issue date, the api shall put that date in the signed document.
- **E01-REQ-16 — Future date:** IF the issue date is later than the current UTC date, THEN the api shall reject the request.
- **E01-REQ-17 — Live domain check:** WHEN an issue request passes validation, the api shall check the issuer domain by live reverse resolution before it signs.
- **E01-REQ-18 — Domain not proven:** IF reverse resolution returns another domain or no domain, THEN the api shall refuse the issue request with an error that says the domain is not proven.
- **E01-REQ-19 — Lookup down at issue:** IF the domain resolver gives no usable answer within 5 seconds, THEN the api shall refuse the issue request with an error that says to retry.
- **E01-REQ-20 — Signature:** WHEN the domain check passes, the api shall sign the signed document of [Credential version 1](#credential-version-1) with the operator's signing key.
- **E01-REQ-21 — No personal fields signed:** The api shall never copy the recipient name, identifier, metadata or salt into the signed document.
- **E01-REQ-22 — New salt:** The api shall generate a new random salt for each certificate.
- **E01-REQ-23 — Certificate record:** WHEN the api has signed the document, the api shall store the certificate in state `issued` with its signed document, domain, signing address and recorded time.
- **E01-REQ-24 — Recipient record:** The api shall store the recipient name, identifier, lookup hash, salt and metadata only in the recipient record.
- **E01-REQ-25 — Issue response:** WHEN the api has stored the certificate, the api shall return the certificate id and the credential file.
- **E01-REQ-26 — Storage failure:** IF the api cannot store the certificate, THEN the api shall return an error without a certificate id or credential file.
- **E01-REQ-27 — File again:** WHEN a caller with a valid API key requests the credential file of a certificate, the api shall return the file. [ASSUMPTION: E01 includes this, because the PRD says the API returns the file.]
- **E01-REQ-28 — Safe repeat:** WHEN an issue request repeats an earlier idempotency key with the same content, the api shall return the first certificate.
- **E01-REQ-29 — Key reuse:** IF an issue request repeats an idempotency key with different content, THEN the api shall reject the request.
- **E01-REQ-30 — Idempotency privacy:** The api shall keep recipient data, and any hash of it, out of the idempotency record.
- **E01-REQ-31 — Issue audit:** WHEN the api issues a certificate, the api shall append an audit event that holds ids and no recipient data.
- **E01-REQ-32 — Clean logs:** The api shall never write recipient data, a salt, an API key or the signing key to a log.

**Verify by certificate id**

- **E01-REQ-33 — Open access:** The api shall accept a verify request without an API key.
- **E01-REQ-34 — Valid:** WHEN the signature, recipient data and issuer checks all pass, the api shall report `valid`.
- **E01-REQ-35 — Bad signature:** IF the signature does not match the stored signed document and signing address, THEN the api shall report `invalid`.
- **E01-REQ-36 — Altered recipient:** IF the stored recipient data does not reproduce the recipient commitment, THEN the api shall report `invalid`. [ASSUMPTION: the spine names this check only for the `verify` package. Without it, a name changed in the database would show as `valid`.]
- **E01-REQ-37 — Unknown issuer:** IF the certificate's domain and signing address are not the active issuer identity, THEN the api shall report `invalid`.
- **E01-REQ-38 — Domain mismatch:** IF live reverse resolution of the signing address returns another domain or no domain, THEN the api shall report `invalid`.
- **E01-REQ-39 — Lookup down at verify:** IF the domain resolver gives no usable answer within 5 seconds and no other check fails, THEN the api shall report `indeterminate`.
- **E01-REQ-40 — Failure wins:** IF a check fails while the domain resolver is unreachable, THEN the api shall report `invalid`.
- **E01-REQ-41 — Notice:** IF the result is `invalid` or `indeterminate`, THEN the api shall return a fixed notice that names the check that failed or did not run.
- **E01-REQ-42 — No stale copies:** The api shall tell clients and proxies to revalidate every verify response.
- **E01-REQ-43 — Allowed fields:** The api shall return only the verification result and the public allow-list of spine AD-10 in a verify response.
- **E01-REQ-44 — Two dates:** The api shall return the issue date and the recorded time as separate fields.
- **E01-REQ-45 — Not found:** IF no certificate has the requested id, THEN the api shall return a not-found error without a verification result.
- **E01-REQ-46 — Malformed id:** IF the certificate id is malformed, THEN the api shall return a request error without a verification result.
- **E01-REQ-47 — Database down:** IF the api cannot read the certificate from the database, THEN the api shall return a service error without a verification result.
- **E01-REQ-48 — No file intake:** The api shall accept only a certificate id in a verify request, never a credential file.

**`verify` package**

- **E01-REQ-49 — Offline validation:** WHEN a caller supplies a credential file, the package shall validate the signature and the recipient commitment without a network call.
- **E01-REQ-50 — Altered file:** IF the signature or the recipient commitment does not match, THEN the package shall report `invalid`.
- **E01-REQ-51 — Honest flags:** WHEN a check did not run, the package shall report it as `revocationChecked: false` or `issuerChecked: false`.
- **E01-REQ-52 — Unknown version:** IF the package does not support the file's credential version, THEN the package shall return an unsupported-version error without a verification result.
- **E01-REQ-53 — Unreadable file:** IF the file is not a credential file, THEN the package shall return a format error without a verification result.
- **E01-REQ-54 — Issuer check:** WHERE the caller supplies a domain resolver, the package shall check that the signing address resolves to the domain in the signed document.
- **E01-REQ-55 — Issuer mismatch:** IF the supplied resolver returns another domain or no domain, THEN the package shall report `invalid`.
- **E01-REQ-56 — Online check:** WHERE the caller supplies the operator's verify address, the package shall compare the file's document hash with the hash in the verify response.
- **E01-REQ-57 — Borrowed id:** IF the document hashes differ or the operator has no such certificate, THEN the package shall report `invalid`.
- **E01-REQ-58 — Revocation status:** WHERE the caller supplies the operator's verify address, the package shall report the revocation status from the verify response.
- **E01-REQ-59 — Requested check down:** IF a check that the caller requested gives no answer and no other check fails, THEN the package shall report `indeterminate`.
- **E01-REQ-60 — No address from the file:** The package shall never take a resolver or verify address from the credential file.
- **E01-REQ-61 — Old versions:** The package shall validate every credential version published since 1.0.

**Cold verify budget**

- **E01-REQ-62 (OKR-4) — Cold verify time:** WHILE no proof facts are cached, the api shall answer 95% of verify requests within 3 seconds on the reference stack.
- **E01-REQ-63 (OKR-4) — Time record:** WHEN the api answers a verify request, the api shall record the total time and the domain lookup time as separate metrics.

## Rules, edge cases and failure modes

### Credential version 1

This closes the initiative PRD's question on credential fields (OQ-6). The technical design fixes types and encoding.

| Part | Field | Required | Limit |
| --- | --- | --- | --- |
| Signed document | Credential version | Set by the api | `1` |
| Signed document | Certificate id | Set by the api | — |
| Signed document | Title | Yes | 200 characters |
| Signed document | Description | No | 1,000 characters |
| Signed document | Issue date | No, defaults to today | Not in the future |
| Signed document | Issuer domain and address | Set by the api | — |
| Signed document | Badge image hash | Always "no image" in E01. E06 fills it | — |
| Signed document | Recipient commitment | Set by the api | — |
| Personal part | Recipient name | Yes | 200 characters |
| Personal part | Recipient identifier | Yes | 320 characters |
| Personal part | Public metadata, private metadata | No | 16 KB each |
| Personal part | Salt | Set by the api | — |

[ASSUMPTION: all six numeric limits. 320 characters fits the longest email address.]

**Version rules.** [ASSUMPTION: proposed here, not yet confirmed.]

- Adding, removing or renaming a signed field, or changing its meaning, raises the version by one.
- An issued certificate keeps its version. Nothing is re-signed.
- An empty optional field is still part of the signed document, so nobody can add a description later.

### Cases

| Case | What the product does | Requirement |
| --- | --- | --- |
| Metadata sent without saying public or private | Stores it as private | Spine AD-10 |
| Two identical requests with no idempotency key | Issues two certificates | — |
| Two requests with the same idempotency key at the same moment | Issues one certificate and returns it to both | E01-REQ-28 |
| An idempotency key used months ago | Still honoured. Keys do not expire, because E07 needs a re-upload to issue nothing twice [ASSUMPTION] | E01-REQ-28 |
| Unstoppable Domains answers "too many requests" or a server error | Not a usable answer, so it counts as unreachable | E01-REQ-19, E01-REQ-39 |
| Unstoppable Domains answers that the address has no domain | A definite answer, so the issuer check fails | E01-REQ-18, E01-REQ-38 |
| Domain and wallet match, but in different letter case | Treated as the same | E01-REQ-17, E01-REQ-38 |
| Identifier written as ` Maya@Example.com ` | Stored as typed. The lookup hash uses the trimmed, lower-case form, so E11 can find it [ASSUMPTION] | E01-REQ-24 |
| Operator in India issues at 03:00 local time | "Today" is the UTC date, so the default is the day before, and the local date is refused as future [ASSUMPTION: UTC, the project's time convention] | E01-REQ-14, E01-REQ-16 |
| A name typed in the title or description | Signed, public and kept after erasure. The API documentation warns about it | E01-REQ-20 |
| The operator changes the domain or key before E04 exists | Issuing stops. Older certificates stay `valid` only while the old address still resolves to the old domain | E01-REQ-06, E01-REQ-38 |
| The certificate id is unknown, or is not an id at all | An error, not a verification result | E01-REQ-45, E01-REQ-46 |
| The database is down | A service error, not a verification result, because the api cannot tell whether the certificate exists [ASSUMPTION] | E01-REQ-47 |
| Someone sends a credential file to the api | Refused. The package validates files, and the api never stores one (spine AD-2) | E01-REQ-48 |
| The package meets a newer credential version, or a file that is not a credential | An error, not a verification result | E01-REQ-52, E01-REQ-53 |
| A certificate was signed but storing it failed | The caller gets an error and no file, and may retry | E01-REQ-26 |

**Certificate states.** This epic fixes the names for E04 and E05: `queued` (on-chain, waiting for the relayer), `issued` and `revoked`. E01 uses only `issued`. [ASSUMPTION: the PRD's proposed names, kept as they are.]

## Instrumentation

| What | Proves | Where it is read | By whom |
| --- | --- | --- | --- |
| Load test of verify requests with an empty cache, p95 | OKR-4 at Good (E01-REQ-62) | Release check on the reference stack. The reference stack arrives with E09 | Maintainer, before each release |
| The same test on a development machine, with the live resolver | An early signal only, not the OKR reading | Result noted in the pull request of the verify story | Epic developer |
| Total time and domain lookup time per verify request | Whether a slow result is ours or the resolver's (E01-REQ-63) | The api's metrics endpoint | Operator and maintainer |

E01 has no cache, so every verify request here is a cold one.

## Seams

| Other side | Needs or offers | Owner | When unavailable |
| --- | --- | --- | --- |
| Unstoppable Domains resolution | Needs reverse lookup of the signing address, with the operator's own API key | Unstoppable Domains | Issue is refused, verify reports `indeterminate` |
| Postgres | Needs storage for certificates, recipients, keys, identities and audit events | The operator | Issue and verify return a service error |
| E02 Operator access | Offers the first admin key and the API key check | E01 | — |
| E03 Public verify page | Offers the verify response and its three results | E01 | — |
| E04 Revocation and past identities | Offers the certificate states, recorded time and issuer identity list | E01 | — |
| E05 On-chain issuance | Offers the signed document, its hash and the signer | E01 | — |
| E06 Templates, E07 Bulk CSV | Offer the issuing use case, the credential file and idempotency | E01 | — |
| E11 Recipient data erasure | Offers a recipient record that can be deleted alone | E01 | — |
| Developers who use the `verify` package | Offers a public package and the credential file format | E01 | Works offline |

**Breaking changes.** Before 1.0, any of these may change. From 1.0, the REST API changes in a breaking way only under a new path version, and the package keeps validating every published credential version (E01-REQ-61).

```mermaid
sequenceDiagram
  participant O as Operator
  participant A as api
  participant U as Unstoppable Domains
  participant P as Postgres
  O->>A: Issue request with API key
  A->>A: Check key, then fields
  A->>U: Which domain does this address have?
  U-->>A: example-academy.u
  A->>A: Commit to recipient data, sign document
  A->>P: Store certificate and recipient together
  P-->>A: Stored
  A-->>O: Certificate id and credential file
```

*Issuing one certificate. Nothing is signed before the key, the fields and the domain pass.*

## Product specifics

### Developers adopt it

- **Onboarding:** the package README shows one offline validation that runs from a sample credential file in the repository. The file uses a test key and invented recipient data.
- **Errors:** each error has a stable code, says what to fix, and never repeats recipient data or a secret.
- **Documentation:** the package README says in its first section that offline validation proves neither the issuer's domain nor the revocation status. It names the inputs that add both checks.
- **Samples:** one valid and one altered credential file, both also used in tests.

## Changes to the parent

**Applied on 2026-12-27, from the user's four decisions.**

| Document | Change | Also affects |
| --- | --- | --- |
| Spine AD-2 | The signed document gains an optional description. The field list now points here | E05, E06 |
| Spine AD-10 | The public allow-list gains the description | E03 |
| Spine AD-19 | A name typed in a description survives erasure, as in a title | E11 |
| Spine AD-21 | Issuing checks the domain live on every request, and stops while the lookup is down | E05, E07 |
| Spine deferred decisions | The credential field list is decided | — |
| Initiative PRD | The question on credential fields (OQ-6) is closed | — |
| Initiative | The decisions are recorded with their date | — |

**Proposed, waiting for the user's yes.**

- Spine AD-5: add "recipient data that does not match the commitment" to the definite failures (E01-REQ-36).
- Spine AD-10: add the verification result to the allow-list. The list does not name it today, so a strict contract test would reject it (E01-REQ-43).

**For Sofia.** The epic ticket still lists the credential fields as open. She closes it when she refines the epic.

## Chunky story slice map

Build in this order. The first story settles the two riskiest unknowns before anything depends on them.

| Story | Outcome | Delivers |
| --- | --- | --- |
| **S1 — Prove my domain** | An operator starts the api with their settings, and the api records their domain as proven or says why it is not. The story also sets up the monorepo and CI, and settles whether TypeScript 7 works with NestJS 12 and whether the Unstoppable Domains library has a reverse lookup, with the fallback recorded if either fails | E01-UJ-1 beat 1 |
| **S2 — Get my first admin key** | An operator creates one admin key, sees it once, and only that key opens protected calls | E01-UJ-1 beat 2 |
| **S3 — Issue a certificate** | An operator issues one certificate with a valid request and gets the credential file, and a bad request signs nothing | E01-UJ-1 beats 3 to 5 |
| **S4 — Repeat a request safely** | An operator who loses a response or a file gets the same certificate back, never a second one | E01-UJ-1 resolution |
| **S5 — Verify by id** | Anyone checks a certificate id and gets one of three results within the time budget | E01-UJ-2 |
| **S6 — Validate a file offline** | A developer validates a credential file with no network and sees what was not checked | E01-UJ-3 beats 1 to 3 |
| **S7 — Add online checks** | A developer adds the domain and revocation checks to the package | E01-UJ-3 beat 4 |

**100% REQ Coverage Matrix**

| Item | Story |
| --- | --- |
| E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-04, E01-REQ-05 | S1 |
| E01-REQ-07, E01-REQ-08, E01-REQ-09, E01-REQ-10, E01-REQ-11 | S2 |
| E01-REQ-06, E01-REQ-12, E01-REQ-13, E01-REQ-14, E01-REQ-15, E01-REQ-16, E01-REQ-17, E01-REQ-18, E01-REQ-19 | S3 |
| E01-REQ-20, E01-REQ-21, E01-REQ-22, E01-REQ-23, E01-REQ-24, E01-REQ-25, E01-REQ-26, E01-REQ-31, E01-REQ-32 | S3 |
| E01-REQ-27, E01-REQ-28, E01-REQ-29, E01-REQ-30 | S4 |
| E01-REQ-33, E01-REQ-34, E01-REQ-35, E01-REQ-36, E01-REQ-37, E01-REQ-38, E01-REQ-39, E01-REQ-40 | S5 |
| E01-REQ-41, E01-REQ-42, E01-REQ-43, E01-REQ-44, E01-REQ-45, E01-REQ-46, E01-REQ-47, E01-REQ-48 | S5 |
| E01-REQ-62 (OKR-4), E01-REQ-63 (OKR-4) | S5. The OKR reading itself waits for E09's reference stack |
| E01-REQ-49, E01-REQ-50, E01-REQ-51, E01-REQ-52, E01-REQ-53, E01-REQ-61 | S6 |
| E01-REQ-54, E01-REQ-55, E01-REQ-56, E01-REQ-57, E01-REQ-58, E01-REQ-59, E01-REQ-60 | S7 |
| INV-1 Key secrecy | S1, S3 |
| INV-2 Credential storage | S2 |
| INV-3 Authenticated issuance | S2, S3 |
| INV-5 Issuer proof | S5. E04 adds past identities |
| INV-6 Standalone | S1. A test shows that the api calls no host except the configured resolver and database |
| INV-7 Unknown is not valid | S5, S7 |
| INV-10 Minimum disclosure | S5 |

No requirement, OKR measurement or binding invariant is uncovered.

## Open questions

| ID | Question | Owner | Needed by | Blocks |
| --- | --- | --- | --- | --- |
| E01-OQ-1 **Public metadata** | Does the verify response show public metadata? The spine splits metadata into public and private, but its allow-list names neither. Until this is answered, the response leaves it out | The user | Before S5 | E01-REQ-43 |

**For other epics.**

| Epic | Detail |
| --- | --- |
| E02 | How an operator recovers when the only admin key is lost, because the first-key command refuses a second run |
| E02 | Limits on failed API key attempts, and which scopes may issue and fetch a credential file |
| E04 | How the `verify` package accepts a past issuer identity from its caller (spine AD-21) |
| E05 | Whether a certificate whose attestation fails for good needs a state of its own |
| E05 | Whether a past issue date is allowed on-chain, where the attestation time shows the real one |
| E06 | A hint in the issuing form that the title and description are public and survive erasure |
| E07 | What a running bulk batch does when the domain lookup goes down part way, and whether each row checks the domain or the batch checks it once |
| E11 | What a repeated idempotency key returns after the recipient is erased |
