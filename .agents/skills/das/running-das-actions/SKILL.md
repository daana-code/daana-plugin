---
name: running-das-actions
description: Prepare, execute, retry or verify a scoped DAS staging build, incremental load, backfill, schedule or full refresh through dbt or Dataform.
---

# Run DAS staging

Read the [task project bindings](../../shared/references/project-bindings.md),
especially operational restrictions and DAS commands and credential mechanisms.
Start at completed landing inputs. The project owns acquisition, runner, schedule,
credential mechanism and checkpoint store. Respect its exact operation authority.
A previous run, a CI result or an installed skill supplies no write authority.

## Resolve what will run

1. Read the installed version, project config, connection **type**, executor and
   host command. The same BigQuery contract can use dbt or Dataform. A host may
   compile the model into a larger graph with a different CLI version.
2. Run [structural checks](../validating-das-structure/SKILL.md). Resolve selectors
   to concrete targets, materializations, dependencies, hooks and included checks.
   Confirm target existence, object kind, physical layout and build order. Keep
   unrelated actions, protected inputs and parked dependencies outside scope.
3. For dbt, inspect selected nodes, refs, materializations, hooks, tests and
   full-refresh policy. For Dataform inspect the compiled targets, dependency
   edges, pre/post operations, incremental variants and assertion parents.
   Avoid implicit expansion through tags, wildcards or graph selectors.
4. Verify the principal and target using the actual execution client. A Dataform
   credentials descriptor may delegate to application-default credentials.
   Follow [warehouse controls](../../shared/querying-warehouse/SKILL.md) for
   cost and identity. Estimate the statements that really execute, including
   selected assertions. A SELECT estimate is no hard cap on an executor run.
   Some dry-run commands perform setup writes.

## Resolve the load boundary

- A view follows its inputs. Changing it to a stored table requires an initial
  build, refresh owner, failure handling and an agreed freshness target.
- Check both initial and incremental SQL. A missing target or a full refresh can
  read all retained input even with a narrow incremental window. Verify retention,
  any aligned history and the explicit scope before replacing existing data.
- For bounded BigQuery arrival windows use the project's UTC inclusive start
  and exclusive end. The standalone CLI exposes `--window-start` and
  `--window-end`. Hosts may supply equivalent variables. Event time alone
  cannot establish arrivals. Verify time-travel coverage and any target pruning
  floor. History must be complete before ranking affected keys for latest.
- For daily exports verify the suffix clock, lookback, missing versus empty days,
  and any full rebuild of dependent models. For a sealed feed use its completed
  load identity and the project runner's replay mechanism. Keep an overlapping
  baseline distinct from disjoint history.
- Use one writer per target. Record the successful end only after the selected
  outputs and required checks succeed, even for an empty window. Preserve the
  pending interval on failure. A retry may see partially committed outputs.
  Reconcile them before replay. Never turn a retry into an implicit reset.

## Execute and verify

State the exact invocation, target, selectors, bounds, expected effects, cost,
unchanged controls and recovery limits. Apply project authorization to that
operation, including any recurring scope. Run only the authorized selection.
Record job references, affected outputs, checkpoint and actual cost. On partial
failure preserve evidence and stop the affected work. Follow the project policy
for retry or rollback.

Check the deployed definitions, schema, physical properties, selected assertions
and [data evidence](../validating-das-data/SKILL.md) appropriate to the change.
Separate a successful command, verified publication and actual recurring writes.
Keep broad historical quality scans out of the routine refresh unless explicitly
part of its contract.
