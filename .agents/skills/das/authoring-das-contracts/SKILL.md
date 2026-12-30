---
name: authoring-das-contracts
description: Discover or profile landed data, scaffold or edit a DAS 0.4 contract, map a native layout, or choose keys, history, latest and event routes.
---

# Author a DAS contract

Use the [project bindings](../../shared/references/project-bindings.md) from the task repository.
Read its DAS authoring bindings, template, pinned CLI and capability guide. Check
the selected connection, executor and source profile before relying on an example.
A client may wrap the CLI or commit generated files in its own layout.

## Start with the landed representation

Use existing landing metadata and authorized observations. Record the physical
relation, grain, key candidates, clocks and evidence for deletes. For read access
follow [querying-warehouse](../../shared/querying-warehouse/SKILL.md).
Leave provider access, ingestion tools and source credentials with the client.

- For supported sealed envelopes, use the project's `discover`, `profile` and
  `scaffold` commands. Check their installed help. A source worksheet can supply
  coordinates before mappings exist. Scaffold to a working file and review every
  key, type, timestamp unit, deletion rule and description.
- For native columns, existing JSON or daily exports, inspect the real schema.
  Reuse a supported `landing_format` or configure a named layout in the project.
  Map physical identity, clock encodings, payload and repeated fields once.
  A sealed-envelope profiler cannot attest a different layout. Do not wrap a
  typed input just to make discovery work.
- If the binding cannot express the mapping, demonstrate the missing mechanism
  before [changing the compiler](../modifying-das-generator/SKILL.md). A new
  provider alone rarely requires a new parser.

## Keep the declarations small

Start from the installed template. In format 0.4, use `format_version: "0.4"`,
`endpoints.source`, `endpoints.target`, `ownership` and `schema`. Put connection,
executor, physical placement and shared capture policies in project configuration
and profiles. Review the resolved policy after an explicit override. Keep legacy
version, valid-from and draft switches out of the contract.

- Use one contract per source and output shape. For the same grain, fields,
  mappings, units and meanings use named target filters with distinct suffixes.
  Use a separate contract and `table_suffix` for another shape. Reuse an existing
  history with `from_history` when the mapping genuinely consumes its columns.
- Describe `schema.grain`, full `primary_keys`, NULL semantics and the source
  event clock explicitly. Separate business keys from observation identity.
  Confirm precision, tie breaking, and how a delete identifies the key.
- Each target model declares its type and materialization separately. Decide
  whether to retain all observations or deduplicate history. Verify latest
  ordering on the complete key and exclude winning deletes. A history-only
  event feed need not have a latest model.
- Map exact source paths to typed, described columns. Root child paths at the
  source. For repeated records use a list of structs, with explicit missing and
  null-element policies supported by the selected route. Check decimal precision,
  epoch units and actual optionality. Preserve unknowns as owner questions in
  the project's chosen place. Leave metrics and cross-source identity downstream.

## Review the change

Inspect the resolved plan and rendered SQL for every affected output and
dependent. Classify additive, breaking and semantic changes, existing rows and
rebuild needs. A mapping can often be repaired from retained landing.
For a legacy shape, align historical inputs explicitly and define who owns the
boundary. For overlapping CDC, require a comparable source position or clock.

Predict the generated diff, run [structural validation](../validating-das-structure/SKILL.md)
and [check mapped values](../validating-das-data/SKILL.md) within authorized scope.
Report contract and generated paths, any uncovered behavior, and whether a
[warehouse operation](../running-das-actions/SKILL.md) is needed.
