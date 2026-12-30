# Ingestion knowledge map

Ingestion preserves source observations without interpreting them:

```text
source -> client-managed acquisition or native delivery -> landing
```

Provider adapters own resource requests, windows, pagination/partition traversal,
retry-stable observation identity and safe provenance. They preserve complete
source values. Contract-driven unpacking and renaming begin in DAS, not here.

Business-event time, immediate-source extraction time and successful warehouse
load time are separate clocks. Resolve the actual columns and lineage join from
**Ingestion bindings** via the task repository's root Project context binding.
A custom envelope, append policy or JSON normalization choice is an implementation
contract, not a universal property of dlt.

Local schema/tests do not authorize provider reads, warehouse reads, recovery or
landing writes. Resolve each producer's own completion and recovery evidence.
For dlt, inspect extracted, normalized and abort-marked packages before fresh
acquisition. For managed exports or streams, use their documented delivery
records and replay boundaries. A retry and a fresh acquisition can have
different identities and authorization.

## Implementation lookup

Project context binds active components, provider parsers/READMEs, identity/schema
helpers, lifecycle behavior, state, exact commands, coverage and local gates.
Read mandatory **Operational restrictions** before selecting a source; retained
legacy code is not an active extension point. Read the selected authoritative
component instead of copying its instructions into this map.
