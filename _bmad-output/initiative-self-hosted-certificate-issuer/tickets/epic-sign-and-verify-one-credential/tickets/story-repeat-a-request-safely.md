---
id: 4
type: story
title: "Repeat a request safely"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-27, E01-REQ-28, E01-REQ-29, E01-REQ-30]
okrs: []
invariants: []
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml]
after: [3]
refined: false
hitl: false
risk: medium
---

# Repeat a request safely

## Description

An operator whose connection drops can send the same request again without issuing a second certificate.

**Repeating a request:** the operator adds an idempotency key to the issue request. The same key with the same content returns the first certificate. The same key with different content is refused. Keys never expire, and they belong to the whole deployment, not to one API key. A repeat signs nothing, so it works even while the domain lookup is down.

**Getting the file again:** a caller with a valid API key can fetch the credential file of any certificate.

**Privacy:** the record that remembers the key holds no recipient data, and no hash of it.

## Requirements

- **E01-REQ-27 — File again:** WHEN a caller with a valid API key requests the credential file of a certificate, the api shall return the file.
- **E01-REQ-28 — Safe repeat:** WHEN an issue request repeats an earlier idempotency key with the same content, the api shall return the first certificate.
- **E01-REQ-29 — Key reuse:** IF an issue request repeats an idempotency key with different content, THEN the api shall reject the request.
- **E01-REQ-30 — Idempotency privacy:** The api shall keep recipient data, and any hash of it, out of the idempotency record.

## Invariants & Boundaries

- Must not change: two identical requests with no idempotency key issue two certificates.
- Not here: what a repeated key returns after the recipient is erased (epic-recipient-data-erasure).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-27 | Fetch the file of an issued certificate with the key | The same credential file as at issue | API test |
| E01-REQ-27 | Fetch the file with no key | Rejected, with no recipient data in the response | Negative test |
| E01-REQ-28 | Same key and content, sent again | The first certificate, and one certificate stored | API test |
| E01-REQ-28 | Same key and content, sent twice at the same moment | Both get the same certificate, and one is stored | Concurrency test |
| E01-REQ-28 | No issue date, repeated on a later UTC day | The first certificate with its first date | Test with a fixed clock |
| E01-REQ-29 | Same key, with the title changed, then the recipient name changed | Rejected, and one certificate stored | Negative test, one per case |
| E01-REQ-30 | Read the idempotency record | No recipient data and no hash of it, keyed or not | Integration test |
| E01-REQ-28, AD-26 | A repeat while every chain is silent, then after the issuer settings change | The first certificate, with no lookup and no signature | API test, one per case |
| E01-REQ-28, AD-26 | A repeat sent with another valid API key | The first certificate, and one certificate stored | Integration test with a second seeded key |
| E01-REQ-29, AD-26 | No issue date first, then the same key with an explicit date | `IDEMPOTENCY_KEY_REUSED`, and one certificate stored | Negative test |
| Contract | Every response of the repeat and the file call | It matches `contract.yaml`, and a repeat answers `200`, not `201` | Contract test |

Verify: Send one issue request twice with the same idempotency key and get the same certificate id. Fetch its credential file again with the key.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-3, AD-12, AD-13
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, AD-26, Error catalogue, Data schema and migrations, Issue flow
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`

## Notes

- Decision: 2026-12-27 — A repeat returns the first certificate even while the domain lookup is down (user), and after a settings change (user, technical design AD-26), because nothing new is signed.
