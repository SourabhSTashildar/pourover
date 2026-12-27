---
id: 6
type: story
title: "Validate a file offline"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-49, E01-REQ-50, E01-REQ-51, E01-REQ-52, E01-REQ-53, E01-REQ-61]
okrs: []
invariants: []
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml]
after: [3, 5]
refined: false
hitl: false
risk: medium
---

# Validate a file offline

## Description

A developer who receives a credential file can check it in their own code, with no network, no database and no part of our api.

**What the package checks:** the signature, and that the recipient's details match what was signed.

**What it admits it did not check:** whether the issuer's domain is genuine and whether the certificate was revoked. It reports both as not checked, because a leaked key can sign a file that passes offline.

**What it refuses to judge:** a newer credential version, or a file that is not a credential, returns an error and not a result. So does an extra field among the signed or recipient details, because the signature would not cover it.

**What helps a developer start:** a README with one working example, and two sample files, one valid and one altered. They use a test key and invented recipient data.

## Requirements

- **E01-REQ-49 — Offline validation:** WHEN a caller supplies a credential file, the package shall validate the signature and the recipient commitment without a network call.
- **E01-REQ-50 — Altered file:** IF the signature or the recipient commitment does not match, THEN the package shall report `invalid`.
- **E01-REQ-51 — Honest flags:** WHEN a check did not run, the package shall report it as `revocationChecked: false` or `issuerChecked: false`.
- **E01-REQ-52 — Unknown version:** IF the package does not support the file's credential version, THEN the package shall return an unsupported-version error without a verification result.
- **E01-REQ-53 — Unreadable file:** IF the file is not a credential file, THEN the package shall return a format error without a verification result.
- **E01-REQ-61 — Old versions:** The package shall validate every credential version published since 1.0.

## Invariants & Boundaries

- Must not change: the results of the api's own verify call, which shares these checks.
- Not here: publishing the package. Nothing is released before 1.0 (epic-open-source-readiness-and-hardening).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-49 | The valid sample, with network access blocked | `valid`, with no network call attempted | Package test |
| E01-REQ-49 | Install the package alone in an empty project | It runs with no Nest app and no database | Package test in CI |
| E01-REQ-50 | The altered sample, then a file with only the recipient name changed | `invalid` | Negative test, one per case |
| E01-REQ-51 | Any offline validation | `revocationChecked: false` and `issuerChecked: false` | Package test |
| E01-REQ-52 | A file with credential version 2 and fields the package does not know | `CREDENTIAL_VERSION_UNSUPPORTED` with no result | Negative test |
| E01-REQ-53 | Empty input, plain text, JSON that is not a credential, and a missing field | `CREDENTIAL_FORMAT_INVALID` with no result | Negative test, one per case |
| E01-REQ-61 | The version 1 sample, kept as a permanent test file | `valid` in every later build | Regression test in CI |
| Epic PRD, Developers adopt it | Read each error, and the first section of the README | Errors have a stable code and no recipient data. The README says what offline validation does not prove | Test and README review |
| E01-REQ-53 | An unknown field inside `document`, then inside `recipient` | `CREDENTIAL_FORMAT_INVALID` with no result | Negative test, one per case |
| Design, Credential file | An unknown field at the top level | It is ignored and never returned | Package test |
| AD-23 | The sample with its metadata keys in another order | `valid` | Package test |

Verify: With the network off, follow the package README on the sample file and read valid, with both online checks reported as not run. The altered sample reads invalid.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-2, AD-3, AD-8
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, AD-22, AD-23, Credential format, Credential file, `packages/credential`
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`
