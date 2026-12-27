---
type: epic
title: "Sign and verify one credential"
parent: initiative-self-hosted-certificate-issuer
covers: [CAP-1, CAP-3, CAP-9, CAP-10]
okrs: [OKR-4]
invariants: [INV-1, INV-2, INV-3, INV-5, INV-6, INV-7, INV-10]
sources: [_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md]
companions: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: true
risk: high
---

# Sign and verify one credential

## Description

The first and riskiest path: sign a credential, verify it, and prove the issuer's domain through reverse resolution. It covers off-chain issuance, the REST part of verification, the standalone `verify` package and the bootstrap admin key. It also scaffolds the monorepo that every later epic builds on. This is E01 in the PRD's epic map.

## Outcome

An operator with a domain and a wallet issues one off-chain certificate through the REST API and verifies it as signed by their domain, and a developer validates the credential file offline.

## OKRs

| ID | Measure | Baseline | Passable | Good | Excellent | How Measured | Owning Stories |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-4 | p95 verify response time with no cached proof facts | Not measured | 5 s | 3 s | 2 s | Same load test | S5 |

## Invariants

- **INV-1 — Key secrecy:** The system shall never write the signing private key to logs, API responses or the database.
- **INV-2 — Credential storage:** The system shall store only a one-way hash of each API key.
- **INV-3 — Authenticated issuance:** IF an issue request lacks valid operator credentials, THEN the system shall reject it before any signing or transaction.
- **INV-5 — Issuer proof:** IF a certificate's signing address and domain are neither the active issuer identity, proven by live reverse resolution, nor a past identity still trusted when the certificate was recorded, THEN verification shall report the certificate as invalid.
- **INV-6 — Standalone:** The self-hosted system shall make no call to any service operated by the project maintainers.
- **INV-7 — Unknown is not valid:** IF the domain resolver or the chain RPC is unreachable, THEN verification shall report indeterminate, never valid.
- **INV-10 — Minimum disclosure:** The public verify response shall never contain a recipient identifier or private metadata.

## Requirements

**Start and issuer identity**

