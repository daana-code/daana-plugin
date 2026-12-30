# Daana DAR: applicability and command boundaries

Use for Daana-generated DAR only. Elicitation is compiler-independent; this
compiler expects Daana DAB/a0 metadata, not an arbitrary entity warehouse.
Resolve the selected artifact, config, source/schema owners and observed
capabilities through **DAR compiler and operation bindings** and **DAR evidence**
in the task project's [context](../../shared/references/project-bindings.md).
Version labels, source checkout HEAD and executable hashes are different evidence.

## Resolve before authoring

Read the selected executable's help and its matching schema/source/tests where
available. Recognition of a kind or field does not prove every combination,
dialect, emitted constraint or runtime behavior. Never invent a field from a
donor's draft schema. Recheck when the executable, schema, backend or layout changes.

Bind the input, DAB model, workspace, output location, dialect and route:
`dar apply` creates outputs on a deployed DAB; `dar generate` writes SQLX that
the project's Dataform executes. Check how the selected command finds its
model. In Daana CLI 1.0.0-rc.8, manual commands look for `model.yaml` beside
the documents or in an ancestor directory, or use the nearest `daana.yaml`'s
workflow model. For `dar check`, `dar lint` and `dar generate`, explicit
`--project FILE` selects `domains.dar.spec` and the workflow's model. Use it
in place of the positional input. A project profile selects no catalog mode.
Do not create a second editable model, relocate DAB or patch the compiler inside an
authoring task to hide a binding gap.

Read the complete emitted plan: workspace targets and flags are intentions,
not proof of resolved source/target coordinates. Check each object's qualified
name and read dependencies before interpreting or executing it. A target mismatch
blocks that deployment, not structural investigation of the generated result.

## Local structural lane

After verifying these forms on the selected artifact, bind `DAR_BIN`,
`DAR_CONFIG`, `DAR_INPUT`, `DAR_OUT` and `DAR_DIALECT` from task context.
Use an explicit nonsecret config and fresh local output directory;
inspect ambient overrides without exposing their secret values. Do not borrow
another client's global config. A scratch `{}` config can be sufficient for
offline work only where that behavior has been verified.

```bash
"$DAR_BIN" --config "$DAR_CONFIG" --no-tui dar check "$DAR_INPUT" --output json
"$DAR_BIN" --config "$DAR_CONFIG" --no-tui dar lint "$DAR_INPUT" --output json
"$DAR_BIN" --config "$DAR_CONFIG" --no-tui dar apply "$DAR_INPUT" --dry-run --dialect "$DAR_DIALECT" --output json
```

For a Dataform target, the offline route writes SQLX from the local model:

```bash
"$DAR_BIN" --config "$DAR_CONFIG" --no-tui dar generate "$DAR_INPUT" --preview --out "$DAR_OUT" --output json
```

Bind the dialect explicitly. Output checks run only on DuckDB with
`dar apply`. `dar generate` refuses them. In rc.8, read the report or plan
under `data` and errors under `error.message` in the JSON envelope.

Capture stdout, stderr, exit and invocation; run each once per
candidate/configuration, then inspect the saved plan and all emitted files.
Do not keep rerunning to view another section. Avoid an output directory
containing stale generated objects.
If the output set changes, prove file ownership and non-reproduction before
proposing removal under the project's deletion authority; do not delete by glob.

`check` validates schema, graph, model references and buildability. A manual
check without a usable model can skip comparison with warning DAR013. Include
the full directory for cross-document dependencies. `lint` checks schema and
public descriptions. Offline `dar apply --dry-run` compiles against the local
model and prints the plan as
JSON without connecting; `dar generate --preview` writes SQLX from the local
model. They do not validate live DAB column existence, actual values, approved
definitions or materialized grain.
Inspect emitted checks: an accepted `checks` property is not evidence that
assertions were emitted or executed. Likewise description presence is not meaning.

## Connected catalog and warehouse analysis

For rc.8 `dar generate`, select one catalog mode. `--preview` uses the authored
model. `--resolved-manifest FILE` checks captured type keys against the local
model offline, without proving live parity. `--connection NAME` reads the
deployed a0 ledger. `--dry-run` suppresses file writes but still resolves the
chosen catalog. Generation overwrites matching files and leaves stale ones.

Connected compilation obtains the warehouse catalog through the configured
client. It needs scoped identity/access and does not itself prove values or
temporal cardinality. Warehouse SQL analysis has its own costs/prerequisites;
use [querying warehouse](../../shared/querying-warehouse/SKILL.md) for that work.
Missing schema/catalog is not permission to install or reset the substrate.

Review published output names and schema, not just the SELECT body. Duplicate
output aliases can pass query analysis while CREATE VIEW rejects them. Prepare
the appropriate object-shape check; never silently create a temporary object
under a read-only authorization.

## Operation boundary

For rc.8, `dar apply --connection NAME` requires a deployed a0-enabled DAB
and its DAR schema. Review each complete anchor revision and include linked
`via` documents and lifecycle rollup children together. The local dry-run
cannot test live revision compatibility. Apply creates or replaces outputs
before checking them and recording the revision. An error-level output check
can leave new objects visible with the prior ledger revision still active.
Inspect both before planning recovery. A check passes only on TRUE, including
for empty populations. Checks run at apply time, so verify later loads separately.

Do not infer safety from `--dry-run`. Inspect and qualify the exact command,
artifact and flags; evidence about a different command's dry-run behavior is
not transferable. Where supported, an offline plan can aid preparation but
does not authorize apply, prove target readiness or estimate every runtime cost.

Prepare an exact invocation from current help and resolved bindings, not a
copied global default. Check emitted coordinates against the authorized targets.
Use [running DAR operations](../running-dar-operations/SKILL.md) before any
mutation. Reinstall, reset, refresh, retry and recovery are not implicit side
tasks; their scope and approval must be explicit.

## Temporal and capability inspection

For rc.8, `changes: never` reads the latest link for dated facts. A forward
walk requires `MANY_TO_ONE` or `ONE_TO_ONE` for this policy. A backward walk
requires `ONE_TO_MANY` or `ONE_TO_ONE`. Verify tracked links at fact time,
including departures from sets, missing keys and ties. Test each `via` hop
against its owning document.

Inspect emitted partition/order expressions, tie behavior and interval endpoints.
An inclusive SCD2 end computed as next-start minus one microsecond differs from
a half-open interval; tests must match the representation. Do not normalize it
by hand-editing output or assume it solves source-time ambiguity.

Describe unsupported requirements as compiler feedback with minimal input,
expected semantics and observed output. Preserve business meaning; do not
replace the approved grain with a shape the emitter happens to accept. Distinguish
repository/source inspection, local generated output, synthetic execution and
actual warehouse results in the [completion report](analytical-design.md#completion-evidence).
