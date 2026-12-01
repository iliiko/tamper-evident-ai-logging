# 08 — Interoperability

## 1. Objectives

Support integration with conventional logging and storage systems, different anchor services and independent verification tools.

## 2. Log Bridge input

The source guidance identifies structured inputs such as JSON, CEF and syslog, and integration with systems such as ELK, Splunk and SQL audit tables. Each connector must define field mapping, canonicalisation, source authentication and error handling.

## 3. Portable proof package

A portable proof package should include the original or permitted payload representation, canonicalisation profile, event digest, Merkle proof, root, tree size, hash algorithm, anchor receipt and verification instructions. Sensitive data should be excluded or protected according to policy.

## 4. Cross-ledger interoperability

The source guidance references hash-locking, notary schemes and relay chains, and ETSI GS PDL 006. These mechanisms have different security and operational assumptions. A deployment must select and document a specific model; merely supporting one named pattern does not establish general interoperability.

## 5. Storage references

The source guidance proposes encrypted data-location references. Avoid exposing database connection strings or sensitive URIs in ledger metadata. Prefer opaque, access-controlled identifiers resolved through a separately protected service.
