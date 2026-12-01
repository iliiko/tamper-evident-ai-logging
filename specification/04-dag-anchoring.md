# 04 — DAG-Based Anchoring

## 1. Purpose

DAG anchoring is one possible method for publishing or witnessing a cryptographic commitment to a batch of AI event records. The source guidance proposes DAG-based anchoring because transactions in some DAG ledger designs can reference multiple earlier transactions.

## 2. Abstract procedure

1. Compute event digests under the selected cryptographic profile.
2. Construct a Merkle tree over the ordered digests.
3. Submit the Merkle root or commitment to an anchor service.
4. Obtain a receipt identifying the submitted commitment and anchor transaction.
5. Store receipt and proof material off-chain.
6. Later verify the event digest against the Merkle proof and anchored root.

## 3. Anchor receipt

An illustrative receipt may contain:
- `profile_id`;
- `batch_id`;
- `tree_size`;
- `merkle_root`;
- `hash_algorithm`;
- `canonicalisation_profile`;
- `anchor_service_id`;
- `anchor_transaction_id`;
- `submission_time`;
- `anchor_status`;
- `proof_reference`;
- `receipt_signature` (where supported).

## 4. Network-specific properties

Throughput, latency, fees, finality, availability, decentralisation and governance vary by implementation, configuration and operating conditions. Do not make universal claims that DAG systems always provide sub-second confirmation, fixed low fees, increasing scalability or deterministic finality. Benchmark the selected deployment and document the consensus and trust model.

## 5. Third-party anchoring

The source guidance proposes third-party or public repositories, independent notaries, regulatory repositories or multi-party DAGs as safeguards against unilateral control. The independence, governance, retention, access and conflict-of-interest controls of the selected witness must be assessed.
