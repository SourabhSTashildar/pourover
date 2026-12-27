---
id: 1
type: story
title: "Prove my domain"
parent: epic-sign-and-verify-one-credential
covers: [E01-REQ-01, E01-REQ-02, E01-REQ-03, E01-REQ-04, E01-REQ-05]
okrs: []
invariants: [INV-1, INV-6]
context: [_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md, _bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml]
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

- That the domain lookup works for a real domain. It reads the Unstoppable Domains contracts on Ethereum, Polygon and Base, and needs no API key.

**What a person does:** supplies a domain whose reverse record points to a test wallet with no real funds, for one live lookup.

## Requirements

- **E01-REQ-01 — Settings check:** WHEN the api starts, the api shall validate its configuration before it accepts a request.
- **E01-REQ-02 — Bad settings:** IF the configuration is invalid, THEN the api shall stop with an error that names each invalid setting.
- **E01-REQ-03 — Secrets in errors:** The api shall never show the value of a secret setting in an error.
- **E01-REQ-04 — Unproven start:** IF the configured domain is not proven at start, THEN the api shall start with issuing refused.
- **E01-REQ-05 — Identity record:** WHEN reverse resolution first proves the configured domain and signing address, the api shall record the pair as the active issuer identity with the time of proof.

## Invariants & Boundaries

- Binding invariants: `INV-1` (Key secrecy), `INV-6` (Standalone)
- Handoff: the lookup lives in `packages/credential`, where Add online checks offers it to developers.
- Not here: Redis, Caddy, the compose stack and the setup guide (epic-self-host-stack-and-guide), and changing a recorded identity (epic-revocation-and-past-issuer-identities).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| E01-REQ-01 | Valid settings | The api accepts requests only after the settings pass | Integration test |
| E01-REQ-02 | Two invalid settings | The api exits with an error that names both | Negative test |
| E01-REQ-03, INV-1 | A malformed signing key | The error names the setting and does not show its value | Negative test on all output |
| E01-REQ-04 | All three chains answer without the domain, then no chain matches and one is silent, then all are silent | The api starts, and the start-up log says issuing is refused and why | Integration test with stub endpoints, one per case |
| E01-REQ-05 | One chain returns the configured domain while another is silent, then the api restarts | One active issuer identity with its time of proof, unchanged by the restart | Integration test on Postgres |
| INV-1 | A full start with a known test key | The key is in no log line and no database row | Search of the logs and a database dump |
| INV-6 | Outbound connections recorded during start | Only the three configured chain endpoints and the database are contacted | Integration test |
| AD-1 | A domain file that imports an infrastructure file | CI fails | Deliberate violation, then removed |
| AD-12 | The migrator runs, then the app role tries to alter a table | Tables are in `app`, history is in `migrations`, and the alter is refused | Integration test |
| AD-16, AD-17, AD-18 | A pull request | CI runs on both Node lines with `npm ci --ignore-scripts`, the 95% coverage gate, `osv-scanner`, `gitleaks` and CodeQL | CI run |
| AD-28 | Build, lint and test the scaffold | It passes as ES modules with TypeScript 6.0.x on both Node lines | CI run |
| AD-24 | One live lookup with the supplied domain and wallet, with no API key | The domain matches, and the pull request names the chain that held it | Live run by a person |
| AD-24 | An endpoint reports the wrong chain id, then an endpoint is silent | The api stops and names the setting, then the api starts | Negative test, one per case |
| AD-24 | A chain endpoint whose address holds a known key fails | The log names the chain and the kind of failure, and never the address or its key | Log search |

Verify: Start the api with a domain that points to the wallet and see one active issuer identity recorded, then start it with a domain that does not and see the reason.

## References

- parent — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/epic-sign-and-verify-one-credential.md`, section Requirements
- prd — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential/prd-epic-sign-and-verify-one-credential.md`, sections Journeys and flows, Credential version 1, Cases
- architecture — `_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md`, AD-1, AD-8, AD-12, AD-13, AD-16, AD-17, AD-18, AD-21 and Stack
- technical design — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential.md`, AD-24, AD-28, Settings, Data schema and migrations, Start-up
- contract — `_bmad-output/initiative-self-hosted-certificate-issuer/tickets/epic-sign-and-verify-one-credential/arch-epic-sign-and-verify-one-credential/contract.yaml`

## Notes

- Extra check (high risk): run the secret search on the CI logs too, not only on the api's output.
- Decision: 2026-12-27 — This story pins by digest only the images it uses. Redis, Caddy and the release images are pinned by the epics that add them (user).
- Decision: 2026-12-27 — The lookup reads the registry contracts with no API key, and TypeScript stays on 6.0.x (technical design, AD-24 and AD-28). This replaces the API key, library and TypeScript 7 checks.
