# Daana authoring mechanics and applicability

Use this reference for model/mapping field choices and check boundaries. It is
tool-specific, not company-specific. Verify the selected compiler's vocabulary
and CLI support using the project's artifact/capability binding. These mechanisms
are not a guarantee across all Daana releases or generator modes. Source inspection
establishes implementation intent; execution and deployment need their own proof.

## Model fields and time

The typed-attribute DMDL vocabulary includes `STRING`, `NUMBER`, `UNIT`,
`START_TIMESTAMP` and `END_TIMESTAMP`. Use only the types actually supported by
the selected compiler. When `BOOLEAN` is unsupported, an explicitly defined
numeric 1/0 encoding is an owner-reviewed representation, not a new model type.

For Daana CLI 1.0.0-rc.8, attribute IDs and names must each be unique across
the model, case-insensitively, including group members. A `group:` holds at
most one attribute of each type. Pair `UNIT` with `NUMBER` in a group.
Put time flags on the standalone attribute or group parent.

History is tracked regardless of `effective_timestamp`. With
`effective_timestamp: true`, each mapping table must supply
`attribute_effective_timestamp_expression` or its table default
`entity_effective_timestamp_expression`. The flag permits the attribute override.
Use UTC and distinguish business validity from the acquisition cursor.
FULL reads a snapshot. FULL_LOG, INCREMENTAL and TRANSACTIONAL each need
a source effective-time expression on every pipeline using that strategy.
An attribute or relationship override can supply it. Processing time alone
cannot order versions in a log.

Use `precedence_timestamp: true` when a source must order corrections at one
effective instant by send time. Each mapping table then needs
`attribute_precedence_timestamp_expression` or the table default
`entity_precedence_timestamp_expression`. Without the flag, only the table
default applies, falling back to effective time. For a relationship, use
`relationship_precedence_timestamp_expression`, then table precedence,
then relationship effective time, then table effective time. Use stable values across replays
and one send time per delivered relationship set. A NULL expression result
uses processing time. Test ties, late arrivals and replay separately.

`allow_multiple_identifiers` is a mapping-group identity policy, not a model field
or compound-key shortcut. Collision handling, load order and reversibility remain
separate design/proof requirements.

## Relationships, filters and ends in 1.0.0-rc.8

Declare `cardinality` on a two-way model relationship in source-to-target
direction. `MANY_TO_ONE` limits targets per source, `ONE_TO_MANY` limits
sources per target, and `ONE_TO_ONE` limits both at an instant. Omission
means `MANY_TO_MANY`. Multi-target relationships reject the field. Check
the data independently because the declaration alone proves no uniqueness.

Place relationships under the mapping group. Use the derived relationship ID,
`source_table` and scalar `target_transformation_expression`. A relationship
may override the table's `ingestion_strategy` and effective time with
`relationship_effective_timestamp_expression`. For INCREMENTAL or TRANSACTIONAL,
provide a `batch_expression` on the table or in workflow advanced settings,
including when only one pipeline uses that strategy.

An attribute or relationship `where` **replaces** the table's `where` for that
pipeline. Repeat any necessary table predicate explicitly. Check identifier
coverage and test excluded rows as well as included rows.

Use `entity_row_status_expression` for a table default and
`attribute_row_status_expression` or `relationship_row_status_expression` for
overrides. Return `'N'` to end the value or link and `'Y'` or NULL for active
rows. Omission defaults to active. One member's expression applies to the whole group. Conflicting member
expressions and row status on TRANSACTIONAL loads are rejected. Preserve
tombstones through filters. An end can carry NULL attribute values, but a
relationship end needs a target identifier. An end leaves entity keys intact.

## Structural check boundaries

Bind the installed binary, explicit config and model/mapping/workflow paths before
forming commands. On CLIs exposing these options, `check model` is structural,
`check mapping --skip-schema-validation` avoids warehouse schema access, and
`check workflow` without `--source` avoids source validation. With a `daana.yaml`,
root `daana check` validates the selected workflow, model, mappings and target
profile offline; it does not connect to source databases. In rc.8 this also
checks enabled DAR specs against the selected model. Use `--project FILE` for
another declaration. Keep scoped checks on explicit draft paths. Verify
configuration and local credential-file prerequisites without reading secrets.

Mapping checks connect by default. For authorized connected checks use
`--strict` with `check mapping` or `check workflow --source` to fail on schema
warnings. Verify the selected profile and principal, including BigQuery's
`credentials_file` or `use_adc` and any cross-project source. A successful
offline check establishes no source access.

For automation use `--no-tui --output json`. In rc.8, parse stdout as one
object with `status`, `command`, `data` and `error`. Read reports under
`data` and failure details under `error.message`. Capture stderr and exit
status separately. Inspect warnings and protect the configured audit log.

In rc.8, `check workflow` can report `data.details.mapping_count` as zero
even when `mappings_valid` is true and `entity_coverage` marks every entity
mapped. Inspect the explicit workflow's mapping list, check the selected
files with `check mapping --skip-schema-validation` against the same model,
and compare the checked files and entity coverage with the intended scope.
Resolve discrepancies before relying on coverage. For deployment and execution
evidence, reconcile the authorized catalog and pipeline receipts separately.

Rc.8 rejects unknown or misplaced keys, repeated identities and multiple YAML
documents. Check the actual generated SQL for target identifier types, scalar
expression placement and relationship coverage. Older compiler behavior needs
its own evidence.

Deploy creates structure before execute can populate a new attribute. Whether
initial execute backfills and which refresh levels clear history are properties
of the selected artifact, not reasons to request an automatic full refresh.
Use the operations and verification skills for those separate tasks.
