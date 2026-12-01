# 02 — Event Model and Canonicalisation

## 1. General

The deployment profile defines which events are required to be logged. The source guidance identifies AI-system instructions, responses and inter-agent communications as important event categories. The precise event catalogue is system- and risk-dependent.

## 2. Illustrative event fields

| Field | Purpose |
|---|---|
| `event_id` | Unique event identifier |
| `event_type` | Defined event category |
| `event_time` | Source event time, including timezone/clock context |
| `collection_time` | Time received by collector |
| `source_id` | Authenticated source identity or pseudonymous identifier |
| `system_id` | AI system identifier |
| `model_version` | Model or component version where relevant |
| `session_id` | Session/correlation identifier where relevant |
| `sequence_number` | Source-side monotonic sequence where supported |
| `payload_ref` | Opaque reference to protected off-chain payload |
| `schema_version` | Event schema version |
| `integrity_profile` | Hash and canonicalisation profile identifier |

This is a proposed minimum illustrative model, not a claim that every field appears in the source document.

## 3. Canonicalisation

A hash is only reproducible if the byte representation is unambiguous. Implementations must select and document a deterministic serialisation/canonicalisation method, character encoding, treatment of nulls, numeric values, key ordering, Unicode and omitted fields.

Do not hash arbitrary JSON text without defining canonicalisation.

## 4. Event completeness

Hashing only proves integrity of the event material that reached the hashing stage. It does not prove that the AI system emitted no other events or that the collector did not omit events.

Potential controls include:
- source-side monotonic sequence numbers;
- signed event envelopes;
- independent telemetry or dual collection;
- expected-event reconciliation;
- heartbeat and gap detection;
- protected collector configuration;
- periodic completeness audits.

The selected controls and residual risks must be stated.