- **E01-REQ-01 — Settings check:** WHEN the api starts, the api shall validate its configuration before it accepts a request.
- **E01-REQ-02 — Bad settings:** IF the configuration is invalid, THEN the api shall stop with an error that names each invalid setting.
- **E01-REQ-03 — Secrets in errors:** The api shall never show the value of a secret setting in an error.
- **E01-REQ-04 — Unproven start:** IF the configured domain is not proven at start, THEN the api shall start with issuing refused.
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
- **E01-REQ-13 — Field limits:** IF a field exceeds its limit in [Credential version 1](prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md#credential-version-1), THEN the api shall reject the request with an error that lists each such field.
- **E01-REQ-14 — Default date:** WHEN an issue request has no issue date, the api shall use the current UTC date.
- **E01-REQ-15 — Past date:** WHEN an issue request has a past issue date, the api shall put that date in the signed document.
- **E01-REQ-16 — Future date:** IF the issue date is later than the current UTC date, THEN the api shall reject the request.
- **E01-REQ-17 — Live domain check:** WHEN an issue request passes validation, the api shall check the issuer domain by live reverse resolution before it signs.
- **E01-REQ-18 — Domain not proven:** IF reverse resolution returns another domain or no domain, THEN the api shall refuse the issue request with an error that says the domain is not proven.
- **E01-REQ-19 — Lookup down at issue:** IF the domain resolver gives no usable answer within 5 seconds, THEN the api shall refuse the issue request with an error that says to retry.
- **E01-REQ-20 — Signature:** WHEN the domain check passes, the api shall sign the signed document of [Credential version 1](prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md#credential-version-1) with the operator's signing key.
- **E01-REQ-21 — No personal fields signed:** The api shall never copy the recipient name, identifier, metadata or salt into the signed document.
- **E01-REQ-22 — New salt:** The api shall generate a new random salt for each certificate.
- **E01-REQ-23 — Certificate record:** WHEN the api has signed the document, the api shall store the certificate in state `issued` with its signed document, domain, signing address and recorded time.
- **E01-REQ-24 — Recipient record:** The api shall store the recipient name, identifier, lookup hash, salt and metadata only in the recipient record.
- **E01-REQ-25 — Issue response:** WHEN the api has stored the certificate, the api shall return the certificate id and the credential file.
- **E01-REQ-26 — Storage failure:** IF the api cannot store the certificate, THEN the api shall return an error without a certificate id or credential file.
- **E01-REQ-27 — File again:** WHEN a caller with a valid API key requests the credential file of a certificate, the api shall return the file.
- **E01-REQ-28 — Safe repeat:** WHEN an issue request repeats an earlier idempotency key with the same content, the api shall return the first certificate.
- **E01-REQ-29 — Key reuse:** IF an issue request repeats an idempotency key with different content, THEN the api shall reject the request.
- **E01-REQ-30 — Idempotency privacy:** The api shall keep recipient data, and any hash of it, out of the idempotency record.
- **E01-REQ-31 — Issue audit:** WHEN the api issues a certificate, the api shall append an audit event that holds ids and no recipient data.
- **E01-REQ-32 — Clean logs:** The api shall never write recipient data, a salt, an API key or the signing key to a log.

**Verify by certificate id**

- **E01-REQ-33 — Open access:** The api shall accept a verify request without an API key.
- **E01-REQ-34 — Valid:** WHEN the signature, recipient data and issuer checks all pass, the api shall report `valid`.
- **E01-REQ-35 — Bad signature:** IF the signature does not match the stored signed document and signing address, THEN the api shall report `invalid`.
- **E01-REQ-36 — Altered recipient:** IF the stored recipient data does not reproduce the recipient commitment, THEN the api shall report `invalid`.
- **E01-REQ-37 — Unknown issuer:** IF the certificate's domain and signing address are not the active issuer identity, THEN the api shall report `invalid`.
- **E01-REQ-38 — Domain mismatch:** IF live reverse resolution of the signing address returns another domain or no domain, THEN the api shall report `invalid`.
- **E01-REQ-39 — Lookup down at verify:** IF the domain resolver gives no usable answer within 5 seconds and no other check fails, THEN the api shall report `indeterminate`.
- **E01-REQ-40 — Failure wins:** IF a check fails while the domain resolver is unreachable, THEN the api shall report `invalid`.
- **E01-REQ-41 — Notice:** IF the result is `invalid` or `indeterminate`, THEN the api shall return a fixed notice that names the check that failed or did not run.
- **E01-REQ-42 — No stale copies:** The api shall tell clients and proxies to revalidate every verify response.
- **E01-REQ-43 — Allowed fields:** The api shall return only the fields in the public allow-list of spine AD-10 in a verify response.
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

## Story Coverage Matrix

| Story | Chunky Vertical Slice | Requirements Covered | Binding Invariants | OKRs Moved |
| --- | --- | --- | --- | --- |
| **S1** | [Prove my domain](tickets/story-prove-my-domain.md) | E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-04, E01-REQ-05 | INV-1, INV-6 | — |
| **S2** | [Get my first admin key](tickets/story-get-my-first-admin-key.md) | E01-REQ-07, E01-REQ-08, E01-REQ-09, E01-REQ-10, E01-REQ-11 | INV-2, INV-3 | — |
| **S3** | [Issue a certificate](tickets/story-issue-a-certificate.md) | E01-REQ-06, E01-REQ-12, E01-REQ-13, E01-REQ-14, E01-REQ-15, E01-REQ-16, E01-REQ-17, E01-REQ-18, E01-REQ-19, E01-REQ-20, E01-REQ-21, E01-REQ-22, E01-REQ-23, E01-REQ-24, E01-REQ-25, E01-REQ-26, E01-REQ-31, E01-REQ-32 | INV-1, INV-3 | — |
| **S4** | [Repeat a request safely](tickets/story-repeat-a-request-safely.md) | E01-REQ-27, E01-REQ-28, E01-REQ-29, E01-REQ-30 | — | — |
| **S5** | [Verify by id](tickets/story-verify-by-id.md) | E01-REQ-33, E01-REQ-34, E01-REQ-35, E01-REQ-36, E01-REQ-37, E01-REQ-38, E01-REQ-39, E01-REQ-40, E01-REQ-41, E01-REQ-42, E01-REQ-43, E01-REQ-44, E01-REQ-45, E01-REQ-46, E01-REQ-47, E01-REQ-48, E01-REQ-62, E01-REQ-63 | INV-5, INV-7, INV-10 | OKR-4 |
| **S6** | [Validate a file offline](tickets/story-validate-a-file-offline.md) | E01-REQ-49, E01-REQ-50, E01-REQ-51, E01-REQ-52, E01-REQ-53, E01-REQ-61 | — | — |
| **S7** | [Add online checks](tickets/story-add-online-checks.md) | E01-REQ-54, E01-REQ-55, E01-REQ-56, E01-REQ-57, E01-REQ-58, E01-REQ-59, E01-REQ-60 | INV-7 | — |

## Done when

- An operator issues one off-chain certificate over REST with the bootstrap admin key, and the verify call returns `valid` with the operator's domain. A request with no valid key is rejected before any signing (CAP-1, CAP-3, CAP-10, INV-3, INV-5).
- An altered certificate returns `invalid`, and an unreachable resolver returns `indeterminate`. The response holds no recipient identifier (INV-5, INV-7, INV-10).
- The signing key never appears in logs, responses or the database, and the admin key is stored only as a hash (INV-1, INV-2).
- The standalone package validates the credential file with no Nest app, no database and no network, and reports `revocationChecked: false` and `issuerChecked: false` (CAP-9).
- The signed document on the certificate row holds a salted commitment and no personal data, and the row stores the domain and signing address it was issued with.
- The api proves a real domain by reading the Unstoppable Domains contracts, with no API key, and the scaffold passes its checks on both Node lines (CAP-1, INV-5).
- A repeated issue request with the same idempotency key returns the first certificate and never issues a second one (CAP-1).
- Verify records its total time and domain lookup time, and the early p95 reading is noted. The OKR-4 reading at Good (3 s) is taken on the reference stack from epic-self-host-stack-and-guide (CAP-3, OKR-4).

## Boundaries

- Non-goal: Google sign-in, and creating, viewing or revoking keys beyond the first admin key; owner: epic-operator-access.
- Non-goal: the public verify page, the proof-facts cache and rate-limit numbers; owner: epic-public-verify-page.
- Non-goal: revocation and changes to the issuer identity list; owner: epic-revocation-and-past-issuer-identities. This epic only records the active identity.
- Touch point: Unstoppable Domains registries on Ethereum, Polygon and Base — reverse lookup behind the `IdentityResolver` port, through the operator's own chain endpoints; owner: this epic.

## References

- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Requirements, Rules, Chunky story slice map
- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md`, sections Capabilities and Done when
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md`, section Epic map (E01)
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, AD-22 to AD-28, credential format, tables and flows
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`, the REST API
- arch-spine — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-1, AD-2, AD-3, AD-5, AD-8, AD-9, AD-10, AD-12, AD-13, AD-16, AD-17, AD-18, AD-21

## Notes

- Decision: 2026-12-25 — The operator signs a document that holds no personal data, only a salted fingerprint of it. The certificate record keeps that document and its signature from the first issuance, so the proof survives erasure (spine AD-2 and AD-3).
- Decision: 2026-12-25 — Each certificate stores the domain and signing address it was issued with, and the issuer identity list starts with the active one (spine AD-21).
- Decision: 2026-12-27 — This epic fixes the certificate state names `queued`, `issued` and `revoked`, and E04 and E05 reuse them. E01 uses only `issued` (user, Epic PRD).
- Decision: 2026-12-27 — The credential's fields, limits and version rules are settled in the Epic PRD, section Credential version 1 (closes PRD OQ-6, user). Their types and encoding are in the technical design (AD-22 and AD-23).
- Decision: 2026-12-27 — The seven stories, their order and their coverage come unchanged from the Epic PRD's story map.
- Decision: 2026-12-27 — The stories run one after another. Repeat a request safely comes before Verify by id because both change the api's error catalogue, migrations and published API description. Verify by id comes before Validate a file offline because both use the same signature and commitment checks in `packages/credential`.
- Decision: 2026-12-27 — The domain lookup reads the Unstoppable Domains contracts on three chains, with no API key (technical design, AD-24). This closes the conflict with the API key that the Epic PRD and spine once expected.
- Decision: 2026-12-27 — The user approved five stories before the technical design. All seven are updated to match it, so all seven wait for approval again.
