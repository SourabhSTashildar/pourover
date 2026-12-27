---
id: 2
type: story
title: "Get my first admin key"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-07, E01-REQ-08, E01-REQ-09, E01-REQ-10, E01-REQ-11]
okrs: []
invariants: [INV-2, INV-3]
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml]
after: [1]
refined: false
hitl: false
risk: high
---

# Get my first admin key

## Description

An operator runs one command on the server and gets the key that opens the api's protected calls.

**The command**

- The first run creates an admin key and shows it once.
- A second run is refused, so nobody with later access to the command can quietly add another admin.
- The audit trail records that a key was made, never the key itself.

**The api**

- An issue request without a valid key is turned away before the api looks up the domain or signs anything.
- The database holds only a one-way hash of the key.

## Requirements

- **E01-REQ-07 — First key:** WHEN the operator runs the first-key command and no admin key exists, the command shall create one API key with the `admin` scope.
- **E01-REQ-08 — Shown once:** The first-key command shall show the full key only at creation.
- **E01-REQ-09 — Second run:** IF an admin key already exists, THEN the first-key command shall refuse to create a key.
- **E01-REQ-10 — Key audit:** WHEN the first-key command creates a key, the command shall append an audit event that holds the key's id and not the key.
- **E01-REQ-11 — No valid key:** IF an issue request has no valid API key, THEN the api shall reject the request before it checks the domain or signs.

## Invariants & Boundaries

- Binding invariants: `INV-2` (Credential storage), `INV-3` (Authenticated issuance)
- Handoff: the next story, Issue a certificate, puts issuing behind this key check.
- Not here: more keys, key revocation, the scope matrix, limits on failed attempts, and recovery of a lost key (epic-operator-access).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-07 | No admin key exists, run the command | One key with the `admin` scope exists | Integration test on Postgres |
| E01-REQ-08 | Search the output, logs and database after creation | The full key appears only in the command's own output | Integration test |
| E01-REQ-09 | Run the command again | An error, and still one key | Negative test |
| E01-REQ-10 | Read the audit trail | One event with the key's id and not the key | Integration test |
| E01-REQ-11, INV-3 | Issue request with no key, a malformed key and an unknown key | The same `UNAUTHENTICATED` answer for all three, with no lookup and no signature | Negative test with recording fakes, one per case |
| E01-REQ-11 | Issue request with the created key | It passes the key check | API test |
| INV-2, AD-9 | Read the created key and its stored row | The key is `pvr_` and 32 random bytes in base64url. The row holds only its SHA-256 hash and first 12 characters | Integration test |
| Design, Settings | Run the command with only `DATABASE_URL` set | It works, and needs no signing key | Integration test |

Verify: Run the first-key command twice: the first run shows a key once and the second is refused. A protected call works only with that key.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-9, AD-12, AD-13
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, Ports, Error catalogue, Data schema and migrations, First admin key
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`

## Notes

- Extra check (high risk): run the command twice at the same moment, and confirm that only one key exists.
- Decision: 2026-12-27 — The issue path exists in this story so that the key check can be proven. With a valid key it answers with a not-implemented error until Issue a certificate fills it in (user).
- Assumption: That error is a temporary stand-in. It stays out of the error catalogue and `contract.yaml`, and Issue a certificate removes it.
