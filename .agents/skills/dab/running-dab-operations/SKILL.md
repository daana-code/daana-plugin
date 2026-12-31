---
name: running-dab-operations
description: Use when preparing, executing, refreshing, or recovering a Daana DAB workflow or deployment, including scoped operations and lineage investigation.
---

# Running DAB operations

First read the [project binding procedure](../../shared/references/project-bindings.md); use the task
repository's context, even when this skill is installed elsewhere.

## Inputs and classification

Read **Coordinates and identity**, **Operational restrictions**, and
**DAB evidence qualifications and refresh scope** in project context, resolving
the selected tool's credentials before operation-packet preparation.
Identify the exact outer/inner artifacts, generator mode, configuration revision,
canonical workflow path/id and each connection namespace. Record
`daana --version` and the executable's SHA-256. Version text,
selectors and a flag named dry-run do not establish behavior or a read-only boundary.

Classify deploy, ordinary execute, refresh level or install. Derive refresh scope
from the actual invocation and generated behavior, not the selected entity's name.
Read evidence for each scope separately, including selector-free and model
refresh, entity and attribute selection.

## Plan against the deployed workflow

For Daana CLI 1.0.0-rc.8, bind `daana.yaml` or `--project FILE` and verify the
selected workflow and target. Execute checks authored inputs but runs deployed
SQL. Redeploy changed mappings before expecting them to take effect. For an
authorized connected readiness check, `daana status --check` tests installation
compatibility. Inspect the lock separately. `daana dab install` omits the DAR
schema. Use the full `daana install` route for a new stack that needs DAR.

Read `daana execute --help` for the bound artifact. Rc.8 `execute --dry-run`
reads warehouse history, including anomaly checks, and previews without
warehouse writes. JSON omits the execute plan. For `--no-tui --output text`,
capture stdout, stderr and the exit status separately. In observed rc.8 runs,
stdout showed only the workflow ID and numeric ID. Stderr contained the plan,
including the `Selected: PROC_*` entries. Inspect both streams under the exact
authorized read scope.

Compare the displayed plan with the explicit workflow, selectors, deployed
catalog and generated SQL. Account for selected pipelines, required identifier
dependencies, affected tables and any displayed reload window. If the scope
remains unclear, record the gap and stop before execution. An ordinary preview
stops before watermark resolution or stale-run recovery. Verify actual windows
separately.

- **Ordinary execute** resumes each selected pipeline and required identifier
  pipeline (IDFR) at its own watermark. IDFR runs first and can write even
  if unresolved identifiers later stop attributes (TYPE) or relationships
  (REL). Unselected TYPE/REL and unrelated IDFR retain their data and history.
  Check for missing identifiers older than the watermark before relying on
  incremental recovery.
- **Scoped `--full-refresh`** deletes selected TYPE/REL data by `data_key` and
  history by `proc_key`. Required IDFR history resets and sources reread from
  the beginning, retaining keys. Include all deployed identifier sources for
  multi-identifier relationship targets, even across workflows. Only the
  selected TYPE/REL pipelines reload. Entity selection includes driven
  relationships and leaves inbound relationships unchanged.
- **`--full-refresh --model`** reloads mapped workflow scope while retaining
  identifier and focal rows. It accepts no other selector. **`--full-refresh`**
  alone clears owned tables and mapped entity history, including retired
  pipelines, then reloads the workflow. History outside mapped entities
  blocks that form. A successful refresh already executes its reload.

Supply selectors explicitly. Repeated or comma-separated `--entity`,
`--attribute`, `--source`, `--relationship` and `--pipeline` form a union.
Bare attributes narrow exactly one entity. Qualified `ENTITY.ATTRIBUTE` can
combine with whole entities. Selecting a group member selects its atomic
context. To restrict a context or relationship to a physical source, use
`--pipeline ENTITY.ATTRIBUTE@schema.table` or `--pipeline RELATIONSHIP@schema.table`.
Adding `--source` selects additional pipelines. IDFR is a dependency.

### Batch windows

