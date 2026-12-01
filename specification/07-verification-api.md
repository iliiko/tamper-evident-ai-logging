# 07 — Verification API

## 1. Source proposal

The source guidance proposes endpoints for verifying an individual log, a batch, a Merkle proof and an anchor, as well as listing authorised audit access requests.

## 2. Illustrative endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/verify/log/{log_id}` | Verify a record against its anchor |
| GET | `/verify/batch/{batch_id}` | Verify a batch |
| GET | `/verify/merkle/{log_id}` | Retrieve inclusion proof |
| GET | `/verify/anchor/{anchor_id}` | Retrieve anchor details |
| GET | `/audit/access-requests` | List access requests for authorised users |

These are conceptual paths, not a complete OpenAPI contract. Production implementation requires request/response schemas, error codes, pagination, authentication, authorisation, rate limits, versioning and privacy review.

## 3. Verification response

A response should distinguish cryptographic validity from payload availability, source authenticity, completeness and legal conclusions. It should include the profile and algorithm identifiers, batch/tree details, anchor identifier, verification time and machine-readable result codes.

## 4. Authentication and authorisation

The source guidance mentions qualified electronic seals, mutual TLS and OAuth 2.0 / OpenID Connect. These are not interchangeable. Select mechanisms based on user type, jurisdiction, assurance level and threat model. Authentication must be followed by authorisation and purpose checks.

## 5. Independent verification

Where feasible, provide sufficient proof material and public verification rules so an auditor can validate the result without relying exclusively on the provider's own verification service.
