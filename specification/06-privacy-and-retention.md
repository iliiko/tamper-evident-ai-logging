# 06 — Privacy, Access Control and Retention

## 1. Data minimisation

Anchor commitments rather than raw event payloads by default. Assess whether even hashes, identifiers, timestamps, metadata or stable references can become personal data when linkable to individuals or other information.

## 2. Off-chain payload protection

Use access controls, encryption in transit and at rest, key management, retention schedules and audit logging appropriate to the data classification and threat model.

## 3. Masking and pseudonymisation

The source guidance proposes masking and de-masking controls, including use of a TEE. Define the data fields, transformation, authorised roles, purpose, approval process and re-identification risks. Masking and pseudonymisation do not necessarily anonymise data.

## 4. Erasure and crypto-shredding

The source guidance describes per-entry or per-session encryption keys and destruction of the relevant key. Crypto-shredding may render a ciphertext inaccessible under specified assumptions; it does not automatically establish that every copy, backup, cache, metadata item or derived record has been erased, nor does it by itself resolve legal erasure obligations.

A deployment must document key copies, backups, retention, derived data, replicas, legal holds and evidence of the erasure process. Legal conclusions require case-specific assessment.

## 5. Access control

The source document proposes Purpose-Based Access Control (PBAC), authority registration and purpose validation. An implementation must define the purpose vocabulary, identity assurance, authorisation policy, jurisdiction handling, revocation and audit. Do not treat a purpose label alone as sufficient authorisation.

## 6. Retention

Retention periods must be determined by applicable law, sector rules, contractual requirements and the organisation's documented purpose. The illustrative periods in the source document's sectoral profiles must not be treated as universal legal requirements.
