---
id: 1
type: story
title: "Prove my domain"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-04, E01-REQ-05]
okrs: []
invariants: [INV-1, INV-6]
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md]
after: []
refined: false
hitl: true
risk: high
---

# Prove my domain

## Description

An operator starts the api for the first time, and it proves that their Unstoppable Domains name belongs to their wallet.

**What the operator sees**

- With good settings, the api starts and records the domain and signing address as the active issuer identity.
- With bad settings, it stops and names each one.
- With a domain that is not proven, it starts, refuses to issue, and says why in its start-up log.

**What comes with it**

This is the first code in the repository, so the story also sets up what every later story uses: the npm workspaces, the layered api, the migrations and the CI gates.

**What it settles**

- Whether TypeScript 7 works with the NestJS 12 tooling.
- Whether the Unstoppable Domains library can look up a domain from an address.

**What a person does:** supplies an Unstoppable Domains API key, and a domain whose reverse record points to a test wallet, for one live lookup.

## Requirements

- **E01-REQ-01 — Settings check:** WHEN the api starts, the api shall validate its configuration before it accepts a request.
- **E01-REQ-02 — Bad settings:** IF the configuration is invalid, THEN the api shall stop with an error that names each invalid setting.
- **E01-REQ-03 — Secrets in errors:** The api shall never show the value of a secret setting in an error.
- **E01-REQ-04 — Unproven start:** IF the configured domain is not proven at start, THEN the api shall start with issuing refused.
- **E01-REQ-05 — Identity record:** WHEN reverse resolution first proves the configured domain and signing address, the api shall record the pair as the active issuer identity with the time of proof.

## Invariants & Boundaries

- Binding invariants: `INV-1` (Key secrecy), `INV-6` (Standalone)
- Not here: Redis, Caddy, the compose stack and the setup guide (epic-self-host-stack-and-guide), and changing a recorded identity (epic-revocation-and-past-issuer-identities).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-01 | Valid settings | The api accepts requests only after the settings pass | Integration test |
| E01-REQ-02 | Two invalid settings | The api exits with an error that names both | Negative test |
| E01-REQ-03, INV-1 | A malformed signing key | The error names the setting and does not show its value | Negative test on all output |
| E01-REQ-04 | Resolver returns another domain, no domain, or no answer | The api starts, and the start-up log says issuing is refused and why | Integration test, one per case |
| E01-REQ-05 | Resolver returns the configured domain, then the api restarts | One active issuer identity with its time of proof, unchanged by the restart | Integration test on Postgres |
| INV-1 | A full start with a known test key | The key is in no log line and no database row | Search of the logs and a database dump |
| INV-6 | Outbound connections recorded during start | Only the configured resolver and database are contacted | Integration test |
| AD-1 | A domain file that imports an infrastructure file | CI fails | Deliberate violation, then removed |
| AD-12 | The migrator runs, then the app role tries to alter a table | Tables are in `app`, history is in `migrations`, and the alter is refused | Integration test |
| AD-16, AD-17, AD-18 | A pull request | CI runs on both Node lines with `npm ci --ignore-scripts`, the 95% coverage gate, `osv-scanner`, `gitleaks` and CodeQL | CI run |
| Spine Stack, TypeScript 7 | Build, lint and test the scaffold | The result, and the fallback version if it fails, is recorded in the spine | Spine diff |
| Spine Stack, reverse lookup | One live lookup with the supplied key and domain | The result, and the REST fallback if it fails, is recorded in the spine | Live run by a person, and spine diff |

Verify: Start the api with a domain that points to the wallet and see one active issuer identity recorded, then start it with a domain that does not and see the reason.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-1, AD-8, AD-12, AD-13, AD-16, AD-17, AD-18, AD-21 and Stack

## Notes

- Extra check (high risk): run the secret search on the CI logs too, not only on the api's output.
- Decision: 2026-12-27 — (user) This story pins by digest only the images it uses. Redis, Caddy and the release images are pinned by the epics that add them.
- Unknown: How does the api look up a domain from an address, which chains does it check, and what does it do when one of them gives no answer? Owner: Winston, in the spine. Until then, the API key, the library check and the REST fallback in this story may be out of date.
- Finding, 2026-12-27: Unstoppable Domains retired the Partner Dashboard that issued resolution API keys (it answers 410 Gone), and no replacement was found. Their REST reverse lookup still refuses calls without a key, and their guide says the resolution SDKs are no longer maintained.
- Finding, 2026-12-27: Calling `reverseNameOf(address)` on their contracts needs no key. On Polygon it returned `jim-unstoppable.x` for the example wallet in their docs. On Base and Ethereum the contracts answered, but no match was tested. Unstoppable Domains lists `.u` on Base.
- Finding, 2026-12-27: The contract addresses came from `uns-config.json` in `@unstoppabledomains/resolution` 9.3.3. The address in their docs fails, and their contract repository is no longer public, so the addresses need a second source.
