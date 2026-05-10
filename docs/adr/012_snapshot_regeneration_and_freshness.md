# ADR-012 - Snapshot Regeneration and Freshness

## Status

Accepted

## Context

The web MVP used explicit grocery and prep snapshots with stale flags and revision tracking. The mobile app keeps that source-vs-snapshot model while moving all core logic on-device.

## Decision

Weekly state is represented by:

- `week_start_date`
- meal assignments
- active grocery snapshot reference
- active prep snapshot reference
- input revision
- grocery stale flag
- prep stale flag

Generated grocery and prep outputs are created only through explicit generate/regenerate actions. The app must not silently rematerialize snapshots after edits.

Increment weekly input revision and mark affected outputs stale when:

- a meal assignment is created
- a meal assignment is removed
- a meal assignment is replaced
- planned servings on a meal assignment change
- any field on an assigned recipe is edited
- any ingredient row on an assigned recipe is added, edited, removed, or reordered
- any prep task row on an assigned recipe is added, edited, removed, or reordered

Pantry edits:

- update global current pantry state
- mark grocery stale for the active/current week context when a grocery snapshot already exists
- do not automatically mark historical weeks stale
- do not mark prep stale

Ingredient profile, unit definition, and purchase preference edits:

- mark affected active/current grocery snapshots stale when an existing snapshot used the changed profile, unit, or preference
- do not mark prep snapshots stale
- do not silently recalculate old grocery snapshots

Regeneration:

- creates a new snapshot version
- creates new snapshot child rows
- marks the previous active snapshot inactive
- clears the corresponding stale flag
- resets grocery checked states or prep completion states on the new version

## Alternatives Considered

A workflow status enum was rejected because grocery and prep freshness can diverge.

Silent auto-regeneration was rejected because it can discard checklist state and confuse users.

## Consequences

Positive:

- snapshot behavior is predictable
- shopping and prep checklists do not mutate unexpectedly
- historical weeks remain stable after later pantry edits
- conversion and purchase preference changes cannot leave current grocery math falsely fresh

Negative:

- users may need to explicitly regenerate after edits
- implementation must consistently update revision and stale fields
