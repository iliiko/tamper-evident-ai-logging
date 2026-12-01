# 10 — Open Issues and Editorial Decisions

This register prevents unresolved matters in the source guidance from being presented as settled technical or legal conclusions.

| ID | Issue | Why it matters | Required action |
|---|---|---|---|
| OI-01 | Voluntary/informative status conflicts with use of SHALL and references to a normative core | Scope says no normative requirements, while other clauses use normative language | Decide whether all clauses are informative recommendations or whether a separate normative profile is intended |
| OI-02 | Completeness of logging is not proven by anchoring | Events can be omitted before the Log Bridge | Define source-side controls, sequence/gap detection and residual risk |
| OI-03 | Event authenticity is underspecified | Hashes do not prove which component generated an event | Define signed/authenticated event sources and key lifecycle |
| OI-04 | DAG performance claims are broad | Throughput, fees and finality are network-specific | Replace generic claims with measured, referenced deployment data |
| OI-05 | Merkle profile is underspecified | Tree construction details affect interoperability | Specify canonical leaf/node encoding, ordering, odd-leaf handling and proof format |
| OI-06 | TEE security claims are broad | TEE does not protect against every hardware, firmware or side-channel threat | Define threat boundary and attestation lifecycle |
| OI-07 | Crypto-shredding and erasure wording is too categorical | Key destruction may not erase copies, metadata or derived data | Add legal/technical caveats and lifecycle requirements |
| OI-08 | GDPR/AI Act precedence statement requires legal review | The source suggests AI Act traceability may override erasure rights | Remove categorical precedence; obtain current legal analysis |
| OI-09 | Normative references and work-item status need verification | Draft, withdrawn, superseded or incorrectly titled references undermine credibility | Verify each identifier, title, edition and status in official catalogues |
| OI-10 | API definition is conceptual | Paths alone are not interoperable API specification | Create OpenAPI document, schemas, errors and security profile |
| OI-11 | Authority registry and PBAC are underspecified | Purpose labels and registry membership need governance | Define identity, authority, jurisdiction, purpose and revocation model |
| OI-12 | Third-party anchor independence is assumed | A nominal third party may still be controlled or collude | Define governance, independence and audit requirements |
| OI-13 | Storage location references may disclose sensitive metadata | URI or connection-string anchoring can leak information | Use opaque references and protected resolution |
| OI-14 | Licence compatibility with SDO policies is asserted in source | SDO copyright and contribution policies are specific | Verify current ISO/IEC, CEN-CENELEC and ETSI policies before contribution |

## Reference validation

The source document cites, among others, ISO/IEC 42001:2023, ISO/IEC 22989:2022, ISO/IEC 23053:2022, ISO/IEC 23894:2023, ISO/IEC 18032, ISO/IEC 27002:2022, several ISO/IEC AI logging work items, ETSI GS PDL documents, RFC 6962 and RFC 3161, and EDPB Guidelines 02/2025. Verify the exact identifier, title, publication status, edition and relevance of each reference from the issuing organisation before publication. This repository does not certify their current status.
