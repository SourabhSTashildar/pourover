---
id: 3
type: story
title: "Issue a certificate"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-06, E01-REQ-12, E01-REQ-13, E01-REQ-14, E01-REQ-15, E01-REQ-16, E01-REQ-17, E01-REQ-18, E01-REQ-19, E01-REQ-20, E01-REQ-21, E01-REQ-22, E01-REQ-23, E01-REQ-24, E01-REQ-25, E01-REQ-26, E01-REQ-31, E01-REQ-32]
okrs: []
invariants: [INV-1, INV-3]
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml]
after: [1, 2]
refined: false
hitl: false
risk: high
---

# Issue a certificate

## Description

An operator sends a title and a recipient, and gets back a certificate id and a credential file signed by their own domain.

**Before signing,** the api checks the fields, then checks live that the domain still belongs to the wallet. If either fails, or the lookup is down, it signs nothing and says why.

**What is signed** holds no personal data, only a salted fingerprint of it. The recipient's name, identifier, metadata and salt are kept in a separate record that can later be erased.

**What is stored:** the certificate and the recipient are saved together. If saving fails, the operator gets an error and no file.

**What stays private:** the audit trail and the logs never hold recipient data, a salt or a key.

## Requirements

- **E01-REQ-06 — Changed settings:** IF the configured domain and signing address differ from the active issuer identity, THEN the api shall refuse every issue request without changing the recorded identity.
- **E01-REQ-12 — Missing fields:** IF an issue request lacks the title, recipient name or recipient identifier, THEN the api shall reject the request with an error that lists each missing field.
- **E01-REQ-13 — Field limits:** IF a field exceeds its limit in [Credential version 1](../prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md#credential-version-1), THEN the api shall reject the request with an error that lists each such field.
- **E01-REQ-14 — Default date:** WHEN an issue request has no issue date, the api shall use the current UTC date.
- **E01-REQ-15 — Past date:** WHEN an issue request has a past issue date, the api shall put that date in the signed document.
- **E01-REQ-16 — Future date:** IF the issue date is later than the current UTC date, THEN the api shall reject the request.
- **E01-REQ-17 — Live domain check:** WHEN an issue request passes validation, the api shall check the issuer domain by live reverse resolution before it signs.
- **E01-REQ-18 — Domain not proven:** IF reverse resolution returns another domain or no domain, THEN the api shall refuse the issue request with an error that says the domain is not proven.
- **E01-REQ-19 — Lookup down at issue:** IF the domain resolver gives no usable answer within 5 seconds, THEN the api shall refuse the issue request with an error that says to retry.
- **E01-REQ-20 — Signature:** WHEN the domain check passes, the api shall sign the signed document of [Credential version 1](../prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md#credential-version-1) with the operator's signing key.
- **E01-REQ-21 — No personal fields signed:** The api shall never copy the recipient name, identifier, metadata or salt into the signed document.
- **E01-REQ-22 — New salt:** The api shall generate a new random salt for each certificate.
- **E01-REQ-23 — Certificate record:** WHEN the api has signed the document, the api shall store the certificate in state `issued` with its signed document, domain, signing address and recorded time.
- **E01-REQ-24 — Recipient record:** The api shall store the recipient name, identifier, lookup hash, salt and metadata only in the recipient record.
- **E01-REQ-25 — Issue response:** WHEN the api has stored the certificate, the api shall return the certificate id and the credential file.
- **E01-REQ-26 — Storage failure:** IF the api cannot store the certificate, THEN the api shall return an error without a certificate id or credential file.
- **E01-REQ-31 — Issue audit:** WHEN the api issues a certificate, the api shall append an audit event that holds ids and no recipient data.
- **E01-REQ-32 — Clean logs:** The api shall never write recipient data, a salt, an API key or the signing key to a log.

## Invariants & Boundaries

- Binding invariants: `INV-1` (Key secrecy), `INV-3` (Authenticated issuance)
- Must not change: the key check from Get my first admin key still runs first.
- Remove: the temporary not-implemented answer from Get my first admin key.
- Must not change: a domain that is first proven by an issue request, not at start, is recorded as the active identity in the same way (E01-REQ-05).
- Handoff: Verify by id and Validate a file offline read the credential format this story puts in `packages/credential`.
- Not here: repeating a request, fetching the file again (Repeat a request safely), badge images and templates (epic-templates-and-single-issuance).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-06 | An active identity exists, then the configured domain or key changes | Every request that would sign is refused with `ISSUER_CHANGED`, and the recorded identity is unchanged | Integration test |
| E01-REQ-12 | Title, recipient name and identifier missing, then holding only spaces | One error that lists all three | Negative test, one per case |
| E01-REQ-13, AD-23 | Each limited field at its limit, then one over, with emoji in the text | Accepted at the limit, and every field over it is listed. Text counts code points, and metadata counts canonical UTF-8 bytes | Boundary test |
| E01-REQ-14, E01-REQ-16 | Clock at 21:30 UTC, already the next day in India: no date, then the Indian date | The UTC date is used, and the Indian date is refused as future | Test with a fixed clock |
| E01-REQ-15 | A past issue date | That date is in the signed document | API test |
| E01-REQ-17 | A valid request, with the domain in another letter case, while one chain matches and another is silent | One lookup before the signer, and the certificate is issued | Test with recording fakes |
| E01-REQ-18 | All three chains answer with another domain, then with no domain | `ISSUER_NOT_PROVEN`, with nothing signed or stored | Negative test, one per case |
| E01-REQ-19 | No chain matches, and one is silent for 5 seconds, refuses for too many requests, or fails | `RESOLVER_UNAVAILABLE` with `Retry-After`, and nothing signed or stored | Negative test, one per case |
| E01-REQ-20, E01-REQ-25 | A valid request | A certificate id and a credential file whose signature recovers the operator's address | API test |
| E01-REQ-21 | Known name, identifier, metadata and salt | None of them is in the signed document | Unit test |
| E01-REQ-22 | Two identical requests | Two certificates with different salts and commitments | Integration test |
| E01-REQ-23 | Read the certificate row | State `issued`, with the signed document, domain, signing address and recorded time | Integration test |
| E01-REQ-24 | Search every table for the recipient's data | Found only in the recipient record. The lookup hash uses the trimmed, lower-case identifier | Integration test |
| E01-REQ-26 | The database fails after signing | An error with no id and no file, and neither record is stored | Fault-injection test |
| E01-REQ-31 | Read the audit trail after issuing | One event with ids and no recipient data | Integration test |
| E01-REQ-32, INV-1 | Successful, refused and failed requests with known values | No recipient data, salt, API key or signing key in any log line | Log search |
| INV-3 | A complete, valid request with no key | Rejected, with no resolver call and no signature | API test |
| AD-22 | The golden vector's input | The commitment, document hash and signature in the technical design, exactly | Permanent unit test |
| AD-23 | A name with outer spaces, and metadata with its keys in another order | The name is stored and hashed as sent, and the metadata as canonical JSON | Integration test |
| AD-23 | Text with U+0000 or an unpaired surrogate | Rejected, with the field listed | Negative test |
| Contract | Every response of the issue call | It matches `contract.yaml` | Contract test |

Verify: Send a valid issue request and get a certificate id and credential file signed by the test domain. Send one with a future date and get an error with nothing stored.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-2, AD-3, AD-5, AD-8, AD-12, AD-13, AD-21
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, AD-22, AD-23, AD-24, Credential format, Error catalogue, Data schema and migrations, Issue flow
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`

## Notes

- Extra check (high risk): recover the signer of one issued file with a separate EIP-712 tool, so a mistake shared by our signing and checking code cannot hide.
- Decision: 2026-12-27 — The technical design settles the credential format (AD-22, AD-23) and the tables. Both open questions are closed.
