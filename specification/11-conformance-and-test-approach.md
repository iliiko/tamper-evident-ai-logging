# 11 — Conformance and Test Approach (Draft)

## 1. Status

The source guidance includes a conformance checklist, but its overall scope also describes the supplement as voluntary and informative and says it does not prescribe conformance criteria for ISO/IEC 42001 certification. This file therefore presents a proposed engineering test approach, not a certification scheme.

## 2. Suggested verification tests

- Given a valid event and proof package, recomputation of the digest and Merkle path yields the expected root.
- A modified event payload causes digest verification to fail.
- A modified proof causes proof verification to fail.
- An anchor identifier that cannot be resolved is reported as unverified, not valid.
- An unavailable payload is reported separately from an invalid proof.
- An invalid or expired source signature is reported distinctly.
- An anchor-service outage is recorded and handled according to the deployment policy.
- Sequence gaps are surfaced as completeness warnings where sequence monitoring is implemented.
- Access to protected payloads is denied when identity, purpose or authorisation checks fail.
- TEE attestation failure prevents key release where the deployment relies on attestation-gated key release.

## 3. Required test artefacts

Each implementation should publish or retain test vectors, sample event records, expected hashes, Merkle proofs, anchor receipts, API schemas, security test results and version information.
