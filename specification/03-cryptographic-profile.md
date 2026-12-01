# 03 — Cryptographic Profile

## 1. Hashing

The source guidance names SHA-256 and SHA3-256 as candidate collision-resistant hash functions. An implementation must select an approved profile and record its identifier with every batch. Algorithm agility and migration planning should be addressed.

## 2. Merkle construction

The implementation must define:
- leaf encoding and domain separation;
- internal-node encoding and domain separation;
- ordering of leaves;
- odd-leaf handling;
- empty-tree behaviour;
- tree size and batch identifier;
- inclusion proof format;
- hash algorithm identifier.

RFC 6962 is cited in the source document for Merkle-tree concepts. Implementers must verify whether the exact tree construction they use is compatible with the selected profile; a generic Merkle tree should not be described as RFC 6962-compliant without checking all relevant details.

## 3. Anchor commitment

The default design anchors a Merkle root or commitment, not raw event payloads. The submitted commitment should be associated with metadata sufficient for later verification, such as profile identifier, batch identifier, tree size and submission context. Avoid placing personal data or sensitive storage locations on a public ledger.

## 4. Timestamp and ordering

The source guidance mentions RFC 3161 timestamping or a DAG-internal logical clock. These mechanisms have different trust and semantics. Record which is used, its trust source, accuracy assumptions and validation procedure. A ledger timestamp should not automatically be treated as a legally authoritative time.

## 5. Signatures and keys

The source document does not provide a complete key-management profile. A production profile must specify signing identities, key generation, storage, rotation, backup, revocation, compromise response and audit. Hashes alone do not authenticate the event source.

## 6. Verification result

A verifier should report separately:
- payload available / unavailable;
- payload digest match / mismatch;
- Merkle proof valid / invalid;
- anchor found / not found;
- anchor finality status according to the selected network;
- signature valid / invalid / not applicable;
- verification profile and software version.
