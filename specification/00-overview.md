# 00 — Overview

## 1. Purpose

This draft specification describes an architecture intended to make selected AI-system event records tamper-evident through cryptographic commitments and independently verifiable anchors. It is derived from the source document, *Voluntary Implementation Guidance for Tamper-Evident Logging in High-Risk AI Systems: DAG-Based Anchoring with Confidential Computing*.

## 2. Scope

The architecture covers:

- collection of structured AI-system events;
- canonicalisation and hashing of event records;
- batching records into Merkle trees;
- anchoring Merkle roots or other commitments to a DAG-based or equivalent append-only witness service;
- retention of event payloads in off-chain storage;
- generation and verification of inclusion proofs;
- optional use of Confidential Computing and remote attestation;
- privacy controls and authorised auditor access;
- interfaces to conventional logging and storage systems.

It does not prescribe one ledger, TEE vendor, cloud provider, consensus protocol, identity provider or storage product.

## 3. Intended users

AI providers and deployers, system integrators, auditors, security architects, privacy professionals, researchers and standards-development participants.

## 4. Status

This is an informative architectural draft. It is not a formal standard and does not create certification criteria. The source document describes the proposal as voluntary and informative, while some clauses use normative verbal forms such as SHALL. This repository flags that editorial inconsistency for resolution before any standards submission.

## 5. Security properties — distinguish carefully

- **Integrity / tamper evidence:** changes to a committed record can be detected when the verifier has the correct record, proof, root and trusted anchor.
- **Existence by a time:** a trustworthy timestamp or ledger ordering can support evidence that a commitment existed no later than a particular time, subject to the trust model.
- **Completeness:** proof that all required events were captured. Hash anchoring alone does not establish this.
- **Authenticity / origin:** evidence of which component or identity emitted an event. Requires authenticated collection and key management.
- **Availability:** ability to retrieve the payload and proof when needed. Anchoring alone does not guarantee availability.
- **Confidentiality:** protection of payloads and metadata from unauthorised disclosure. Hashing alone does not provide confidentiality.
- **Non-repudiation:** a legal and technical conclusion requiring more than a hash or DAG transaction; identity, signature, key custody, process and applicable law matter.

## 6. Architecture at a glance

AI system / runtime → authenticated event source → Log Bridge → canonical event encoding → event hash → Merkle batch → anchor submission → anchor receipt. Payloads and proofs are retained off-chain. A verifier retrieves the payload, recomputes the hash, validates the inclusion proof and checks the anchor against an independently trusted witness.

## 7. Relationship to regulation and standards

The source document discusses EU AI Act Article 12 and ISO/IEC 42001:2023 Control A.6.2.8. This draft does not interpret those provisions as mandating DAGs, Merkle trees, TEEs or this particular architecture. Legal applicability must be assessed against the current authoritative texts and the specific AI system and role.
