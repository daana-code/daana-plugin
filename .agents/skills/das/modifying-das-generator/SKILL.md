---
name: modifying-das-generator
description: Change the shared DAS compiler, validator, layout mechanism, dialect or executor, and test the behavior across project routes.
---

# Change the DAS compiler

Read the [task bindings](../../shared/references/project-bindings.md) and
the project’s DAS code and coverage map. Identify the compiler version, where
it is maintained, and how the host selects it. Work on the owning source branch.
A pinned checkout, generated SQL and a retired generator are poor places to patch.

## Localize before implementing

Reproduce the smallest failing case through the installed entrypoint. Inspect the
resolved plan and the first representation where the behavior diverges.

| Symptom | Start with |
| --- | --- |
| Missing or corrupted landed observation | Client acquisition and completion evidence |
| New physical field name, epoch unit or capture policy | Existing layout, profile or contract settings |
| Wrong contract acceptance or metadata | Project schema, validation rules and semantic plan |
| Incorrect nested access, cast or target type | Connection dialect and supported type matrix |
| One publisher loses a dependency or runs the wrong branch | Executor graph, rendered SQL and hooks |
| Only the consumer's paths, CI or schedule differ | Host adapter or orchestrator |

Use [contract authoring](../authoring-das-contracts/SKILL.md) when a declaration
already expresses the request. Avoid branching on an ingestion tool or a customer
name. Keep a reusable layout or projection rule in one place. Keep provider
acquisition and cross-source business rules in their owning layers.

## Implement and test

1. Save a clean output inventory and failing case. Identify expected changes,
   invariant models and consumers. Preserve unrelated work and handwritten files.
2. Extend the smallest owning mechanism. Propagate a new capability through
   the schema, semantic checks, plan, authoring template and CLI paths it affects.
   Keep invalid combinations explicit. Add acceptance and rejection tests with
   the relevant diagnostic and version boundary.
3. Test the changed behavior on supported connection and executor pairs. Where
   dbt and Dataform share an engine, compare compiled projections, names,
   dependencies, initial and incremental statements and effective checks.
   Exercise nesting, key ties, missing values, deletion and replay as relevant.
   Inspect hooks and native materialization behavior in addition to query text.
4. Run the compiler regression suite and [structural checks](../validating-das-structure/SKILL.md).
   Review all changes to managed files and regenerate only intended outputs.
   Qualify changed SQL with [data validation](../validating-das-data/SKILL.md)
   within authorized scope. Report offline-only coverage separately.
5. For a pinned consumer, test the reviewed upstream revision in the host and
   regenerate there. Record the exact pin, generated differences and any
   outstanding deployment or rebuild step.
