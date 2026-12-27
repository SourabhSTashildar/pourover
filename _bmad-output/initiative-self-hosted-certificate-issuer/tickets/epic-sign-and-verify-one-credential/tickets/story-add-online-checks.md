---
id: 7
type: story
title: "Add online checks"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-54, E01-REQ-55, E01-REQ-56, E01-REQ-57, E01-REQ-58, E01-REQ-59, E01-REQ-60]
okrs: []
invariants: [INV-7]
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml]
after: [5, 6]
refined: false
hitl: false
risk: medium
---

# Add online checks

## Description

A developer with network access can ask the package to check what offline validation cannot.

**Two optional checks**

- **Domain:** the developer supplies a domain resolver, or uses the package's own with three chain endpoints, and the package checks that the signing address belongs to the domain in the file.
- **Operator:** the developer supplies the operator's verify address. The package checks that the operator really issued this exact file, and reports whether it was revoked. If the operator's own answer is `invalid`, so is the package's.

**When a check gives no answer,** the result is `indeterminate`, unless another check already failed.

**Safety:** the package never takes an address to contact from the file itself, because a forger could write their own address there.

## Requirements

- **E01-REQ-54 — Issuer check:** WHERE the caller supplies a domain resolver, the package shall check that the signing address resolves to the domain in the signed document.
- **E01-REQ-55 — Issuer mismatch:** IF the supplied resolver returns another domain or no domain, THEN the package shall report `invalid`.
- **E01-REQ-56 — Online check:** WHERE the caller supplies the operator's verify address, the package shall compare the file's document hash with the hash in the verify response.
- **E01-REQ-57 — Borrowed id:** IF the document hashes differ or the operator has no such certificate, THEN the package shall report `invalid`.
- **E01-REQ-58 — Revocation status:** WHERE the caller supplies the operator's verify address, the package shall report the revocation status from the verify response.
- **E01-REQ-59 — Requested check down:** IF a check that the caller requested gives no answer and no other check fails, THEN the package shall report `indeterminate`.
- **E01-REQ-60 — No address from the file:** The package shall never take a resolver or verify address from the credential file.

## Invariants & Boundaries

- Binding invariants: `INV-7` (Unknown is not valid)
- Must not change: with neither input, the package makes no network call and reports both checks as not run.
- Not here: revoking a certificate, and accepting a past issuer identity (epic-revocation-and-past-issuer-identities).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-54 | The package's own resolver, with one chain that returns the domain and another silent | `valid`, with the issuer check reported as run | Package test with stub endpoints |
| E01-REQ-55 | All three chains answer with another domain, then with no domain | `invalid` | Negative test, one per case |
| E01-REQ-56, E01-REQ-58 | A file from a running api, and its verify address | `valid`, with the revocation check reported as run and not revoked | End-to-end test against the api |
| E01-REQ-57 | A file that borrows a genuine id, then a `404` with the code `CERTIFICATE_NOT_FOUND` | `invalid` | Negative test, one per case |
| E01-REQ-58 | A test verify response for the same document with status `revoked` | `revoked: true`, and the result is `invalid` | Package test |
| E01-REQ-59, INV-7 | No chain matches and one is silent, then a caller's resolver throws | `indeterminate`, never `valid` | Negative test, one per case |
| E01-REQ-59, INV-7 | The verify address times out, redirects, fails, or answers a plain `404` | `indeterminate`, never `valid`, with the revocation check reported as not run | Negative test, one per case |
| E01-REQ-59 | The verify address gives no answer and the signature is altered | `invalid` | Negative test |
| E01-REQ-60 | A file with extra resolver and verify addresses in it | No call goes to either address | Negative test with network calls recorded |
| Design, Operator's answer | The same document hash, with the operator's result `invalid`, then `indeterminate` | `invalid`, then the operator check passes | Package test, one per case |
| AD-2 | A file whose certificate id holds a path instead of a UUIDv7 | A format error, and no call is made | Negative test with network calls recorded |

Verify: Validate a file issued by a running api with a resolver and its verify address, and read valid with both checks reported as run. Stop the api and read indeterminate.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-2, AD-5, AD-10, AD-21
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, AD-24, `packages/credential`, Operator's answer
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`
