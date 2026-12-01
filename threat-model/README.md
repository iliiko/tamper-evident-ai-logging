# Threat Model

## Assets
Event payloads, event metadata, hashes, Merkle proofs, anchor receipts, signing keys, TEE attestation evidence, access logs, authority credentials and verification results.

## Adversaries
Malicious or compromised AI provider, administrator, collector, Log Bridge, storage operator, anchor operator, cloud host, TEE supply chain actor, credential issuer or auditor.

## Core threats
- Event omission before hashing.
- Event fabrication or source spoofing.
- Payload alteration or deletion.
- Proof or receipt substitution.
- Timestamp manipulation.
- Key theft or misuse.
- TEE compromise or stale attestation.
- Anchor-service collusion or unavailability.
- Metadata leakage and re-identification.
- Denial of service and selective withholding.

## Key analytical distinction
A valid Merkle proof can demonstrate that a digest is included in a committed tree. It does not, by itself, demonstrate that all relevant events were captured, that the event source was genuine, that payloads remain available, or that the anchor operator is independent.

## Threat register
Use `threat-register.csv` to record likelihood, impact, mitigation, residual risk, owner and test evidence.
