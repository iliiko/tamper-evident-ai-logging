# Acceptance Test Checklist

- [ ] Canonicalisation is deterministic across supported implementations.
- [ ] Same event input produces same digest under the same profile.
- [ ] One-byte payload modification causes digest mismatch.
- [ ] Merkle inclusion proof validates against the committed root.
- [ ] Invalid or missing proof is not reported as valid.
- [ ] Anchor transaction is independently resolvable.
- [ ] Anchor finality/status is reported according to the network's own semantics.
- [ ] Payload unavailability is distinguished from integrity failure.
- [ ] Event sequence gaps are detected where sequence monitoring is enabled.
- [ ] Source identity/signature validation is tested.
- [ ] Key rotation and revocation are tested.
- [ ] TEE attestation expiry/revocation is tested where applicable.
- [ ] Access-control denial and audit logging are tested.
- [ ] Privacy review covers identifiers, hashes, timestamps and references.
- [ ] Backup, restore and retention/erasure workflows are tested.
