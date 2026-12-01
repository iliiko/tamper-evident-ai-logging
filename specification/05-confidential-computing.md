# 05 — Confidential Computing and TEE Integration

## 1. Optional role

The source guidance proposes Confidential Computing as an additional protection for selected processing of sensitive logs. This specification treats TEE use as optional and profile-dependent, not as a universal requirement.

## 2. Threat boundary

A TEE may protect code and data in use from certain privileged host software, depending on the technology and configuration. It does not eliminate vulnerabilities in application code, side channels, hardware, firmware, supply chain, attestation infrastructure or key management.

## 3. Attestation workflow

A deployment using remote attestation should document:
1. the attestation technology and evidence format;
2. the expected measurements and reference values;
3. verifier identity and trust roots;
4. freshness and replay protection;
5. policy for outdated or revoked measurements;
6. key-release conditions;
7. evidence retention and audit;
8. failure and fallback behaviour.

## 4. Key release

Sensitive decryption or signing keys should only be released after the configured attestation and authorisation policy succeeds. The exact mechanism depends on the TEE and key-management architecture.

## 5. Vendor neutrality

The architecture should define abstract evidence and policy requirements where possible, while acknowledging that attestation evidence formats and security properties are technology-specific.
