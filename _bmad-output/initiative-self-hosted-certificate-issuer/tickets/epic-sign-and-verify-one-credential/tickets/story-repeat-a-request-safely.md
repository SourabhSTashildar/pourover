---
id: 4
type: story
title: "Repeat a request safely"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-27, E01-REQ-28, E01-REQ-29, E01-REQ-30]
okrs: []
invariants: []
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: [3]
refined: true
hitl: false
risk: medium
---

# Repeat a request safely

## Description

An operator whose connection drops can send the same request again without issuing a second certificate.

**Repeating a request:** the operator adds an idempotency key to the issue request. The same key with the same content returns the first certificate. The same key with different content is refused. Keys never expire.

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

Verify: Send one issue request twice with the same idempotency key and get the same certificate id. Fetch its credential file again with the key.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-3, AD-12, AD-13

## Notes

- Decision: 2026-12-27 — (user) A repeat returns the first certificate even while the domain lookup is down, because nothing new is signed.