For rc.8, a simple `batch_expression` column filters INCREMENTAL and
TRANSACTIONAL reads after the start through the end, inclusive of the end.
Raw predicates with `${BATCH_START}` or `${BATCH_END}` require explicit
bounds. Check the operators for duplicate or missed boundary rows.
FULL and FULL_LOG read the entire
source for TYPE/REL even with explicit bounds. IDFR uses the window whenever
a batch expression applies, including on FULL and FULL_LOG tables.

Without explicit bounds each pipeline uses its own watermark and the observed
source maximum, adjusted for `batch_settle_time` where applicable. A quiet
source can retain a pending tail until newer rows arrive. Rows visible only
after their cursor has passed the watermark can be missed.

Supply RFC3339 `--batch-start` and `--batch-end` together. The end must be
later than the start and no later than now. Explicit bounds override the
settle delay for every selected and required pipeline, including IDFR.
An epoch start (`1970-01-01T00:00:00Z`) resolves to each pipeline's watermark.
Compare each starting point with its last completion. A later start can skip
rows and an earlier end can rewind the next watermark. Ordinary TRANSACTIONAL
execution rejects overlap with loaded windows, but stale-run recovery may
already have written. A completed explicit window anchors the next run at
its end. On refresh, deletion covers all selected data keys even when
batch filtering limits reload. Predict which rows would be lost.

## Preparation packet

1. Inventory target/base/serving tables, distinct physical relationship tables,
   pipeline metadata and concurrent writers. Preserve canonical workflow identity;
   a second identity or same-id trimmed workflow is not a harmless selector.
2. Before refresh, include a recoverable metadata table snapshot plus appropriate
   affected-data backups, destination, retention and restore procedure in the
   authorization packet. Snapshot creation is a write too. Capture baseline rows,
   base multiplicities, serving fingerprints and version timestamps; identify
   incoming relationships from non-refreshed entities as well as outgoing tables.
3. Write a prediction artifact before execution: per source/pipeline, strategy,
   watermark semantics/current value, pending row count and maximum acquisition
   stamp, expected window/end, expected changed keys/rows/totals and unchanged
   controls. Use authorized bounded queries or explicitly label supplied evidence.
   Unknown live values remain prerequisites, not invented numbers.
4. Present exact binary/command, workflow path/id, connections, scope, cost,
   backups and confirmation mechanism for fresh authorization. State metadata
   deletion scope and any whole-workflow follow-on effects. Route untested selection
   or attribute-refresh behavior to focused evidence, not a production experiment.
   Rc.8 prompts for refresh approval on terminal stdin and stderr. Noninteractive
   execution and JSON output require explicit `--yes` in the approved command.
   Inspect ambient configuration and keep shared staging and target writes
   serialized. For automated execution use `--no-tui --output json`. Capture
   exit status, `error.message`, `data.diagnostics`, stderr and the configured
   audit log (default `logs/daana-cli.log`). Verify results against history.

## Execute and reconcile

After authorization, perform only the approved operation, retaining jobs, principal,
timestamps and results. A failure ends the affected operation: no automatic confirmation,
retry, broader refresh, metadata deletion or repaired configuration rerun.
After a refresh DELETE was sent, reconcile partial writes and obtain fresh
approval to repeat the same refresh and selectors before ordinary execute.
Preserve the window unless the diagnosed cause requires a correction.
For rc.8, an INCREMENTAL or TRANSACTIONAL pipeline with prior R/F and no
C/S can stop with `incomplete_history` while siblings run. Verify each
pipeline's actual writes and window before proposing recovery.

Use [verifying-dab-output](../verifying-dab-output/SKILL.md). Compare actual jobs,
inserted rows and source/base/serving data to predictions. Reconcile canonical
pipeline rows, completed or skipped (nothing new; the watermark stays), and
procedure identity; for watermarked strategies verify
windows against prior completions and detect unplanned epoch restarts. Do not
impose numeric-window continuity on strategies with legitimate NULL audit windows.
Verify incoming and outgoing relationship effects independently. Compare the
observed deletion and reload scopes with the plan, including IDFR dependencies.

## Artifact and stops

Deliver preparation packet, prediction artifact and, only if run, append-only
execution/reconciliation record using the
[completion report](../references/completion-report.md).
Unexpected lineage, scope, NULL behavior or count/key changes stop acceptance and
require a named decision. Preparation-only tasks end with execution NOT RUN; they
do not need a warehouse experiment to count as useful completion.
