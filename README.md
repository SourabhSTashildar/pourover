<div align="center">

<img src="docs/assets/pourover.svg" alt="Pourover: animated ASCII coffee drips from a pour-over cone and fills the letters of the name" width="100%">

<h3>Issue certificates that anyone can verify, signed by a domain you own.</h3>

[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-c98a4b)](LICENSE)
[![Status: pre-implementation](https://img.shields.io/badge/status-pre--implementation-6b452b)](#project-status)
[![Commits: Conventional](https://img.shields.io/badge/commits-conventional-8fc7d6)](https://www.conventionalcommits.org)

[About](#about) · [How it works](#how-it-works) · [Status](#project-status) · [Getting started](#getting-started) · [Contributing](#contributing)

</div>

> [!IMPORTANT]
> Pourover is in the design stage. This repository holds the product requirements and the architecture, and there is no application code to run yet. Everything below describes what version 1.0 is planned to do.

## Table of contents

- [About](#about)
- [Features](#features)
- [How it works](#how-it-works)
- [Project status](#project-status)
- [Getting started](#getting-started)
- [Tech stack](#tech-stack)
- [Documentation](#documentation)
- [Security and privacy](#security-and-privacy)
- [Contributing](#contributing)
- [Support](#support)
- [Licence](#licence)
- [Acknowledgements](#acknowledgements)

## About

Pourover is an open source, self-hosted service for issuing certificates and badges. You run it on your own server and sign with your own [Unstoppable Domains](https://unstoppabledomains.com) name and wallet. The people who receive your certificates can prove who issued them, without an account and without a hosted vendor in the middle.

It is designed for two kinds of operator:

- **Course providers** who issue branded certificates to many learners and want employers to be able to check them.
- **Developers inside a company** who want an internal issuer that their own systems and AI agents can call.

## Features

Planned for 1.0:

| | |
| --- | --- |
| **Off-chain certificates** | Signed as EIP-712 documents, with no gas cost |
| **On-chain certificates** | Recorded as [EAS](https://attest.org) attestations on Base or Polygon, holding hashes only |
| **Public verify page** | Shows whether a certificate is valid and which domain issued it, and prints cleanly |
| **Offline verification** | A standalone TypeScript package that checks a certificate file with no server or database |
| **Dashboard** | Templates with badge images, single issuance, and CSV upload of up to 500 rows |
| **Instant revocation** | A revoked certificate reports as revoked on the very next check |
| **Personal data erasure** | Delete a recipient's details while the certificate itself still verifies |
| **REST API and MCP server** | Scoped API keys for your own systems and AI agents |

## How it works

```mermaid
flowchart LR
  OP["Operator<br/>dashboard, API or MCP"] -->|issues| PO["Your Pourover server"]
  PO -->|"signs off-chain"| CERT["Certificate"]
  PO -->|"or attests on-chain"| EAS["EAS on Base or Polygon"]
  EAS --> CERT
  CERT -->|"share URL and credential file"| R["Recipient"]
  R -->|shares| V["Verifier"]
  V -->|checks| PO
  PO -->|"wallet address to domain"| UD["Unstoppable Domains"]
```

A check has one of three results:

| Result | Meaning |
| --- | --- |
| `valid` | The signature is good, the issuer is proven, and the certificate has not been revoked |
| `invalid` | The certificate was altered or revoked, or its issuer could not be proven |
| `indeterminate` | A service needed for the check was unreachable, so Pourover will not guess |

The offline package cannot see revocations or confirm the issuer's domain by itself, and its result says so.

## Project status

The requirements and architecture are written, and implementation has not started. Version 1.0 will be the first release, and it will include every item below.

- [x] Product requirements
- [x] Architecture
- [ ] Sign and verify one credential
- [ ] Operator access: Google sign-in and API keys
- [ ] Public verify page
- [ ] Revocation and past issuer identities
- [ ] On-chain issuance
- [ ] Templates and single issuance
- [ ] Bulk CSV issuance
- [ ] MCP server
- [ ] Recipient data erasure
- [ ] Self-host stack and guide
- [ ] Hardening and the 1.0 release

A hosted service, for people who have no domain of their own, may follow as a separate project. It would not remove features from this one.

## Getting started

There is nothing to install yet. Installation steps will be added here with the self-host stack, which will run from a single Docker Compose file on any Docker host.

To run Pourover once it is released, you will need:

- A server with Docker, and a DNS hostname that points to it
- An Unstoppable Domains name with reverse resolution enabled for your signing wallet
- An RPC endpoint and a funded wallet on Base or Polygon, for on-chain certificates
- A Google OAuth client for dashboard sign-in (optional, as an admin key also works)

To read the design in the meantime:

```bash
git clone https://github.com/SourabhSTashildar/pourover.git
```

## Tech stack

| Area | Planned choice |
| --- | --- |
| API and MCP server | NestJS on Node.js (`>=24.24.0 <25` or `>=26.15.1`) |
| Dashboard and verify page | Next.js |
| Data | PostgreSQL, and two Redis instances for the queue and the cache |
| Signing and chain access | viem, EIP-712 and EAS |
| Deployment | Docker Compose, with Caddy for HTTPS |
| Testing | Jest, Testcontainers, Anvil and Playwright |

Exact versions and the reasons for each choice are in the [architecture document](_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md#stack).

## Documentation

| Document | What it covers |
| --- | --- |
| [Product requirements](_bmad-output/initiative-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer/prd-self-hosted-certificate-issuer.md) | Users, scope, goals and the delivery plan |
| [Architecture](_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md) | Technical decisions, conventions and the verified stack |
| [Initiative](_bmad-output/initiative-self-hosted-certificate-issuer/initiative-self-hosted-certificate-issuer.md) | Capabilities, invariants and the decision log |
| [Original plan](PROJECT_PLAN.md) | The first blueprint, kept for history |

## Security and privacy

The design commits to these rules:

- Signing keys are never written to logs, API responses or the database.
- API keys are stored only as one-way hashes.
- No recipient name, identifier or personal metadata goes on-chain.
- The public verify page never shows a recipient's identifier or private metadata.
- A self-hosted server makes no calls to any service run by the maintainers.

**Reporting a vulnerability.** Please do not post vulnerability details in a public issue. [Report it privately](https://github.com/SourabhSTashildar/pourover/security/advisories/new) through GitHub instead.

**Your responsibilities as an operator.** If you run Pourover, you are the data controller for the recipient data you hold. The project provides tools and guidance, and nothing in it is legal advice.

## Contributing

Contributions are welcome. While the project is in design, the most useful ones are questions and problems you spot in the requirements or the architecture.

1. Open an [issue](https://github.com/SourabhSTashildar/pourover/issues) to discuss the change first.
2. Fork the repository and create a short-lived branch from `main`.
3. Write commits in the [Conventional Commits](https://www.conventionalcommits.org) format.
4. Sign off each commit with `git commit -s`, which certifies the [Developer Certificate of Origin](https://developercertificate.org).
5. Open a pull request that explains what changed and why.

Code contributions will need tests. The [architecture document](_bmad-output/initiative-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer/arch-spine-self-hosted-certificate-issuer.md#consistency-conventions) lists the conventions.

## Support

Ask questions and report problems in [GitHub Issues](https://github.com/SourabhSTashildar/pourover/issues). The project is maintained by [@SourabhSTashildar](https://github.com/SourabhSTashildar).

## Licence

Pourover is licensed under the [Apache License 2.0](LICENSE).

## Acknowledgements

Pourover's design builds on the [Ethereum Attestation Service](https://attest.org), [Unstoppable Domains](https://unstoppabledomains.com), [viem](https://viem.sh) and the [Model Context Protocol](https://modelcontextprotocol.io). It is planned with the [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD).
