# 09 — Deployment Profiles

## 1. General

The source guidance includes sectoral examples for high-frequency manufacturing/mining IoT logging, medical-device logging and employment screening. These are illustrative profiles and require validation against sector-specific law, operational constraints and threat models.

## 2. Profile dimensions

Each deployment profile should specify:
- event types and completeness objectives;
- event rate and peak load;
- batching strategy and maximum anchoring delay;
- payload storage and retention;
- privacy classification;
- access and authorisation policy;
- anchor service and trust model;
- cryptographic algorithms and migration policy;
- availability and recovery objectives;
- auditor verification process;
- cost and performance evidence.

## 3. Source-document examples

The source guidance gives illustrative parameters:
- Manufacturing/mining: high-frequency IoT logging, hash-only anchoring, 10,000-event batches and 10-second anchoring intervals.
- Healthcare: low-frequency medical-device logging, encrypted storage with TEE and real-time/per-event anchoring.
- Employment screening: medium-frequency logging, selective disclosure and hourly anchoring.

These parameters are reproduced as source proposals, not validated recommendations or legal retention requirements. Benchmark and justify them before adoption.
