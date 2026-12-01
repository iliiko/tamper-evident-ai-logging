# Tamper-Evident AI Logging — Open Architectural Specification

**Status:** Draft for technical review  
**Version:** 0.1.0-draft  
**Purpose:** Open architectural specification derived from the accompanying voluntary implementation guidance.

This repository contains a modular, implementation-oriented description of an architecture for tamper-evident logging in high-risk AI systems. It explores structured event capture, cryptographic hashing, Merkle batching, DAG-based anchoring, off-chain storage, Confidential Computing, auditor verification and interoperability.

> **Important status and evidence notice**
>
> This repository is a prepared draft package. It does not assert that a public GitHub repository has already been created, that an IPR/FTO review has been completed, that external communities have been contacted, or that feedback has been received. The files under `evidence/` are templates and registers to be completed with genuine records. Do not report proposed activities as completed activities.
>
> This specification is not an ISO/IEC, ETSI, CEN-CENELEC or other SDO publication, is not endorsed by those organisations, and does not establish legal compliance or certification.

## Repository map

- `specification/` — modular architecture and protocol descriptions.
- `architecture/` — source diagrams and data-flow descriptions.
- `examples/` — illustrative, non-production JSON examples.
- `threat-model/` — assets, threats, assumptions and mitigations.
- `implementation/` — implementation notes and acceptance tests.
- `ipr/` — IPR/FTO review plan, asset inventory and dependency register.
- `evidence/task-2.3/` — repository, architecture and licensing evidence templates.
- `evidence/task-3.3/` — CCC and Hyperledger outreach evidence templates and feedback register.
- `docs/source/` — source voluntary guidance document supplied for this work.

## Start here

1. Read [`specification/00-overview.md`](specification/00-overview.md).
2. Review [`specification/01-architecture.md`](specification/01-architecture.md).
3. Review the assumptions and open issues in [`specification/10-open-issues.md`](specification/10-open-issues.md).
4. Treat examples as illustrative, not normative or production-ready.
5. Submit technical feedback through GitHub Issues after this repository is published.

## Design principles

- Platform-neutral architecture.
- Hash-only anchoring by default; sensitive event payloads remain off-chain.
- Independent verification where practical.
- Explicit separation of integrity, completeness, availability, authenticity and confidentiality.
- Privacy and data minimisation by design.
- Deployment profiles should be selected according to risk, sector and applicable law.
- No unsupported claim that a particular DAG platform guarantees throughput, low cost, finality or scalability in every deployment.

## Licensing

The accompanying source guidance proposes CC BY 4.0 for documentation and Apache-2.0 for associated code. This repository therefore proposes:

- Documentation/specification: CC BY 4.0, subject to ownership confirmation and any applicable SDO contribution rules.
- Original software contributed to this repository: Apache-2.0, subject to contributor rights and third-party dependency review.

See [`ipr/licensing-rationale.md`](ipr/licensing-rationale.md) and [`LICENSE`](LICENSE). The presence of a licence file is not a completed FTO opinion.

## Contributions

See [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), and the issue templates.

## Source document

The supplied 31-page voluntary implementation guidance is preserved in `docs/source/`. This repository modularises and clarifies its architecture; it does not silently replace the source document. Known questions and inconsistencies are tracked in `specification/10-open-issues.md`.
