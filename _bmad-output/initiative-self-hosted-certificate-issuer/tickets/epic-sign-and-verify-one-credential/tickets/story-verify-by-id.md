---
id: 5
type: story
title: "Verify by id"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-33, E01-REQ-34, E01-REQ-35, E01-REQ-36, E01-REQ-37, E01-REQ-38, E01-REQ-39, E01-REQ-40, E01-REQ-41, E01-REQ-42, E01-REQ-43, E01-REQ-44, E01-REQ-45, E01-REQ-46, E01-REQ-47, E01-REQ-48, E01-REQ-62, E01-REQ-63]
okrs: [OKR-4]
invariants: [INV-5, INV-7, INV-10]
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml]
after: [3, 4]
refined: false
hitl: false
risk: high
---

# Verify by id

## Description

Anyone with a certificate id can ask who issued it and whether it is genuine, with no account.

**The three results**

- `valid`: the signature, the recipient data and the issuer's domain all check out.
- `invalid`: at least one of them definitely fails.
- `indeterminate`: nothing failed, but no chain confirmed the domain and at least one gave no answer.

**What the answer shows:** only the public fields, with the issue date and the recorded time side by side, so a backdated certificate is visible. It never shows the recipient's identifier or private metadata.

**What is not a result:** an unknown id, a malformed id or a database outage returns an error.

**Speed:** nothing is cached yet, so every check does the full work. The api records how long each one takes.

## Requirements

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
- **E01-REQ-62 (OKR-4) — Cold verify time:** WHILE no proof facts are cached, the api shall answer 95% of verify requests within 3 seconds on the reference stack.
- **E01-REQ-63 (OKR-4) — Time record:** WHEN the api answers a verify request, the api shall record the total time and the domain lookup time as separate metrics.

## Invariants & Boundaries

- Binding invariants: `INV-5` (Issuer proof), `INV-7` (Unknown is not valid), `INV-10` (Minimum disclosure)
- Handoff: the signature and commitment checks live in `packages/credential`, where Validate a file offline reuses them.
- Not here: the verify page, the proof-facts cache and rate-limit numbers (epic-public-verify-page), and revoked certificates and past identities (epic-revocation-and-past-issuer-identities).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-33, E01-REQ-34 | An issued certificate, with no API key | `valid`, with the issuer's domain | API test |
| E01-REQ-35 | The stored signature is altered, then the stored document, then a genuine document is copied to another certificate | `invalid` | Negative test, one per case |
| E01-REQ-36 | The stored recipient name is altered, then the recipient record is missing | `invalid` | Negative test, one per case |
| E01-REQ-37, INV-5 | The certificate's domain and address are not the active identity | `invalid` | Negative test |
| E01-REQ-38, INV-5 | All three chains answer with another domain, then with no domain | `invalid` | Negative test, one per case |
| E01-REQ-34, AD-24 | One chain returns the domain in another letter case, while the other two are silent | `valid` | API test |
| E01-REQ-39, INV-7 | No chain matches, and one is silent for 5 seconds, refuses for too many requests, or fails | `indeterminate`, never `valid` | Negative test, one per case |
| E01-REQ-40, AD-25 | Altered signature while every chain is silent | `invalid`, with no lookup made | Negative test with a recording fake |
| E01-REQ-41 | Each `invalid` and `indeterminate` case above | A fixed notice that names the check that failed or did not run | Checked in the same tests |
| E01-REQ-42 | Read the headers, then ask again with the `ETag` | `Cache-Control: no-cache`, then `304` after every check has run again | API test |
| E01-REQ-43, INV-10 | A certificate with an identifier and private metadata | Only the fields of the verify response in `contract.yaml` | Contract test that fails on any other field |
| E01-REQ-44 | A certificate with a past issue date | The issue date and the recorded time are separate fields | API test |
| E01-REQ-45 | A well-formed id that does not exist | A not-found error with no result | Negative test |
| E01-REQ-46 | An id that is not a UUIDv7 | A request error with no result | Negative test |
| E01-REQ-47 | Postgres is stopped | A service error with no result | Fault-injection test |
| E01-REQ-48 | A credential file posted to the verify path | `METHOD_NOT_ALLOWED`, and nothing is stored | Negative test |
| E01-REQ-62 (OKR-4) | Load test with no cache, on a development machine with live chain endpoints and below their limits | The p95 is noted in the pull request. It is an early signal, not the OKR reading | Load test |
| E01-REQ-63 (OKR-4), AD-27 | Several verify requests | Total time and lookup time are separate metrics on `METRICS_PORT`, with no id, domain or address in a label. The public port does not serve them | API test |

Verify: With no key, verify an issued certificate and read valid with the issuer's domain. Change its stored name and read invalid. Cut off the three chain endpoints and read indeterminate for an unaltered one.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-2, AD-4, AD-5, AD-10, AD-13, AD-21
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, AD-24, AD-25, AD-27, Error catalogue, Verify and Domain lookup flows
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`

## Notes

- Extra check (high risk): search a full verify response for the test recipient's identifier and private metadata as plain text, besides the contract test.
- Decision: 2026-12-27 — The OKR-4 reading at Good (3 s) waits for the reference stack from epic-self-host-stack-and-guide. This story delivers the measurement and an early signal (Epic PRD, Instrumentation).
