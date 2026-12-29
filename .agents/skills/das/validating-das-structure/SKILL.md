---
name: validating-das-structure
description: Check a DAS CLI plan, generated drift, dialect capabilities, dbt models, Dataform SQLX, dependencies and compiled SQL before publication.
---

# Validate the DAS project

Read the [task project bindings](../../shared/references/project-bindings.md),
the pinned version and the project's DAS checks. Derive commands from its
wrapper, template and installed help. Never use another project's connection.

## Local checks

1. Read the contract, configuration, selected profile and connection. Inspect
   the resolved `plan` and available `render` output. Verify the intended source,
   layout, names, grain, key, time, deletion, ordering and materialization.
2. For a mapping change, exercise the affected contracts and direct dependents.
   For shared compiler or configuration changes, cover all affected routes and
   run the bound regression suite. Keep any mandatory host gates.
3. Compare managed output with clean generation, including unexpected files.
   Prefer check mode for diagnosis. For an intentional edit, list expected
   changes before regenerating. Preserve handwritten models. Remove obsolete
   generated files only after verifying ownership, absence in clean generation
   and scope for deletion.
4. Compile through the configured executor. Standalone ADSS exposes
   `run-dbt` and `run-dataform` with `--compile-only` on supported routes.
   A host may require its own compile command to include handwritten dependencies.
   Capture the graph once per configuration and window. Check exits and errors.
   Inspect dbt models, refs, hooks and tests or Dataform actions, operations and
   assertions. Check both seed and incremental behavior when relevant. An empty
   incremental SELECT can be intentional when a hook performs the merge.
5. Compare model and dependency sets, full paths and types, canonical metadata,
   filters, suffixes, ties and delete handling. A shared event history must be
   upstream of every derived model and free of cycles. Check explicit failure
   for unsupported engine and executor combinations.

## Connected analysis

Use [querying-warehouse](../../shared/querying-warehouse/SKILL.md) within the
approved read scope. Analyze exact statements with the bound client and schema.
Separate missing dependencies, invalid SQL, access failures and checks not run.
A missing relation can hide later errors. Label any analysis with substituted
inputs as a diagnostic and identify what it cannot prove. Never create missing
tables as a side effect of verification.

Report revision, selection, generated diff, local and connected results, and
remaining gaps. Use [data validation](../validating-das-data/SKILL.md) to
establish actual values and [execution](../running-das-actions/SKILL.md) for
reviewed operations.
